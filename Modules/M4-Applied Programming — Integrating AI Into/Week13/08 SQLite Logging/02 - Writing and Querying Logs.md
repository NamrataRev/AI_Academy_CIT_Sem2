# Writing and Querying Logs

---

A shop owner who writes every sale in a register — date, item, amount, how it was paid — can answer questions at the end of the month in minutes: *What sold most? How much came in on UPI? Which days were slow?*

A shop owner who keeps no register can only guess.

In **Logging Schema**, you designed your register: one row per request, with exactly the columns you need and nothing private. This topic builds it:

1. **Create** the table when the app starts
2. **Write** one row for every request — without ever breaking the request
3. **Query** the rows to answer real questions

---

## Step 1 — Add the Database Setting

Add one line to **`.env`** (and to `.env.example`):

```text
DB_PATH=logs.db
```

And read it in **`app/config.py`**:

```python
DB_PATH = os.getenv("DB_PATH", "logs.db")
```

`logs.db` will be created in your project folder. It's already ignored by Git — `*.db` is in your `.gitignore`.

---

## Step 2 — Write the Logging Module

Create **`app/logging_db.py`**:

```python
import sqlite3
from datetime import datetime, timezone

from app.config import DB_PATH

CREATE_TABLE = """
CREATE TABLE IF NOT EXISTS ai_calls (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    request_id     TEXT    NOT NULL,
    created_at     TEXT    NOT NULL,
    model          TEXT,
    prompt_version TEXT,
    source         TEXT    NOT NULL,
    category       TEXT,
    priority       TEXT,
    attempts       INTEGER,
    input_tokens   INTEGER,
    output_tokens  INTEGER,
    cost_usd       REAL,
    latency_ms     INTEGER,
    error_type     TEXT,
    flags          TEXT,
    text_length    INTEGER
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
            conn.execute(f"INSERT INTO ai_calls ({columns}) VALUES ({placeholders})", list(record.values()))
    except sqlite3.Error as error:
        print("Logging failed:", type(error).__name__)
```

### `init_db()` — create the table

| Line | What it does |
|---|---|
| `sqlite3.connect(DB_PATH)` | Opens the database file — and **creates** it if it doesn't exist |
| `with ... as conn:` | Saves the changes automatically when the block finishes |
| `conn.execute(CREATE_TABLE)` | Runs the SQL from **Logging Schema** — `IF NOT EXISTS` makes it safe to run every time |

### `log_call(record)` — write one row

| Line | What it does |
|---|---|
| `record = {**record, "created_at": ...}` | Adds the current time, in **UTC** |
| `columns = ", ".join(record.keys())` | Builds the list of column names from the record |
| `placeholders = ", ".join("?" for _ in record)` | Builds one `?` for each value |
| `conn.execute(..., list(record.values()))` | Inserts the row — each `?` is filled with a value |
| `except sqlite3.Error:` | If anything goes wrong, print a warning — **never** stop the request |

### Why the `?` placeholders matter

You might be tempted to write the values directly into the SQL text. **Never do that.** If a value ever contained SQL — accidentally or on purpose — it could change or delete data. This is called **SQL injection**.

With `?` placeholders, the database treats every value **as data only** — the same idea as wrapping the complaint in tags so the AI treats it as data (**Building Context Server-Side**).

The column **names** come from your own code, never from users — so building them into the SQL is safe here.

### Why catch errors?

This is **Graceful Degradation** in practice: a failed log write prints a warning, and the student still gets their answer. Losing one log row is far better than losing one complaint.

---

## Step 3 — Create the Table When the App Starts

FastAPI can run code **once, when the server starts**, using a **lifespan** function. Add this to **`app/main.py`**:

```python
from contextlib import asynccontextmanager

from app.logging_db import init_db


@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield


app = FastAPI(title="Complaint Analyser API", lifespan=lifespan)
```

Code **before** `yield` runs at startup; code after it would run at shutdown. Here, it just makes sure the table exists.

---

## Step 4 — Log Every Request

Here is the complete **`app/main.py`**, bringing together everything from this week:

```python
import time
import uuid
from contextlib import asynccontextmanager

import anthropic
from fastapi import FastAPI

from app.analyser import AIOutputError, analyse_with_retry
from app.config import AI_ENABLED, AI_MODEL
from app.fallback import fallback_analysis
from app.logging_db import init_db, log_call
from app.prompts import PROMPT_VERSION
from app.schemas import AnalysisResponse, ComplaintIn
from app.validation import check_content

# Prices for the small model, US dollars per million tokens (check current prices)
INPUT_PRICE = 0.10
OUTPUT_PRICE = 0.50

KNOWN_ISSUES = ["Planned Wi-Fi maintenance in Block A, 2 pm to 4 pm"]


@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield


app = FastAPI(title="Complaint Analyser API", lifespan=lifespan)


@app.get("/health")
def health():
    return {"status": "ok" if AI_ENABLED else "degraded", "ai_enabled": AI_ENABLED}


@app.post("/analyse", response_model=AnalysisResponse)
def analyse_complaint(complaint: ComplaintIn):
    request_id = str(uuid.uuid4())
    started = time.perf_counter()
    record = {
        "request_id": request_id,
        "model": AI_MODEL,
        "prompt_version": PROMPT_VERSION,
        "text_length": len(complaint.text),
    }

    analysis, source = None, "ai"

    if AI_ENABLED:
        try:
            analysis, usage, attempts = analyse_with_retry(complaint.text, complaint.location, KNOWN_ISSUES)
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

    if analysis is None:
        analysis, source = fallback_analysis(complaint.text), "fallback"

    analysis, flags = check_content(analysis, complaint.text)
    needs_review = source == "fallback" or bool(flags)
    record.update(
        source=source,
        category=analysis.category,
        priority=analysis.priority,
        flags=",".join(flags) or None,
        latency_ms=int((time.perf_counter() - started) * 1000),
    )
    log_call(record)

    return AnalysisResponse(**analysis.model_dump(), source=source, needs_review=needs_review)
```

### How the record is built

The `record` dictionary is filled in **step by step** as the request runs:

| When | What's added |
|---|---|
| At the start | `request_id`, `model`, `prompt_version`, `text_length` — **not** the text |
| If the AI succeeds | `attempts`, tokens, `cost_usd` |
| If the AI fails or is off | `error_type` — like `APITimeoutError`, `invalid_output` or `ai_disabled` |
| At the end | `source`, `category`, `priority`, `flags`, `latency_ms` |

Then **one** call to `log_call(record)` saves it all.

| New tool | Purpose |
|---|---|
| `uuid.uuid4()` | Creates a random, unique ID for the request |
| `time.perf_counter()` | A precise timer — the difference between start and end is the request's duration |

Notice that **every** path — AI success, AI failure, AI switched off — reaches the same `log_call` line. No request goes unrecorded.

---

## Step 5 — Check Rows Are Being Written

1. Restart the server — `logs.db` appears in your project folder
2. In Swagger, send **5–10 complaints**: some normal, one about smoke or sparks, one with a phone number
3. Set `AI_ENABLED=false`, restart, and send 2 more
4. Set it back to `true` and restart

---

## Step 6 — Query the Logs

**Querying** means asking the database questions using SQL. Create **`query_logs.py`** in the project folder:

```python
import sqlite3

conn = sqlite3.connect("logs.db")

print("1. Calls by source")
for source, count in conn.execute("SELECT source, COUNT(*) FROM ai_calls GROUP BY source"):
    print(f"   {source:<9} {count}")

print("\n2. Total AI cost (USD)")
total = conn.execute("SELECT SUM(cost_usd) FROM ai_calls").fetchone()[0] or 0
print(f"   ${total:.6f}")

print("\n3. Errors by type")
for error_type, count in conn.execute(
    "SELECT error_type, COUNT(*) FROM ai_calls WHERE error_type IS NOT NULL GROUP BY error_type ORDER BY COUNT(*) DESC"
):
    print(f"   {error_type:<20} {count}")

print("\n4. Slowest 3 requests")
for request_id, latency, source in conn.execute(
    "SELECT request_id, latency_ms, source FROM ai_calls ORDER BY latency_ms DESC LIMIT 3"
):
    print(f"   {request_id[:8]}  {latency} ms  ({source})")

conn.close()
```

Run `python query_logs.py`. Your output will look something like:

```text
1. Calls by source
   ai        8
   fallback  2

2. Total AI cost (USD)
   $0.000580

3. Errors by type
   ai_disabled          2

4. Slowest 3 requests
   4acb37fe  2840 ms  (ai)
   9dd3f69e  2310 ms  (ai)
   e15d834b  1975 ms  (ai)
```

### The SQL, explained

| SQL | Meaning |
|---|---|
| `SELECT source, COUNT(*) FROM ai_calls` | Show each source and how many rows… |
| `GROUP BY source` | …counting the rows for each source separately |
| `SUM(cost_usd)` | Add up a column |
| `WHERE error_type IS NOT NULL` | Only rows where something went wrong |
| `ORDER BY COUNT(*) DESC` | Biggest count first |
| `ORDER BY latency_ms DESC LIMIT 3` | The 3 slowest requests |

### More useful questions

| Question | SQL |
|---|---|
| How many complaints needed a safety fix? | `SELECT COUNT(*) FROM ai_calls WHERE flags LIKE '%safety%'` |
| What share used the fallback? | `SELECT AVG(source = 'fallback') FROM ai_calls` |
| How many needed a retry? | `SELECT COUNT(*) FROM ai_calls WHERE attempts > 1` |
| Cost per prompt version | `SELECT prompt_version, SUM(cost_usd) FROM ai_calls GROUP BY prompt_version` |
| Find one request | `SELECT * FROM ai_calls WHERE request_id = '4acb37fe-...'` |

These answer the questions from **Logging Schema** — and they're the **monitoring signals** from **Closing the Gap** (Week 9). Remember to report response times as **percentiles** rather than averages (**Variance and Percentiles**).

### See the data visually

To browse the table like a spreadsheet, install the free **DB Browser for SQLite**, or a SQLite extension for VS Code, and open `logs.db`.

---

## Step 7 — Delete Old Rows

Decide how long logs are useful — say, **90 days** — and delete older rows regularly:

```sql
DELETE FROM ai_calls WHERE created_at < strftime('%Y-%m-%dT%H:%M:%S', 'now', '-90 days')
```

Run it in DB Browser, or from a small script. Keeping only what you need is part of handling data responsibly.

---

## Quick Recap

- `init_db()` creates the table at startup, using FastAPI's **lifespan**
- `log_call()` writes one row per request — and catches its own errors, so logging can never break a request
- Always use `?` **placeholders** for values, to prevent **SQL injection**
- Build the record step by step — request ID, timing, tokens, cost, errors, flags — and save it **once**, on every path
- Log the text **length**, never the text
- Query with SQL: `COUNT`, `SUM`, `GROUP BY`, `WHERE`, `ORDER BY`
- Delete old rows on a schedule

> **Interview tip:** If asked how you'd monitor an LLM feature, describe logging one structured row per request — request ID, model, prompt version, source, error type, attempts, tokens, cost and latency, with no user content — using parameterised queries, in a way that never fails the user's request. Then give an example query, like fallback rate or cost per prompt version, that turns those logs into a decision.

---

## What Is Next

You've built every part of the AI backend. The final topic of the week brings them together: the **integration design session**.
