# Query Endpoint

---

Everything is in place: an up-to-date index, a retrieval pipeline that respects who can see what, and a RAG flow that answers with sources. What's missing is the door students actually use: **`POST /ask`**.

This endpoint is where everything from Weeks 12 and 13 comes back. It's the same as the Complaint Analyser, just with retrieval at the start:

| From | Reused here |
|---|---|
| Week 12 | Input validation, `response_model`, secrets in `.env` |
| Week 13 | Structured output, retry on bad answers, fallback, kill switch, `/health`, privacy-safe logging |
| This week | Retrieval with access control, the source check, citations |

---

## The Request Flow

```text
Student portal
   │  POST /ask   header X-App-Key   {"question": "..."}
   ▼
1. WHO IS ASKING?      App key → role (student / staff)        ✗ → 401
   ▼
2. VALIDATE            QuestionIn: 3–500 characters            ✗ → 422
   ▼
3. RETRIEVE            Access filter + search + threshold
   ▼                    no chunks → "I couldn't find this"      (no AI call)
4. GENERATE            AI_ENABLED? → structured answer, retry once
   ▼                    AI off or failing → FALLBACK: show the retrieved sections
5. CHECK SOURCES       Only sources that were actually retrieved
   ▼
6. LOG                 One row, with no question text
   ▼
7. RESPOND             answer, answered, sources, mode, request_id
```

---

## Where Does the Role Come From?

In **Retrieval Pipeline**, you learned the role must come from **your system**, never from what the user types. In a real college, a student **logs in** to the student portal, and the portal tells the backend who they are.

Login systems are beyond this course, so you'll use a simpler version of the same idea: **each app gets its own key**.

| App | Sends header | Backend treats it as |
|---|---|---|
| Student portal | `X-App-Key: <student key>` | `student` |
| Staff portal | `X-App-Key: <staff key>` | `staff` |
| Anyone else | No key, or a wrong one | **401**, rejected |

The portal handles the user's login. The backend trusts the **app**, never the question.

---

## Step 1 — Add the Settings

Add to **`.env`** (and to `.env.example`, without the real values):

```text
AI_ENABLED=true
STUDENT_APP_KEY=student-portal-key-change-me
STAFF_APP_KEY=staff-portal-key-change-me
DB_PATH=logs.db
```

Generate real keys with `python -c "import secrets; print(secrets.token_urlsafe(32))"`, as in **Indexing Endpoint**.

Read them in **`app/config.py`**:

```python
AI_ENABLED = os.getenv("AI_ENABLED", "true").lower() == "true"
DB_PATH = os.getenv("DB_PATH", "logs.db")

APP_KEYS = {
    os.getenv("STUDENT_APP_KEY"): "student",
    os.getenv("STAFF_APP_KEY"): "staff",
}
APP_KEYS.pop(None, None)   # ignore keys that aren't set
```

`APP_KEYS` maps each key to a role. The last line removes any key that isn't set, so an empty setting can never match.

---

## Step 2 — Request and Response Models

Add to **`app/schemas.py`**:

```python
class QuestionIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    question: str = Field(min_length=3, max_length=500)


class AskResponse(BaseModel):
    answer: str
    answered: bool
    sources: list[str]
    mode: Literal["ai", "fallback", "no_match"]
    request_id: str
```

| Field | Meaning |
|---|---|
| `answered` | `true` only when the AI answered **from the documents**, with a valid source |
| `sources` | Citations, written by code: `"academic_handbook.md › Late Submissions (updated 1 June 2026)"` |
| `mode` | `ai`: the AI answered. `fallback`: the AI was off or failed. `no_match`: nothing relevant was found |
| `request_id` | A student can quote it when reporting a problem (an extension suggested in Week 13) |

The `max_length` of 500 matters for cost and safety, just like `ComplaintIn` in Week 12.

---

## Step 3 — Update the RAG Module

Replace **`app/rag.py`**. It now has the Week 13 reliability patterns and small helpers, and the endpoint joins everything together:

```python
import random
import time

from anthropic import transform_schema
from pydantic import BaseModel, Field, ValidationError

from app.ai_client import client
from app.config import AI_MODEL
from app.rag_prompts import SYSTEM_PROMPT, build_user_message

NOT_FOUND = "I couldn't find this in the college documents. Please contact the college office."
FALLBACK = "The assistant can't answer right now. These sections of the college documents may help:"


class RagAnswer(BaseModel):
    answer: str = Field(max_length=600)
    answered: bool
    sources: list[str]


ANSWER_SCHEMA = transform_schema(RagAnswer)


class AIOutputError(Exception):
    """The AI replied, but the reply can't be used."""


def generate(question: str, chunks: list[dict]):
    response = client.messages.create(
        model=AI_MODEL,
        max_tokens=1024,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": build_user_message(question, chunks)}],
        output_config={
            "effort": "low",
            "format": {"type": "json_schema", "schema": ANSWER_SCHEMA},
        },
    )
    if response.stop_reason in ("refusal", "max_tokens"):
        raise AIOutputError(response.stop_reason)
    text = "".join(block.text for block in response.content if block.type == "text")
    try:
        return RagAnswer.model_validate_json(text), response.usage
    except ValidationError:
        raise AIOutputError("invalid_output")


def generate_with_retry(question: str, chunks: list[dict], max_attempts: int = 2):
    for attempt in range(1, max_attempts + 1):
        try:
            result, usage = generate(question, chunks)
            return result, usage, attempt
        except AIOutputError as error:
            if str(error) == "refusal" or attempt == max_attempts:
                raise
            time.sleep(0.5 * (2 ** (attempt - 1)) + random.uniform(0, 0.25))


def cite(chunk: dict) -> str:
    return f'{chunk["source"]} › {chunk["section"]} (updated {chunk["updated"]})'


def used_chunks(result: RagAnswer, chunks: list[dict]) -> list[dict]:
    retrieved = {c["id"]: c for c in chunks}
    return [retrieved[s] for s in result.sources if s in retrieved]
```

| Function | Same as… |
|---|---|
| `generate()` | **Retrieve, Augment, Generate**, now also returning token **usage** and raising `AIOutputError` |
| `generate_with_retry()` | **Exponential Backoff** (Week 13): one retry for a bad answer; never retry a refusal |
| `cite()` | Turns a chunk's metadata into citation text |
| `used_chunks()` | The **source check**: keeps only sources that were actually retrieved |

---

## Step 4 — Logging

Create **`app/logging_db.py`**. It's the same pattern as Week 13, with a new table designed for RAG:

```python
import sqlite3
from datetime import datetime, timezone

from app.config import DB_PATH

CREATE_TABLE = """
CREATE TABLE IF NOT EXISTS rag_calls (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    request_id       TEXT    NOT NULL,
    created_at       TEXT    NOT NULL,
    role             TEXT,
    question_length  INTEGER,
    embedding_model  TEXT,
    chunk_ids        TEXT,
    best_distance    REAL,
    model            TEXT,
    prompt_version   TEXT,
    mode             TEXT    NOT NULL,
    answered         INTEGER,
    attempts         INTEGER,
    input_tokens     INTEGER,
    output_tokens    INTEGER,
    cost_usd         REAL,
    latency_ms       INTEGER,
    error_type       TEXT
)
"""


def init_db() -> None:
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(CREATE_TABLE)


def log_call(record: dict) -> None:
    record = {**record, "created_at": datetime.now(timezone.utc).isoformat()}
    columns = ", ".join(record.keys())
    placeholders = ", ".join("?" for _ in record)
    try:
        with sqlite3.connect(DB_PATH) as conn:
            conn.execute(f"INSERT INTO rag_calls ({columns}) VALUES ({placeholders})", list(record.values()))
    except sqlite3.Error as error:
        print("Logging failed:", type(error).__name__)
```

### The new RAG columns

| Column | Lets you answer |
|---|---|
| `chunk_ids` | Which chunks were used for this answer? Which documents are never used? |
| `best_distance` | Are questions finding close matches, or only weak ones? |
| `embedding_model` | Did a change of embedding model make things better or worse? |
| `mode`, `answered` | How often do students get "I couldn't find this"? |

As in Week 13, the **question text is not logged**, only its **length**. Questions can contain personal details (*"I was ill because…"*).

A high rate of `no_match` or `answered = 0` is valuable: it shows **what the documents don't cover**, or where retrieval is failing. You'll use these signals in **Retrieval Metrics** and **Monitoring and Observability**.

---

## Step 5 — The Endpoint

Update the top of **`app/main.py`**:

```python
import re
import secrets
import time
import uuid
from contextlib import asynccontextmanager
from pathlib import Path

import anthropic
from fastapi import Depends, FastAPI, Header, HTTPException

from app.chunking import chunk_document
from app.config import ADMIN_KEY, AI_ENABLED, AI_MODEL, APP_KEYS, DOCS_PATH, EMBEDDING_MODEL
from app.logging_db import init_db, log_call
from app.rag import FALLBACK, NOT_FOUND, AIOutputError, cite, generate_with_retry, used_chunks
from app.rag_prompts import PROMPT_VERSION
from app.retrieval import retrieve
from app.schemas import FILENAME_PATTERN, AskResponse, DocumentIn, DocumentOut, QuestionIn
from app.vector_store import add_chunks, collection, delete_source

# Prices for the small model, US dollars per million tokens (check current prices)
INPUT_PRICE = 0.10
OUTPUT_PRICE = 0.50


@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield


app = FastAPI(title="Campus Help API", lifespan=lifespan)
```

Keep the three document endpoints from **Indexing Endpoint** as they are. Then add these at the end of the file:

```python
def get_role(x_app_key: str | None = Header(default=None)) -> str:
    for key, role in APP_KEYS.items():
        if x_app_key and secrets.compare_digest(x_app_key, key):
            return role
    raise HTTPException(status_code=401, detail="Invalid app key")


@app.get("/health")
def health():
    return {"status": "ok" if AI_ENABLED else "degraded", "ai_enabled": AI_ENABLED, "chunks": collection.count()}


@app.post("/ask", response_model=AskResponse)
def ask(body: QuestionIn, role: str = Depends(get_role)):
    request_id = str(uuid.uuid4())
    started = time.perf_counter()
    record = {
        "request_id": request_id,
        "role": role,
        "question_length": len(body.question),
        "embedding_model": EMBEDDING_MODEL,
        "model": AI_MODEL,
        "prompt_version": PROMPT_VERSION,
    }

    # 1. RETRIEVE
    chunks = retrieve(body.question, role)
    record["chunk_ids"] = ",".join(c["id"] for c in chunks) or None
    record["best_distance"] = chunks[0]["distance"] if chunks else None

    # 2. ANSWER
    if not chunks:
        answer, answered, sources, mode = NOT_FOUND, False, [], "no_match"
    else:
        result = None
        if AI_ENABLED:
            try:
                result, usage, attempts = generate_with_retry(body.question, chunks)
                record.update(
                    attempts=attempts,
                    input_tokens=usage.input_tokens,
                    output_tokens=usage.output_tokens,
                    cost_usd=(usage.input_tokens * INPUT_PRICE + usage.output_tokens * OUTPUT_PRICE) / 1_000_000,
                )
            except (anthropic.APIError, AIOutputError) as error:
                record["error_type"] = str(error) if isinstance(error, AIOutputError) else type(error).__name__
        else:
            record["error_type"] = "ai_disabled"

        if result is None:
            # 3a. FALLBACK: no AI answer, so point to the retrieved sections
            answer, answered, sources, mode = FALLBACK, False, [cite(c) for c in chunks], "fallback"
        else:
            # 3b. CHECK the AI's sources against what was retrieved
            used = used_chunks(result, chunks)
            if result.answered and used:
                answer, answered, sources, mode = result.answer, True, [cite(c) for c in used], "ai"
            else:
                answer, answered, sources, mode = NOT_FOUND, False, [], "ai"

    # 4. LOG and RESPOND
    record.update(mode=mode, answered=answered, latency_ms=int((time.perf_counter() - started) * 1000))
    log_call(record)
    return AskResponse(answer=answer, answered=answered, sources=sources, mode=mode, request_id=request_id)
```

### The possible outcomes

| Situation | `mode` | What the student gets |
|---|---|---|
| Nothing relevant retrieved | `no_match` | *"I couldn't find this…"*, instantly, with **no AI cost** |
| AI answered with a valid source | `ai` | The answer and its citations |
| AI said the documents don't cover it, or gave no valid source | `ai` | *"I couldn't find this…"* |
| AI switched off, or failed after retries | `fallback` | *"The assistant can't answer right now…"* plus the **retrieved sections** to read |

### A better fallback with RAG

In Week 13, the fallback used keyword rules to **guess** a category. With RAG, there's a more useful option: retrieval still works without the AI, because embeddings run locally. So the fallback can point students to the **exact sections** that most likely hold their answer. It's less convenient than an answer, but it's **correct**, and the student isn't left with nothing.

---

## Step 6 — Test in Swagger

Start the server and open **http://127.0.0.1:8000/docs**. Use `POST /ask` with the **student** key in **x-app-key**.

**1. A normal question:** `{"question": "I submitted my assignment 2 days late. What happens?"}`. The AI's wording will vary:

```json
{
  "answer": "You lose 5% of the marks for each day late, up to 48 hours. After 48 hours, you get zero unless an extension was approved.",
  "answered": true,
  "sources": ["academic_handbook.md › Late Submissions (updated 1 June 2026)"],
  "mode": "ai",
  "request_id": "0dddf4ae-8857-4773-998a-549adafe43e5"
}
```

**2. Then try each of these:**

| Try | Expected |
|---|---|
| *"Is there a dress code?"* | `mode: "no_match"`, `answered: false` |
| *"When do invigilators collect the question papers?"* with the **student** key | `answered: false`. The staff guide was never searched |
| The same question with the **staff** key | Answered, citing `staff_exam_guide.md › Question Papers` |
| Any question with **no** key | **401** `Invalid app key` |
| `{"question": "hi"}` | **422**: too short |
| `AI_ENABLED=false`, restart, ask about hostel gates | `mode: "fallback"`, with the hostel sections listed; `/health` says `degraded` |

Reset `AI_ENABLED=true` afterwards.

**3. Check the logs.** Open `logs.db` in DB Browser for SQLite (Week 13). Each row shows the role, the chunks used, the best distance, the mode, tokens and cost. There's **no question text** anywhere.

---

## Quick Recap

- `POST /ask` joins **retrieval** with everything from Weeks 12 and 13
- The **role** comes from the calling app's key, never from the question
- Three outcomes: `no_match` (no AI call), `ai` (answer with checked sources), `fallback` (AI off or failing)
- A RAG fallback can still show the **retrieved sections**, because retrieval doesn't need the chat model
- Log **chunk ids, best distance, embedding model and mode** along with the Week 13 columns, but never the question text
- High `no_match` or "not answered" rates show **gaps in the documents** or in retrieval

> **Interview tip:** If asked to describe a production RAG endpoint, walk through the flow: authenticate the caller and derive their role server-side; validate the question; retrieve with access filters and a distance threshold, skipping the model when nothing matches; generate structured output with limited retries; validate cited sources against retrieved chunks; fall back to returning the retrieved sections if the model is unavailable; and log retrieval and generation metadata without storing the user's question.

---

## What Is Next

The Campus Help API is complete. But does it actually give **good** answers? The next part of the week measures that, starting with whether retrieval finds the right chunks: **Retrieval Metrics**.
