# Indexing Endpoint

---

The college changes a rule: from 1 December, the hostel gates close at **10:30 pm**, not 10 pm, and the visitors rule is removed.

Right now, updating the assistant means someone opens the project, edits `docs/hostel_rules.md`, and runs `build_index.py` by hand. That works for a developer. It doesn't work for the hostel office, and it's easy to forget. And if it **is** forgotten, the assistant keeps telling students the gates close at 10 pm, and quotes the old date as its source.

**A RAG system is only as current as its index.** In this topic, you'll build endpoints that let an authorised person **add, update, list and delete** documents through the API, so keeping the index up to date becomes a simple, repeatable step.

---

## The Endpoints

| Method and path | Does | Who can call it |
|---|---|---|
| `POST /documents` | Adds a new document, or **replaces** an existing one | Admins only |
| `GET /documents` | Lists indexed documents, with audience, date and chunk count | Admins only |
| `DELETE /documents/{filename}` | Removes a document and all its chunks | Admins only |

### Who can call this?

In **Keeping Secrets Safe** (Week 12), you learned to ask of every API: ***"Who can call this, and how often?"*** For these endpoints, the answer must be **only authorised staff**. Anyone who can call `POST /documents` can change what the assistant tells every student. That includes planting **instructions** inside a document (**indirect prompt injection**, from **Retrieve, Augment, Generate**).

You'll protect them with an **admin key**: a secret the caller must send in a request **header**. It's the same idea as your Anthropic API key, but this time **you** are the one checking it.

---

## Step 1 — Add the Settings

Add two lines to **`.env`** (and to `.env.example`, without the real key):

```text
DOCS_PATH=docs
ADMIN_KEY=change-me-to-a-long-random-value
```

Generate a real key with Python, and paste it in:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Read both in **`app/config.py`**:

```python
DOCS_PATH = os.getenv("DOCS_PATH", "docs")
ADMIN_KEY = os.getenv("ADMIN_KEY")

if not ADMIN_KEY:
    raise RuntimeError("ADMIN_KEY is missing. Add it to your .env file.")
```

Like the API key check from Week 12, the app **refuses to start** without an admin key, rather than running unprotected.

---

## Step 2 — Validate the Document

Create **`app/schemas.py`**:

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, field_validator

MAX_DOCUMENT_LENGTH = 50_000
FILENAME_PATTERN = r"^[a-z0-9_]+\.md$"


class DocumentIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    filename: str = Field(pattern=FILENAME_PATTERN, max_length=60)
    content: str = Field(min_length=20, max_length=MAX_DOCUMENT_LENGTH)
    audience: Literal["all", "staff"]

    @field_validator("content")
    @classmethod
    def must_have_title_and_date(cls, content: str) -> str:
        lines = content.splitlines()
        if not lines[0].startswith("# "):
            raise ValueError("The first line must be a title, starting with '# '")
        if not any(line.startswith("Last updated:") for line in lines):
            raise ValueError("The document must have a 'Last updated:' line")
        return content


class DocumentOut(BaseModel):
    source: str
    audience: str
    updated: str
    chunks: int
```

| Rule | Why |
|---|---|
| `filename` matches `^[a-z0-9_]+\.md$` | Only simple names like `hostel_rules.md`. It blocks names like `../app/main.py`, which could write files **outside** the `docs` folder. This attack is called **path traversal** |
| `content` max 50,000 characters | Stops huge uploads. Every chunk costs embedding time, and tokens when retrieved |
| `audience` is `"all"` or `"staff"` | Every document **must** say who can see it (**Retrieval Pipeline**). A typo is rejected, not guessed |
| Title and "Last updated" line required | The chunker relies on this format (**Ingestion and Chunking**), and the date is used in **citations** |

Bad documents are rejected with **422** before anything is changed. This is the same pattern as `ComplaintIn` in Week 12.

---

## Step 3 — Write the Endpoints

Create **`app/main.py`**:

```python
import re
import secrets
from pathlib import Path

from fastapi import Depends, FastAPI, Header, HTTPException

from app.chunking import chunk_document
from app.config import ADMIN_KEY, DOCS_PATH
from app.schemas import FILENAME_PATTERN, DocumentIn, DocumentOut
from app.vector_store import add_chunks, collection, delete_source

app = FastAPI(title="Campus Help API")


def require_admin(x_admin_key: str | None = Header(default=None)) -> None:
    if not x_admin_key or not secrets.compare_digest(x_admin_key, ADMIN_KEY):
        raise HTTPException(status_code=401, detail="Invalid admin key")


@app.post("/documents", response_model=DocumentOut, dependencies=[Depends(require_admin)])
def add_or_update_document(document: DocumentIn):
    path = Path(DOCS_PATH) / document.filename
    path.write_text(document.content + "\n", encoding="utf-8")

    chunks = chunk_document(path)
    delete_source(document.filename)       # remove the old version's chunks first
    add_chunks(chunks, document.audience)

    return DocumentOut(
        source=document.filename,
        audience=document.audience,
        updated=chunks[0]["updated"] if chunks else "",
        chunks=len(chunks),
    )


@app.get("/documents", dependencies=[Depends(require_admin)])
def list_documents():
    summary = {}
    for meta in collection.get(include=["metadatas"])["metadatas"]:
        doc = summary.setdefault(meta["source"], {
            "source": meta["source"], "audience": meta["audience"], "updated": meta["updated"], "chunks": 0,
        })
        doc["chunks"] += 1
    return sorted(summary.values(), key=lambda d: d["source"])


@app.delete("/documents/{filename}", dependencies=[Depends(require_admin)])
def remove_document(filename: str):
    path = Path(DOCS_PATH) / filename
    if not re.fullmatch(FILENAME_PATTERN, filename) or not path.is_file():
        raise HTTPException(status_code=404, detail="Document not found")

    delete_source(filename)
    path.unlink()
    return {"deleted": filename}
```

### Checking the admin key

| Part | What it does |
|---|---|
| `Header(default=None)` | Reads the `X-Admin-Key` header. FastAPI turns `x_admin_key` into that header name |
| `if not x_admin_key or ...` | No key, or the wrong key, gives **401 Unauthorized** |
| `secrets.compare_digest()` | Compares two secrets safely. A normal `==` can take slightly longer when more characters match, which an attacker could measure to guess the key |
| `dependencies=[Depends(require_admin)]` | Runs the check **before** the endpoint. If it fails, the endpoint never runs |

A **dependency** is a function FastAPI runs before your endpoint. Writing the check once and attaching it to all three endpoints means no endpoint can be forgotten.

### Why delete before adding?

This is the most important line in the topic. Chunk ids are numbered by position: `hostel_rules-1`, `hostel_rules-2`, and so on. Look at what happens when the new version has **fewer** sections, if you only `upsert`:

| Chunk id | Old version (15 May) | New version (1 Dec) | After `upsert` only |
|---|---|---|---|
| `hostel_rules-1` | Timings: 10 pm | Timings: 10:30 pm | ✓ Updated |
| `hostel_rules-2` | Visitors | Complaints | ✓ Updated |
| `hostel_rules-3` | Complaints | *(doesn't exist)* | ✗ **Old chunk stays**, dated 15 May |

That leftover chunk is a **stale chunk**: part of a document that no longer exists. Nothing errors, so nobody notices, but it can still be retrieved and quoted.

**Delete all chunks for the source, then add the new ones.** That way the index always matches the current document exactly.

### Saving the file too

`POST /documents` also saves the document into the `docs` folder. The folder stays the **source of truth**, so if the index is ever lost or the embedding model changes, `build_index.py` can rebuild everything from it.

---

## Step 4 — Try It in Swagger

Start the server, with `uvicorn app.main:app --reload`, and open **http://127.0.0.1:8000/docs**.

**1. List the documents.** Open `GET /documents` → **Try it out**. Enter your key in the **x-admin-key** box → **Execute**:

```json
[
  {"source": "academic_handbook.md", "audience": "all",   "updated": "1 June 2026",  "chunks": 4},
  {"source": "hostel_rules.md",      "audience": "all",   "updated": "15 May 2026",  "chunks": 3},
  {"source": "staff_exam_guide.md",  "audience": "staff", "updated": "1 July 2026",  "chunks": 2}
]
```

**2. Update the hostel rules.** Open `POST /documents`, enter your key, and use this body. In JSON, a new line inside text is written as `\n`:

```json
{
  "filename": "hostel_rules.md",
  "audience": "all",
  "content": "# Hostel Rules\nLast updated: 1 December 2026\n\n## Timings\nThe hostel gates close at 10:30 pm. Students returning later must inform the warden in advance.\n\n## Complaints\nMaintenance problems such as water, electricity or furniture should be reported through the campus helpdesk."
}
```

Response:

```json
{"source": "hostel_rules.md", "audience": "all", "updated": "1 December 2026", "chunks": 2}
```

**3. List again.** `hostel_rules.md` now shows **2 chunks**, dated **1 December 2026**. There's no stale third chunk. Searching *"What time do the hostel gates close?"* now finds the 10:30 pm rule.

**4. Test the protection.** Each of these should fail **without changing anything**:

| Try | Expected |
|---|---|
| Any endpoint with **no** key | **401** `Invalid admin key` |
| Any endpoint with a **wrong** key | **401** |
| `filename`: `"../app/evil.md"` | **422** `String should match pattern…` |
| `content` with no `# ` title line | **422** `The first line must be a title…` |
| `audience`: `"everyone"` | **422** `Input should be 'all' or 'staff'` |
| `DELETE /documents/staff_exam_guide.md`, twice | First `{"deleted": …}`, then **404** |

Run `build_index.py` afterwards to put the original documents back.

---

## Keeping the Index Up to Date

The endpoints make updating **easy**. But someone still has to **do** it. Agree the process with the people who own the documents:

| Question | Example answer |
|---|---|
| **Who** updates each document? | Hostel office: hostel rules. Academic office: handbook |
| **When**? | The same day a rule changes, not at the end of term |
| **How do we spot old documents?** | Check `GET /documents` monthly; anything not updated in a year gets reviewed |
| **What about removed rules?** | `DELETE` the document, or upload a version without them |

This is the **data quality** thinking from Week 8: a document that is **out of date** gives answers that are confidently wrong. And because answers cite the "Last updated" date, students and staff can spot an old rule too.

---

## Quick Recap

- **A RAG system is only as current as its index.** Give authorised people a simple way to update it
- Endpoints: `POST /documents` to add or replace, `GET /documents` to list, `DELETE /documents/{filename}` to remove
- Protect them with an **admin key** in a header, checked by a FastAPI **dependency** with `secrets.compare_digest()`
- **Validate** documents: a safe filename (blocks **path traversal**), a size limit, a required audience, and a title and date
- When updating, **delete the old chunks first**, or **stale chunks** stay in the index
- Keep the `docs` folder as the **source of truth**, so the index can always be rebuilt
- Agree **who** updates each document, **when**, and how old documents are spotted

> **Interview tip:** If asked how you keep a RAG index up to date, describe an authenticated endpoint that validates the document, deletes all existing chunks for that source and re-indexes it, so no stale chunks remain, while keeping the original files as the source of truth for full rebuilds. Then mention the process side: clear owners for each document, updates when rules change, and regular checks of last-updated dates.

---

## What Is Next

Documents can now be kept up to date through the API. The next topic builds the endpoint students actually use: **`POST /ask`**, which answers a question with sources, using the user's role, and with everything you built in Week 13 for reliability.

---

**Sources**

- [FastAPI: Header parameters](https://fastapi.tiangolo.com/tutorial/header-params/)
- [FastAPI: Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [Python: `secrets` module](https://docs.python.org/3/library/secrets.html) — `token_urlsafe()` and `compare_digest()`
