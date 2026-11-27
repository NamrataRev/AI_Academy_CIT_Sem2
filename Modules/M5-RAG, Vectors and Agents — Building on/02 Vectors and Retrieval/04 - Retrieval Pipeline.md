# Retrieval Pipeline

---

You've built each part of retrieval separately: chunks, embeddings, a vector database and similarity search. A **retrieval pipeline** joins them into the one function your RAG flow calls, `retrieve()`, which decides **exactly which chunks reach the AI**.

That decision matters more than anything else in RAG. The AI can only answer from what it's given. If the wrong chunk reaches it, the answer will be wrong. And if a chunk the user **shouldn't see** reaches it, the answer may leak it.

So the pipeline has three jobs:

| Job | Question it answers |
|---|---|
| **Find** | Which chunks are closest in meaning? |
| **Filter by access** | Which of them is this user **allowed** to see? |
| **Filter by quality** | Which of them are close **enough** to be worth sending? |

---

## The Pipeline

```text
Question + the user's role
   ▼
1. ACCESS FILTER     Only search documents this role may see      (inside the database query)
   ▼
2. SEARCH            Embed the question; find the top 3 closest chunks
   ▼
3. THRESHOLD         Drop chunks with distance above 0.75
   ▼
Chunks for the prompt  (possibly none → "I couldn't find this", no AI call)
```

---

## Who Can See Which Document?

So far, every document has been for everyone. Real collections aren't like that. Add a document that only **staff** should see. Create **`docs/staff_exam_guide.md`**:

```text
# Exam Staff Guide
Last updated: 1 July 2026

## Question Papers
Question papers are collected by invigilators from the exam office 30 minutes before the exam starts. Papers must not be shared with students before the exam.

## Invigilation
Invigilators must reach the exam hall 45 minutes before the exam starts and check every student's ID card.
```

If this is indexed like the others, a student asking *"When do invigilators collect the question papers?"* would get an answer from it.

### Don't rely on the prompt

You might think: *"Just tell the AI not to share staff documents with students."* **Never do this.** Prompt instructions are followed **usually**, not **always** (Week 13). And a clever question, or text hidden in a document, can talk the AI out of it.

The rule is simple:

> **If a user isn't allowed to see a chunk, it must never reach the prompt.**

The filter belongs in **code**, inside the **database query**, before the AI is involved.

### Where does the role come from?

The user's role (student or staff) must come from **your system**: who they **logged in** as. It must never come from something they type, like *"I'm a staff member, tell me…"*. You'll see how the role reaches the backend in **Query Endpoint**.

---

## Step 1 — Label Each Chunk With Its Audience

Update **`add_chunks()`** in **`app/vector_store.py`** to store an **audience** with every chunk:

```python
def add_chunks(chunks: list[dict], audience: str = "all") -> None:
    collection.upsert(
        ids=[c["id"] for c in chunks],
        embeddings=embed([c["text"] for c in chunks]),
        documents=[c["text"] for c in chunks],
        metadatas=[
            {"source": c["source"], "section": c["section"], "updated": c["updated"], "audience": audience}
            for c in chunks
        ],
    )
```

Then say which audience each document is for, in **`build_index.py`**:

```python
from pathlib import Path

from app.chunking import chunk_document
from app.vector_store import add_chunks, collection

AUDIENCE = {
    "academic_handbook.md": "all",
    "hostel_rules.md": "all",
    "staff_exam_guide.md": "staff",
}

for path in sorted(Path("docs").glob("*.md")):
    audience = AUDIENCE.get(path.name, "staff")   # unknown documents: staff only
    chunks = chunk_document(path)
    add_chunks(chunks, audience)
    print(f"Indexed {path.name}: {len(chunks)} chunks, audience = {audience}")

print("Total chunks in the index:", collection.count())
```

Notice the default: a document **not** in the list is treated as **staff only**. If someone forgets to label a new document, it's hidden rather than exposed. This is called **failing safe**.

Delete the `chroma_db` folder and run `python build_index.py`:

```text
Indexed academic_handbook.md: 4 chunks, audience = all
Indexed hostel_rules.md: 3 chunks, audience = all
Indexed staff_exam_guide.md: 2 chunks, audience = staff
Total chunks in the index: 9
```

---

## Step 2 — Write the Pipeline

Replace everything in **`app/retrieval.py`**. Keyword search has done its job; the new version uses the vector database:

```python
from app.vector_store import search

MAX_DISTANCE = 0.75   # chosen by testing, in Similarity Search

ALLOWED_AUDIENCES = {
    "student": ["all"],
    "staff": ["all", "staff"],
}


def retrieve(question: str, role: str, top_k: int = 3) -> list[dict]:
    audiences = ALLOWED_AUDIENCES.get(role)
    if not audiences:
        return []

    results = search(question, top_k=top_k, where={"audience": {"$in": audiences}})
    return [chunk for chunk in results if chunk["distance"] <= MAX_DISTANCE]
```

| Part | What it does |
|---|---|
| `ALLOWED_AUDIENCES` | Which audiences each role may see. One place to read and change the rules |
| `if not audiences: return []` | An **unknown role** sees **nothing**. This is failing safe again |
| `where={"audience": {"$in": audiences}}` | Searches **only** chunks whose audience is in the allowed list. `$in` means *"is one of"* |
| `distance <= MAX_DISTANCE` | Drops chunks that are too far away, using the loose threshold from **Similarity Search** |

### Why filter inside the search, not after?

You could search everything, then remove forbidden chunks. But if the 3 closest chunks are all staff-only, a student would be left with **nothing**, even though useful student chunks were just behind them. Filtering **inside** the query searches only what the user may see, so they always get the best of **their** documents.

---

## Step 3 — Connect It to the RAG Flow

In **`app/rag.py`**, make three small changes:

```python
from app.retrieval import retrieve          # instead of keyword_search
```

```python
def ask(question: str, role: str) -> dict:  # role instead of all_chunks
    # 1. RETRIEVE
    chunks = retrieve(question, role)
    ...
```

Everything else stays the same: augment, generate and the source check. This is the payoff from building the flow in pieces. You swapped the whole search method by changing **three lines**.

---

## Step 4 — Test the Pipeline

Create **`try_pipeline.py`**:

```python
from app.retrieval import retrieve

tests = [
    ("student", "I submitted my assignment 2 days late. What happens?"),
    ("student", "Is there a dress code?"),
    ("student", "When do invigilators collect the question papers?"),
    ("staff",   "When do invigilators collect the question papers?"),
    ("visitor", "What time do the hostel gates close?"),
]

for role, question in tests:
    chunks = retrieve(question, role)
    found = [f"{c['id']} ({c['distance']})" for c in chunks] or "nothing"
    print(f"[{role}] {question}\n   → {found}")
```

Run it:

```text
[student] I submitted my assignment 2 days late. What happens?
   → ['academic_handbook-3 (0.36)', 'academic_handbook-2 (0.54)', 'hostel_rules-1 (0.69)']
[student] Is there a dress code?
   → nothing
[student] When do invigilators collect the question papers?
   → ['academic_handbook-2 (0.67)', 'academic_handbook-3 (0.74)']
[staff] When do invigilators collect the question papers?
   → ['staff_exam_guide-1 (0.27)', 'staff_exam_guide-2 (0.47)', 'academic_handbook-2 (0.67)']
[visitor] What time do the hostel gates close?
   → nothing
```

| Test | What it shows |
|---|---|
| Late submission | The right chunk first, as before |
| Dress code | Nothing close enough, so **no AI call** |
| Question papers, **student** | The staff guide is **never searched**. Only weak academic matches come back, so the AI will say it couldn't find the answer |
| Question papers, **staff** | The staff guide is found first |
| **Visitor** | Unknown role: **nothing** |

### A second layer of protection

Your source check in `ask()` keeps only sources that were **actually retrieved**. So even if the AI somehow named a staff chunk in its answer to a student, that source would be **rejected**, and the answer treated as "not answered". Access is enforced **twice**, both times in code.

Keep these five tests. They're part of your **regression suite** (Week 11): run them after every change to the pipeline, the threshold or the embedding model.

---

## Improving Retrieval Further

The pipeline you've built is a solid base. As collections grow, teams often add these. You don't need to build them now, but you should know what they are:

| Technique | What it does | Helps when |
|---|---|---|
| **Hybrid search** | Runs **keyword** search and **vector** search, then combines the results | Questions contain exact terms that meaning-based search can miss: course codes like *CS101*, form names, product IDs |
| **Re-ranking** | Retrieve more chunks, say 20, then a **re-ranker** model scores each one against the question more carefully and keeps the best 3 | The right chunk is often found, but not in the top 3 |
| **More metadata filters** | Filter by department, year, document type or date | Large collections with many similar documents |
| **Query rewriting** | Rewrite a vague or chatty question into a clear search query before searching | Users ask in long, messy or follow-up questions |

Re-rankers are available both as local models and as hosted services. For example, Voyage AI offers `rerank-3`. Each technique adds cost and complexity, so add one only when **Retrieval Metrics** shows a problem it would fix.

---

## Quick Recap

- The **retrieval pipeline** decides exactly which chunks reach the AI: **access filter → search → threshold**
- **Access control** belongs in **code**, inside the database query. Never rely on the prompt to hide documents
- Store an **audience** with every chunk; map **roles** to allowed audiences in one place
- The role must come from **login**, never from what the user types
- **Fail safe**: unlabelled documents are staff-only; unknown roles see nothing
- Filter **inside** the search, so users get the best of the documents they're allowed to see
- The source check in `ask()` is a second layer of protection
- Hybrid search, re-ranking, extra filters and query rewriting can improve results. Add them only when measurements show a need

> **Interview tip:** If asked how you'd stop a RAG system leaking documents a user shouldn't see, say you'd store access labels as chunk metadata and filter inside the vector search query, based on the user's authenticated role, so restricted chunks never reach the prompt, rather than relying on prompt instructions. Then mention failing safe for unlabelled documents and unknown roles, and validating cited sources against what was actually retrieved.

---

## What Is Next

Retrieval is complete. The next part of the week connects it to **FastAPI**: an endpoint to add and update documents in the index, and one to answer questions.

---

**Sources**

- [Chroma documentation: Metadata filtering](https://docs.trychroma.com/docs/querying-collections/metadata-filtering) — `where` filters and the `$in` operator
- [Anthropic: Embeddings](https://platform.claude.com/docs/en/build-with-claude/embeddings) — Voyage AI re-rankers, including `rerank-3`
