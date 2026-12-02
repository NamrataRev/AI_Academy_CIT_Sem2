# Vector Databases

---

You now have an embedding for every chunk: 7 lists of 384 numbers. Where do you keep them?

For 7 chunks, a Python list would do. But a real college has hundreds of documents and thousands of chunks, and every question must be answered in under a second. You also need to:

- Keep each embedding **with its text and metadata**: source, section, date
- **Update** a chunk when its document changes, and **delete** it when the document is removed
- **Search only some documents**, e.g. only the hostel rules
- **Keep everything** when the server restarts, so you don't re-embed the whole collection

A normal database is built to find rows that **exactly match** something, like `WHERE category = 'wifi'`. A **vector database** is built to find the rows whose embeddings are **closest** to a question's embedding.

---

## What a Vector Database Stores

Each **record** holds four things:

| Field | Example |
|---|---|
| **id** | `academic_handbook-3` |
| **embedding** | `[0.041, -0.012, 0.088, …]`, 384 numbers |
| **document** (the text) | *"Academic Handbook — Late Submissions\nLate submissions lose 5%…"* |
| **metadata** | `{"source": "academic_handbook.md", "section": "Late Submissions", "updated": "1 June 2026"}` |

And it does four main jobs:

| Job | Used for |
|---|---|
| **Add / update** records | Indexing documents |
| **Query**: find the nearest records to an embedding | Retrieval |
| **Filter** by metadata | *"Only hostel rules"*, *"only documents this user may see"* |
| **Delete** records | Removing or replacing a document |

### How does it search so fast?

Comparing a question with **every** embedding works for thousands of chunks, but becomes slow with millions. Vector databases build a special **index**: a structure that jumps straight to the right neighbourhood of the "map of meaning", like going straight to the right shelf in a library. The most common kind is called **HNSW**. You don't need to know how it works inside. Just know that it gives **very fast, almost always correct** results.

---

## Popular Options

| Option | What it is | Good for |
|---|---|---|
| **Chroma** | Open-source, runs inside your Python app, saves to a folder | Learning, prototypes, small apps |
| **pgvector** | An extension that adds vector search to **PostgreSQL** | Teams already using PostgreSQL |
| **Qdrant**, **Weaviate**, **Milvus** | Open-source vector database servers, also offered as cloud services | Larger systems |
| **Pinecone** | A fully hosted cloud service | Teams that don't want to run a database |
| **FAISS** | A fast search **library**, not a full database | Custom systems; you handle storage yourself |

They all do the same core jobs. This week, you'll use **Chroma**: it needs no server and no account, and its ideas carry over to the others. This is like SQLite in Week 13, which taught you SQL before you'd ever need PostgreSQL.

---

## Step 1 — Install Chroma

```bash
pip install chromadb
```

Add the database folder to **`.env`**:

```text
VECTOR_DB_PATH=chroma_db
```

Read it in **`app/config.py`**:

```python
VECTOR_DB_PATH = os.getenv("VECTOR_DB_PATH", "chroma_db")
```

Add **`chroma_db/`** to your **`.gitignore`**. Like `logs.db`, the database is data, not code, and can always be rebuilt from your documents.

---

## Step 2 — Write the Vector Store Module

Create **`app/vector_store.py`**:

```python
import chromadb

from app.config import EMBEDDING_MODEL, VECTOR_DB_PATH
from app.embeddings import embed

db = chromadb.PersistentClient(path=VECTOR_DB_PATH)
collection = db.get_or_create_collection(
    name="college_docs",
    embedding_function=None,  # we create embeddings ourselves
    configuration={"hnsw": {"space": "cosine"}},
    metadata={"embedding_model": EMBEDDING_MODEL},
)

if collection.metadata["embedding_model"] != EMBEDDING_MODEL:
    raise RuntimeError(
        f"This index was built with {collection.metadata['embedding_model']}, "
        f"but EMBEDDING_MODEL is {EMBEDDING_MODEL}. Rebuild the index."
    )


def add_chunks(chunks: list[dict]) -> None:
    collection.upsert(
        ids=[c["id"] for c in chunks],
        embeddings=embed([c["text"] for c in chunks]),
        documents=[c["text"] for c in chunks],
        metadatas=[{"source": c["source"], "section": c["section"], "updated": c["updated"]} for c in chunks],
    )


def delete_source(source: str) -> None:
    collection.delete(where={"source": source})


def search(question: str, top_k: int = 3, where: dict | None = None) -> list[dict]:
    results = collection.query(
        query_embeddings=embed([question]),
        n_results=top_k,
        where=where,
    )
    return [
        {"id": id_, "text": text, **meta, "distance": round(distance, 2)}
        for id_, text, meta, distance in zip(
            results["ids"][0], results["documents"][0], results["metadatas"][0], results["distances"][0]
        )
    ]
```

### Setting up the collection

| Line | What it does |
|---|---|
| `chromadb.PersistentClient(path=...)` | Opens the database, saved in the `chroma_db` folder, so it **survives restarts** |
| `get_or_create_collection(name=...)` | A **collection** is like a table. This opens it, or creates it the first time |
| `embedding_function=None` | Chroma can make embeddings itself, but we use **our own** `embed()`, so we control the model |
| `"space": "cosine"` | How "closeness" is measured. This is explained in **Similarity Search**. It can only be set when the collection is **created** |
| `metadata={"embedding_model": ...}` | Records **which model** built this index |

### The safety check

Remember the rule from **Embeddings**: *use the same model for chunks and questions*. The `if` block enforces it. If someone changes `EMBEDDING_MODEL` in `.env` but forgets to rebuild the index, the app **refuses to start**, instead of quietly giving wrong answers:

```text
RuntimeError: This index was built with all-MiniLM-L6-v2, but EMBEDDING_MODEL is
paraphrase-multilingual-MiniLM-L12-v2. Rebuild the index.
```

To rebuild, delete the `chroma_db` folder and run `build_index.py` (Step 3) again.

### The three functions

| Function | Job |
|---|---|
| `add_chunks()` | Embeds the chunks and saves them with their text and metadata |
| `delete_source()` | Deletes every chunk from one document, using a metadata filter |
| `search()` | Embeds the question, finds the `top_k` closest chunks, and returns them in the same shape as before, plus a `distance` |

**Why `upsert` and not `add`?** **Upsert** means *update if the id exists, insert if it doesn't*. Run the indexing twice and you still have 7 chunks, not 14. Re-indexing a changed document just overwrites its chunks.

---

## Step 3 — Build the Index

**Indexing** means chunking, embedding and storing your documents. Create **`build_index.py`**:

```python
from pathlib import Path

from app.chunking import chunk_document
from app.vector_store import add_chunks, collection

for path in sorted(Path("docs").glob("*.md")):
    chunks = chunk_document(path)
    add_chunks(chunks)
    print(f"Indexed {path.name}: {len(chunks)} chunks")

print("Total chunks in the index:", collection.count())
```

Run `python build_index.py`:

```text
Indexed academic_handbook.md: 4 chunks
Indexed hostel_rules.md: 3 chunks
Total chunks in the index: 7
```

A `chroma_db` folder appears in your project. Run the script **again**: the total is still **7**, because `upsert` updated the existing chunks.

---

## Step 4 — Search

Create **`try_vector_search.py`**:

```python
from app.vector_store import search

for question in [
    "I submitted my assignment 2 days late. What happens?",
    "What if I miss classes because I was ill?",
    "Where do I report a broken fan in my room?",
]:
    print(question)
    for chunk in search(question):
        print(f"  {chunk['distance']}  {chunk['id']}  ({chunk['section']})")

print("\nWho can visit?  — hostel rules only")
for chunk in search("Who can visit?", where={"source": "hostel_rules.md"}):
    print(f"  {chunk['distance']}  {chunk['id']}  ({chunk['section']})")
```

Run it:

```text
I submitted my assignment 2 days late. What happens?
  0.36  academic_handbook-3  (Late Submissions)
  0.54  academic_handbook-2  (Assignment Submission)
  0.69  hostel_rules-1  (Timings)
What if I miss classes because I was ill?
  0.51  academic_handbook-1  (Attendance)
  0.77  academic_handbook-3  (Late Submissions)
  0.83  hostel_rules-3  (Complaints)
Where do I report a broken fan in my room?
  0.65  hostel_rules-3  (Complaints)
  0.85  hostel_rules-2  (Visitors)
  0.94  academic_handbook-2  (Assignment Submission)

Who can visit?  — hostel rules only
  0.6  hostel_rules-2  (Visitors)
  0.8  hostel_rules-1  (Timings)
  0.82  hostel_rules-3  (Complaints)
```

### What you're seeing

- **Distance**: **lower means closer** in meaning. The best match is always first
- The late-submission question now finds **Late Submissions** first. Keyword search ranked Attendance first
- *"Ill"* found the **medical leave** rule in Attendance, and *"broken fan"* found **Complaints** (*"maintenance problems"*), even though neither question uses the words in the rule
- With `where={"source": "hostel_rules.md"}`, only hostel chunks are searched. This is **metadata filtering**

Notice that a search **always returns `top_k` results**, even when the rest are poor matches, like *Assignment Submission* for a broken fan. A vector database finds the **closest** chunks, not necessarily **relevant** ones. Deciding what's "close enough" is part of **Retrieval Pipeline**.

---

## Step 5 — Delete a Document

When a document is removed, its chunks must go too, or the assistant will keep quoting a rule that no longer exists:

```python
from app.vector_store import delete_source, collection

delete_source("hostel_rules.md")
print(collection.count())   # 4 — only the academic handbook is left
```

Run `build_index.py` again to put it back. You'll use `upsert` and `delete_source()` to keep the index up to date automatically in **Indexing Endpoint**.

---

## Quick Recap

- A **vector database** stores embeddings **with** their text and metadata, and finds the **nearest** ones to a question, fast
- Its main jobs: **add/update**, **query**, **filter by metadata**, **delete**
- Special indexes like **HNSW** make search fast without comparing every embedding
- Options include Chroma, pgvector, Qdrant, Weaviate, Milvus, Pinecone and the FAISS library. The core ideas are the same
- Use **`upsert`**, so re-indexing replaces chunks instead of duplicating them
- Record the **embedding model** with the index, and refuse to run if it doesn't match
- Search always returns the closest `top_k` chunks, even poor ones. Lower **distance** means closer
- Keep the database out of Git; it can be rebuilt from the documents

> **Interview tip:** If asked why RAG needs a vector database, explain that it stores each chunk's embedding together with its text and metadata, and uses an approximate nearest-neighbour index, such as HNSW, to find the closest chunks quickly, with metadata filters and updates or deletes as documents change. Mention a practical detail: record which embedding model built the index, because mixing models silently breaks retrieval.

---

## What Is Next

The database returned a **distance** for each chunk. The next topic explains what that number means, how it's calculated, and how to decide whether a chunk is close enough to use: **similarity search**.

---

**Sources**

- [Chroma documentation: Configuring collections](https://docs.trychroma.com/docs/collections/configure) — distance space (`cosine`, default `l2`) set when the collection is created
