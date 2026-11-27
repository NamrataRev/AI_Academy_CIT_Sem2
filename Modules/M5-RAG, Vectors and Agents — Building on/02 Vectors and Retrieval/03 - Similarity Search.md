# Similarity Search

---

In **Vector Databases**, every search result came with a **distance**: `0.36` for Late Submissions, `0.94` for a poor match. Lower meant closer.

But what exactly is that number? How is "close in meaning" turned into arithmetic? And how close is **close enough** to use?

This topic answers those three questions. Just enough maths to understand what's happening, and no more.

---

## Closeness as Direction

Go back to the "map of meaning" from **Embeddings**, and imagine each embedding as an **arrow** from the centre of the map.

- Texts about the **same thing** point in the **same direction**
- Texts about **unrelated things** point in **very different directions**

So the question *"how similar are these two texts?"* becomes *"how much do their arrows point the same way?"*

### A tiny example, with 2 numbers

| Text | Embedding (made up) |
|---|---|
| Question | `[3, 4]` |
| Chunk B | `[6, 8]` — same direction, just longer |
| Chunk C | `[4, -3]` — at a right angle to the question |

```text
        ▲         B [6,8]
        │        ↗
        │      ↗
        │    ↗ Question [3,4]
        │  ↗
        │↗
        ┼──────────────▶
         ↘
           ↘ C [4,-3]
```

B points exactly the same way as the question, so it's a **perfect match** in meaning. C points in a completely different direction, so it's **unrelated**. Real embeddings work the same way, just with 384 numbers instead of 2.

---

## Three Ways to Measure

| Measure | Idea | Range for text embeddings | Better match |
|---|---|---|---|
| **Cosine similarity** | How much do the arrows point the same way? Ignores length | Usually 0 to 1 (can go to −1) | **Higher** |
| **Dot product** | Multiply the numbers pair by pair, then add them up | Depends on length | **Higher** |
| **Euclidean distance** | Straight-line distance between the arrow tips | 0 upwards | **Lower** |

### Cosine similarity

For the example above:

| Pair | Cosine similarity | Meaning |
|---|---|---|
| Question and B | **1.0** | Same direction: perfect match |
| Question and C | **0.0** | Right angle: unrelated |

### Why normalising helps

In **Embeddings**, you used `normalize_embeddings=True`. That scales every arrow to **length 1**. Once all arrows are the same length:

- **Cosine similarity and dot product give the same number**, and the dot product is quicker to calculate
- All three measures put the chunks in the **same order**

So with normalised embeddings, the choice of measure doesn't change **which** chunks you get.

### Similarity vs distance

Chroma reports **cosine distance**, which is just:

```text
cosine distance = 1 − cosine similarity
```

| Cosine similarity | Cosine distance | Meaning |
|---|---|---|
| 1.0 | 0.0 | Same meaning |
| 0.64 | 0.36 | Close |
| 0.2 | 0.8 | Not related |

Same information, flipped around. **Similarity: higher is better. Distance: lower is better.** Always check which one a tool reports.

---

## Step 1 — Calculate It Yourself

Seeing the calculation once makes the vector database much less mysterious. Create **`try_similarity.py`**:

```python
from pathlib import Path

import numpy as np

from app.chunking import chunk_document
from app.embeddings import embed

chunks = [c for path in sorted(Path("docs").glob("*.md")) for c in chunk_document(path)]
chunk_vectors = np.array(embed([c["text"] for c in chunks]))

question = "I submitted my assignment 2 days late. What happens?"
question_vector = np.array(embed([question])[0])

scores = chunk_vectors @ question_vector      # one dot product per chunk

print(question)
for i in np.argsort(-scores):                 # highest score first
    print(f"  similarity {scores[i]:.2f}   distance {1 - scores[i]:.2f}   {chunks[i]['id']}")
```

| Part | What it does |
|---|---|
| `np.array(...)` | Turns the lists into a **NumPy** array, which is fast for maths. NumPy is installed with `sentence-transformers` |
| `chunk_vectors @ question_vector` | The `@` sign means **dot product**: one score for every chunk, in one step. The embeddings are normalised, so this **is** cosine similarity |
| `np.argsort(-scores)` | The positions of the chunks, sorted from highest score to lowest |

Run `python try_similarity.py`:

```text
I submitted my assignment 2 days late. What happens?
  similarity 0.64   distance 0.36   academic_handbook-3
  similarity 0.46   distance 0.54   academic_handbook-2
  similarity 0.31   distance 0.69   hostel_rules-1
  similarity 0.25   distance 0.75   academic_handbook-1
  similarity 0.25   distance 0.75   academic_handbook-4
  similarity 0.21   distance 0.79   hostel_rules-3
  similarity 0.16   distance 0.84   hostel_rules-2
```

The top three distances, **0.36, 0.54 and 0.69**, are **exactly** what Chroma returned in **Vector Databases**. The vector database is doing this same calculation, just organised to be fast at a large scale.

---

## Exact vs Approximate Search

| | **Exact search** | **Approximate search** |
|---|---|---|
| How | Compare the question with **every** chunk, as you just did | Use an index like **HNSW** to check only the most promising neighbourhood |
| Results | Always the true closest chunks | Almost always the true closest chunks |
| Speed | Fine for thousands of chunks; slow for millions | Fast even for millions |

For a college's documents, either works. Large systems use approximate search, because a tiny chance of missing one close chunk is worth a big gain in speed. Your golden set will show whether that ever matters (**Retrieval Metrics**).

---

## How Close Is Close Enough?

Search **always** returns the `top_k` closest chunks, even when nothing is really relevant. A **distance threshold** can drop chunks that are too far away: *"ignore anything with a distance above X"*.

But what should X be? There's no universal number. It depends on the embedding model and your documents. You find it by **testing**.

### Step 2 — Test a threshold

Create **`try_threshold.py`**, with some questions the documents **answer** and some they **don't**:

```python
from app.vector_store import search

answerable = [
    "What time do the hostel gates close?",
    "How many marks do I lose for a late submission?",
    "Who approves an extension?",
    "What if I miss classes because I was ill?",
    "Where do I report a broken fan in my room?",
]
not_answerable = [
    "Can I get an extension for my exam?",
    "When is the library open?",
    "What is the hostel fee?",
    "Can I pay my fees in instalments?",
    "Is there a dress code?",
]

for label, questions in [("ANSWERABLE", answerable), ("NOT ANSWERABLE", not_answerable)]:
    print(label)
    for question in questions:
        best = search(question, top_k=1)[0]
        print(f"  {best['distance']:.2f}  {question}")
```

Run it:

```text
ANSWERABLE
  0.21  What time do the hostel gates close?
  0.22  How many marks do I lose for a late submission?
  0.42  Who approves an extension?
  0.51  What if I miss classes because I was ill?
  0.65  Where do I report a broken fan in my room?
NOT ANSWERABLE
  0.39  Can I get an extension for my exam?
  0.58  When is the library open?
  0.58  What is the hostel fee?
  0.81  Can I pay my fees in instalments?
  0.81  Is there a dress code?
```

### What this shows

The two groups **overlap**. *"Can I get an extension for my exam?"* (0.39) is **closer** than *"broken fan"* (0.65), yet the documents can't answer it. It's about a **similar topic** (extensions), but not the **same question**.

| Threshold | Result |
|---|---|
| **0.4** (strict) | Wrongly drops 3 answerable questions, including *"broken fan"*. Students get "I don't know" for things the handbook covers |
| **0.75** (loose) | Keeps every answerable question. Drops the two clearly unrelated ones. Lets the near misses through |

**Embeddings measure how related a topic is, not whether a chunk contains the answer.** So no threshold can perfectly separate the two groups.

The practical approach uses **two layers**:

1. A **loose threshold** (here, about 0.75) removes clearly unrelated chunks. If nothing is left, reply "I couldn't find this" **without calling the AI**, which saves cost
2. For near misses, the **AI** decides whether the chunks actually answer the question, using the `answered` field and the source check from **Retrieve, Augment, Generate**

You'll add the threshold in **Retrieval Pipeline**. And whenever you change the embedding model or add many new documents, **run this test again**: the right threshold may move.

---

## Quick Recap

- Similar meaning means embeddings **pointing in the same direction**
- **Cosine similarity**: higher is better. **Cosine distance** = 1 − similarity: lower is better. Check which one a tool reports
- With **normalised** embeddings, cosine similarity equals the **dot product**, and all common measures give the same order
- A vector database does this same calculation, using **approximate** search to stay fast at large scale
- Search always returns the closest chunks, even irrelevant ones. A **distance threshold** helps, but choose it by **testing** answerable and unanswerable questions
- Embeddings measure **topic closeness**, not whether the answer is there. So use a **loose threshold** plus the AI's own "answered" check

> **Interview tip:** If asked how similarity search works, explain that the question and chunks are embedded, and the closest chunks are found by cosine similarity (or dot product when vectors are normalised), usually with an approximate nearest-neighbour index for speed. Then add the practical point: similarity scores measure topical closeness, not whether a chunk answers the question, so a threshold should be tuned on real answerable and unanswerable examples and combined with a check at the generation step.

---

## What Is Next

You now have every piece: chunks, embeddings, a vector database and similarity search. The next topic puts them together into one **retrieval pipeline**, with a threshold, filters for who can see which documents, and ways to improve results further.
