# Embeddings

---

In **Retrieve, Augment, Generate**, keyword search made a mistake. For *"I submitted my assignment 2 days late. What happens?"*, it ranked **Attendance** first, because that chunk shares the words *"submitted"* and *"days"*.

Keyword search has two blind spots:

| Problem | Example |
|---|---|
| **Same words, different meaning** | *"submitted … days"* matches the medical-leave rule in Attendance |
| **Different words, same meaning** | *"What is the latest I can return to my room?"* shares no useful word with *"The hostel gates close at 10 pm"* |

A person understands that both questions are about the same thing. To search like a person, the computer needs a way to represent **meaning**. That's what **embeddings** do.

---

## What Is an Embedding?

An **embedding** is a **list of numbers that represents the meaning of a piece of text**.

Think of a map. Every place has coordinates, and places close together on the map have **similar** coordinates. Embeddings place text on a "map of meaning":

```text
                    ▲
                    │   • "When do hostel gates close?"
                    │   • "What's the latest I can return to my room?"
                    │
                    │                     • "Can my parents visit me?"
                    │
                    │
                    │  • "Late penalty for assignments"
                    │  • "I submitted my work 2 days late"
                    └──────────────────────────────────────────▶
```

Texts with **similar meaning** end up **close together**, even when they use different words. Texts about different things end up **far apart**, even when they share words.

A real map uses 2 numbers. An embedding uses **hundreds**, which lets it capture many sides of meaning at once: topic, intent, tone and more.

| Term | Meaning |
|---|---|
| **Embedding** (or **vector**) | The list of numbers for one piece of text |
| **Dimensions** | How many numbers are in the list, e.g. 384 |
| **Embedding model** | The AI model that turns text into embeddings |

An embedding model is **not** the same as the chat model you've been calling. It doesn't write text. It only turns text into numbers, which makes it much **smaller, faster and cheaper**.

---

## Where Do You Get Embeddings?

**Anthropic doesn't offer an embedding model.** Its documentation points to **Voyage AI** as one provider, and suggests comparing several. You have two kinds of option:

| | **Local model** | **Hosted API** |
|---|---|---|
| Example | `sentence-transformers` models | Voyage AI, and others |
| Runs on | Your own computer or server | The provider's servers |
| Cost | Free | Paid per token |
| API key | Not needed | Needed |
| Your text | **Stays on your machine** | Is sent to the provider |
| Quality | Good for many tasks | Usually better, especially for large or specialist collections |

This week, you'll use a **free local model**, so you can experiment without a key or a bill. The code is short either way, and switching later is easy (see **Choosing an Embedding Model**).

---

## Step 1 — Install the Library

In your `campus-help` project, with the virtual environment active:

```bash
pip install sentence-transformers
```

This also installs **PyTorch**, the library the model runs on, so it may take a few minutes.

The first time you use a model, it's **downloaded automatically** (about 90 MB for the one below) and saved on your computer. After that, it loads from your computer, with no internet needed.

---

## Step 2 — Your First Embeddings

Create **`try_embeddings.py`**:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

question = "What time do the hostel gates close?"
others = [
    "When must I be back in the hostel at night?",
    "What is the latest I can return to my room?",
    "Can my parents visit me?",
    "How many marks do I lose for a late submission?",
]

question_vector = model.encode(question)
other_vectors = model.encode(others)

print("Shape:", question_vector.shape)
print("First 5 numbers:", question_vector[:5].round(3))

print("\nHow similar is each sentence to the question?")
for sentence, score in zip(others, model.similarity(question_vector, other_vectors)[0]):
    print(f"  {score:.2f}  {sentence}")
```

Run `python try_embeddings.py`:

```text
Shape: (384,)
First 5 numbers: [ 0.076 -0.023 -0.079  0.04   0.025]

How similar is each sentence to the question?
  0.69  When must I be back in the hostel at night?
  0.39  What is the latest I can return to my room?
  0.19  Can my parents visit me?
  0.05  How many marks do I lose for a late submission?
```

### What you're seeing

| Part | Meaning |
|---|---|
| `SentenceTransformer("all-MiniLM-L6-v2")` | Loads a small English embedding model |
| `model.encode(text)` | Turns text into an embedding |
| `Shape: (384,)` | Each embedding is **384 numbers** |
| `model.similarity(...)` | A score for how close two embeddings are. Higher means more similar in meaning |

Look at the scores:

- The two questions about **getting back at night** score highest, including *"What is the latest I can return to my room?"*, which shares no useful word with the question
- A **related** hostel question (visitors) scores lower
- The **unrelated** late-penalty question scores almost **zero**

The numbers themselves mean nothing to a person. What matters is how **close** two embeddings are. You'll see exactly how that score is calculated in **Similarity Search**.

---

## Step 3 — Embed Your Chunks

Add the model name to **`.env`**:

```text
EMBEDDING_MODEL=all-MiniLM-L6-v2
```

Read it in **`app/config.py`**:

```python
EMBEDDING_MODEL = os.getenv("EMBEDDING_MODEL", "all-MiniLM-L6-v2")
```

Create **`app/embeddings.py`**:

```python
from sentence_transformers import SentenceTransformer

from app.config import EMBEDDING_MODEL

model = SentenceTransformer(EMBEDDING_MODEL)


def embed(texts: list[str]) -> list[list[float]]:
    vectors = model.encode(texts, normalize_embeddings=True)
    return vectors.tolist()
```

| Part | Why |
|---|---|
| Model loaded **once**, when the file is imported | Loading takes a few seconds, so don't repeat it for every question. This is the same idea as the shared AI client in Week 13 |
| `normalize_embeddings=True` | Scales every embedding to the same length, which makes comparing them simpler and faster (**Similarity Search**) |
| `.tolist()` | Converts to a plain Python list, ready to store in a database |
| One `embed()` for chunks **and** questions | Both **must** go through the same model (see below) |

Create **`try_embed_chunks.py`**:

```python
from pathlib import Path

from app.chunking import chunk_document
from app.embeddings import embed

chunks = [c for path in sorted(Path("docs").glob("*.md")) for c in chunk_document(path)]
vectors = embed([c["text"] for c in chunks])

print("Chunks:", len(chunks))
print("Vectors:", len(vectors), "×", len(vectors[0]), "numbers")
print(chunks[0]["id"], [round(x, 3) for x in vectors[0][:5]], "...")
```

Run it:

```text
Chunks: 7
Vectors: 7 × 384 numbers
academic_handbook-1 [0.089, 0.074, 0.0, -0.028, 0.007] ...
```

Every chunk now has an embedding. Notice that `encode()` takes a **list** of texts, so embed many chunks in one call. It's much faster than one at a time.

---

## Three Rules for Embeddings

### 1 — Use the same model for chunks and questions

Each embedding model has its **own** "map of meaning". Comparing a question embedded by model A with chunks embedded by model B is like comparing coordinates from two different maps. The numbers look fine, but the results are nonsense.

### 2 — Change the model, re-embed everything

If you switch to a better model, **every chunk must be embedded again**. Old and new embeddings can't be mixed. That's why the model name is a **setting** in `.env`, and why you should record it with your index (**Vector Databases**).

### 3 — Mind the input length limit

Every embedding model has a **maximum input length**. `all-MiniLM-L6-v2` reads up to **256 word pieces** and **silently ignores the rest**. Your 800-character chunk limit from **Ingestion and Chunking** stays safely inside this: about 150 to 200 word pieces. If you raise the chunk size, check it against your model's limit.

---

## Choosing an Embedding Model

| Question | Why it matters |
|---|---|
| **Which languages will questions be in?** | An English-only model can't match a Hindi question to an English rule |
| **How long are your chunks?** | They must fit the model's input limit |
| **Can your text leave your servers?** | If not, use a local model |
| **How large is your collection, and how specialist?** | Larger or specialist collections (legal, medical, code) may need a stronger, often hosted, model |
| **Is it good enough on your questions?** | Measure it with your golden set (**Retrieval Metrics**), not from a leaderboard |

### Example: questions in Hindi and Tamil

Many students may ask in Hindi, Tamil or another language, even when the handbook is in English. Here's what happened when the same three questions were tested with two models:

| Question | `all-MiniLM-L6-v2` (English) | `paraphrase-multilingual-MiniLM-L12-v2` |
|---|---|---|
| हॉस्टल का गेट कितने बजे बंद होता है? *(When do the hostel gates close?)* | Visitors ✗ | **Timings** ✓ |
| விடுதி வாயில் எத்தனை மணிக்கு மூடப்படும்? *(When do the hostel gates close?)* | Visitors ✗ | **Timings** ✓ |
| देर से जमा करने पर कितने अंक कटते हैं? *(How many marks are cut for late submission?)* | Assignment Submission ✗ | **Late Submissions** ✓ |

The multilingual model matched all three questions to the right English chunk. The English model got all three wrong. Switching is **one line** in `.env`:

```text
EMBEDDING_MODEL=paraphrase-multilingual-MiniLM-L12-v2
```

The multilingual model is a bigger download (about 470 MB), and you'd need to **re-embed all chunks** (rule 2). Test it on your own questions before deciding.

### Using a hosted model instead

With **Voyage AI**, the call looks like this. It needs a `VOYAGE_API_KEY` in `.env`:

```python
import voyageai

vo = voyageai.Client()  # reads VOYAGE_API_KEY from the environment
chunk_vectors = vo.embed(chunk_texts, model="voyage-4-lite", input_type="document").embeddings
question_vector = vo.embed([question], model="voyage-4-lite", input_type="query").embeddings[0]
```

Notice `input_type`: Voyage asks you to say whether the text is a **document** (a chunk) or a **query** (a question), which improves retrieval. Check the provider's current models and prices before choosing.

### Privacy

A hosted model means **your document text goes to another company**. For public handbooks, that's usually fine. For anything containing personal or confidential data, check what your organisation allows, or use a local model. These are the same questions as with the AI provider (Week 8, **Data Provenance**).

---

## Quick Recap

- An **embedding** is a list of numbers representing the **meaning** of text. Similar meaning gives close embeddings, even with different words
- An **embedding model** only turns text into numbers. It's smaller, faster and cheaper than a chat model
- Anthropic doesn't offer one. Use a **local** model (free, private) or a **hosted** one (often better, paid, your text is sent out)
- Load the model **once**; embed many texts in **one** call
- Use the **same model** for chunks and questions; changing it means **re-embedding everything**
- Keep chunks within the model's **input length limit**
- Choose by **language**, chunk length, privacy and measured quality. A multilingual model can match Hindi or Tamil questions to English documents

> **Interview tip:** If asked what embeddings are, explain that an embedding model converts text into a vector of numbers so that texts with similar meaning have nearby vectors, which lets you search by meaning rather than exact words. Then add the practical points: use the same model for documents and queries, re-embed everything when you change models, keep chunks within the model's input limit, and choose the model by language support, privacy needs and measured retrieval quality on your own data.

---

## What Is Next

Every chunk now has an embedding. Next, you need somewhere to **store** them, with their metadata, so they can be searched quickly. That's a **vector database**.

---

**Sources**

- [Anthropic: Embeddings](https://platform.claude.com/docs/en/build-with-claude/embeddings) — Anthropic doesn't offer an embedding model; Voyage AI models and code example
- [all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) — English, 384 dimensions, 256 word-piece input limit
- [paraphrase-multilingual-MiniLM-L12-v2 model card](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) — multilingual, 384 dimensions
- [Sentence Transformers documentation](https://sbert.net/docs/quickstart.html)
