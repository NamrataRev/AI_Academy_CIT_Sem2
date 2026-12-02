# Retrieval Metrics

---

The Campus Help API works. You've tried a few questions in Swagger and the answers looked right.

But "looked right on a few questions" is how the Week 4 FAQ assistant got into trouble. Before trusting a RAG system, and before changing anything in it, you need to **measure** it.

A RAG answer can go wrong in two places:

| Where | What goes wrong | Measured by |
|---|---|---|
| **Retrieval** | The right chunk isn't found, so the AI never sees the answer | **Retrieval metrics**: this topic |
| **Generation** | The right chunk is found, but the AI misreads it or adds to it | **Faithfulness and answer quality**: next topic |

Measure retrieval **first**. If the right chunk never reaches the AI, no prompt can fix the answer. And most RAG failures are retrieval failures (**Why RAG**).

Retrieval metrics have a big practical advantage: they need **no AI calls**. Retrieval runs locally, so you can test hundreds of questions in seconds, for free, as often as you like.

---

## Step 1 — Build a Golden Set

In Week 11, you built a **golden dataset**: inputs paired with the correct outputs. For retrieval, each case is a **question**, the **role** asking it, and the chunk ids that **should** be found.

Create **`golden_retrieval.json`** in the project folder:

```json
[
  {"question": "How many marks do I lose for a late submission?", "role": "student", "relevant": ["academic_handbook-3"]},
  {"question": "I submitted my assignment 2 days late. What happens?", "role": "student", "relevant": ["academic_handbook-3"]},
  {"question": "What is the minimum attendance required?", "role": "student", "relevant": ["academic_handbook-1"]},
  {"question": "What if I miss classes because I was ill?", "role": "student", "relevant": ["academic_handbook-1"]},
  {"question": "By what time must I submit my assignment?", "role": "student", "relevant": ["academic_handbook-2"]},
  {"question": "Who approves an extension?", "role": "student", "relevant": ["academic_handbook-4"]},
  {"question": "How do I ask for more time on an assignment?", "role": "student", "relevant": ["academic_handbook-4"]},
  {"question": "What time do the hostel gates close?", "role": "student", "relevant": ["hostel_rules-1"]},
  {"question": "Can my parents visit me in my room?", "role": "student", "relevant": ["hostel_rules-2"]},
  {"question": "Where do I report a broken fan in my room?", "role": "student", "relevant": ["hostel_rules-3"]},
  {"question": "हॉस्टल का गेट कितने बजे बंद होता है?", "role": "student", "relevant": ["hostel_rules-1"]},
  {"question": "देर से जमा करने पर कितने अंक कटते हैं?", "role": "student", "relevant": ["academic_handbook-3"]},
  {"question": "விடுதி வாயில் எத்தனை மணிக்கு மூடப்படும்?", "role": "student", "relevant": ["hostel_rules-1"]},
  {"question": "When do invigilators collect the question papers?", "role": "staff", "relevant": ["staff_exam_guide-1"]},
  {"question": "When do invigilators collect the question papers?", "role": "student", "relevant": []},
  {"question": "Is there a dress code?", "role": "student", "relevant": []},
  {"question": "When is the library open?", "role": "student", "relevant": []},
  {"question": "Can I pay my fees in instalments?", "role": "student", "relevant": []}
]
```

### What makes a good retrieval golden set

| Include | Example from the set |
|---|---|
| **Plain questions** that use the document's own words | *"How many marks do I lose for a late submission?"* |
| **Reworded questions** that use different words | *"What if I miss classes because I was ill?"* for the medical-leave rule |
| **Other languages** students really use | Hindi and Tamil questions |
| **Every role** | A staff question, asked as staff **and** as a student |
| **Questions the documents can't answer** | `"relevant": []`. Retrieval should ideally find **nothing** |
| **Real questions** | Once the API is live, add questions from real use, especially ones that failed |

**Where do real questions come from?** Your logs deliberately don't store question text. So collect them **with permission**: ask students and staff to try the assistant and share their questions, or review support emails the college already receives. Remove any personal details before adding them.

Notice that **one document can have several golden questions**. A question asked in different words is a different test.

---

## Step 2 — The Metrics

### Hit rate @ k

**Did the right chunk appear anywhere in the top k results?**

```text
Hit rate @3 = questions where a relevant chunk was in the top 3 ÷ answerable questions
```

This is the most important retrieval metric. If it's low, the AI often **never sees** the answer. It's also called **recall @ k**.

### MRR: Mean Reciprocal Rank

**How high up was the right chunk?** For each question, score **1 ÷ the rank** of the first relevant chunk:

| Right chunk was… | Score |
|---|---|
| 1st | 1 ÷ 1 = **1.0** |
| 2nd | 1 ÷ 2 = **0.5** |
| 3rd | 1 ÷ 3 = **0.33** |
| Not found | **0** |

**MRR** is the average of these scores. An MRR near 1.0 means the right chunk is usually **first**. Rank matters because the AI tends to rely most on the best match, and because a smaller `top_k` saves tokens.

### Two more checks for this system

| Check | Target | Why |
|---|---|---|
| **Nothing retrieved** for unanswerable questions | As high as possible | Each one saves an AI call and removes a chance to guess. But the AI's "answered" check is the backup (**Similarity Search**), so this needn't be 100% |
| **Staff chunks shown to students** | **Exactly 0** | This is an access-control failure, not a quality issue. Any number above zero blocks a release |

The last check is like the safety rule in Week 13: some things aren't averaged in with the rest. They **must** pass.

---

## Step 3 — Write the Evaluation Script

Create **`evaluate_retrieval.py`**:

```python
import json

from app.config import EMBEDDING_MODEL
from app.retrieval import retrieve

with open("golden_retrieval.json", encoding="utf-8") as f:
    golden = json.load(f)

hits, reciprocal_ranks, empty_when_expected, leaks = [], [], [], 0
misses = []

for case in golden:
    retrieved = retrieve(case["question"], case["role"])
    ids = [c["id"] for c in retrieved]

    if case["role"] == "student" and any(i.startswith("staff_") for i in ids):
        leaks += 1

    if case["relevant"]:                      # answerable question
        rank = next((n for n, i in enumerate(ids, start=1) if i in case["relevant"]), None)
        hits.append(rank is not None)
        reciprocal_ranks.append(1 / rank if rank else 0)
        if rank != 1:
            misses.append((case["question"], case["relevant"], ids))
    else:                                     # not answerable
        empty_when_expected.append(len(ids) == 0)

print(f"Embedding model: {EMBEDDING_MODEL}")
print(f"Answerable questions:   {len(hits)}")
print(f"  Hit rate @3:          {sum(hits) / len(hits):.0%}")
print(f"  MRR:                  {sum(reciprocal_ranks) / len(reciprocal_ranks):.2f}")
print(f"Not-answerable questions: {len(empty_when_expected)}")
print(f"  Nothing retrieved:    {sum(empty_when_expected)} of {len(empty_when_expected)}")
print(f"Staff chunks shown to students: {leaks}")

print("\nNot ranked first:")
for question, relevant, ids in misses:
    print(f"  {question}\n     expected {relevant}, got {ids}")
```

| Part | What it does |
|---|---|
| `retrieve(...)` | Runs the **real** pipeline: access filter, search and threshold. So you're testing what students actually get |
| `next((n for n, i in enumerate(ids, start=1) if ...), None)` | Finds the **rank** of the first relevant chunk, or `None` if it isn't there |
| `misses` | Every question where the right chunk wasn't **first**, so you can look at **why** |

The file opens with `encoding="utf-8"` so the Hindi and Tamil questions are read correctly on every computer.

---

## Step 4 — Run It and Read the Results

Run `python evaluate_retrieval.py`:

```text
Embedding model: all-MiniLM-L6-v2
Answerable questions:   14
  Hit rate @3:          71%
  MRR:                  0.71
Not-answerable questions: 4
  Nothing retrieved:    2 of 4
Staff chunks shown to students: 0

Not ranked first:
  How do I ask for more time on an assignment?
     expected ['academic_handbook-4'], got ['academic_handbook-2', 'academic_handbook-3', 'hostel_rules-1']
  हॉस्टल का गेट कितने बजे बंद होता है?
     expected ['hostel_rules-1'], got []
  देर से जमा करने पर कितने अंक कटते हैं?
     expected ['academic_handbook-3'], got []
  விடுதி வாயில் எத்தனை மணிக்கு மூடப்படும்?
     expected ['hostel_rules-1'], got []
```

The numbers say **how much** is failing. The list of misses says **why**. Always read the misses. This is the **error analysis** step of the **EDD loop** (Week 11).

| Miss | Cause |
|---|---|
| All 3 Hindi and Tamil questions: **nothing retrieved** | The English model can't match them, so every chunk is beyond the threshold |
| *"more time on an assignment"* | The Extensions chunk says *"extension request"*, not *"more time"*, and the small model didn't connect them |

MRR equals the hit rate here because every hit was ranked **first**. The failures are all-or-nothing.

---

## Step 5 — Use the Metrics to Make a Decision

The misses point to a fix you saw in **Embeddings**: a multilingual model. Now you can **measure** whether it helps, instead of guessing. Build a **separate** index with it, so the current one isn't touched:

```bash
# Mac/Linux
EMBEDDING_MODEL=paraphrase-multilingual-MiniLM-L12-v2 VECTOR_DB_PATH=chroma_multi python build_index.py
EMBEDDING_MODEL=paraphrase-multilingual-MiniLM-L12-v2 VECTOR_DB_PATH=chroma_multi python evaluate_retrieval.py
```

On Windows, set the two values in `.env` instead, run both scripts, then change them back.

```text
Embedding model: paraphrase-multilingual-MiniLM-L12-v2
Answerable questions:   14
  Hit rate @3:          93%
  MRR:                  0.93
Not-answerable questions: 4
  Nothing retrieved:    2 of 4
Staff chunks shown to students: 0

Not ranked first:
  How do I ask for more time on an assignment?
     expected ['academic_handbook-4'], got ['academic_handbook-2', 'academic_handbook-3', 'academic_handbook-1']
```

| | English model | Multilingual model |
|---|---|---|
| Hit rate @3 | 71% | **93%** |
| MRR | 0.71 | **0.93** |
| Hindi and Tamil questions | 0 of 3 | **3 of 3** |
| Staff chunks shown to students | 0 | 0 |
| Download size | About 90 MB | About 470 MB |

Now the decision has **evidence**: if students ask in Hindi or Tamil, the multilingual model is clearly better. And because both models use the same threshold of 0.75, also re-run the threshold test from **Similarity Search** before switching. A new model means new distances.

### What about the remaining miss?

Both models miss *"more time on an assignment"*. Possible fixes include:

- **Improve the document**: a heading like *"Extensions (extra time for assignments)"* gives the search more to match. Writing documents so they're easy to find is a real and cheap fix
- **Hybrid search** or **re-ranking** (**Retrieval Pipeline**)

Make **one** change, run the evaluation again, and keep the change only if the numbers improve **without** breaking anything else. That's the **evaluation-driven** loop from Week 11.

### Be careful with small numbers

With 14 answerable questions, **one** question is worth about **7 percentage points**. A change from 86% to 93% might just be one lucky question. Remember **sampling** and the **margin of error** from Week 9: grow the golden set over time, especially with real questions, before trusting small differences.

---

## Make It Part of Every Change

Add `evaluate_retrieval.py` to your **regression suite** (Week 11). Run it **before** and **after** any change to:

- Documents, or how they're chunked
- The embedding model
- `top_k` or the distance threshold
- The access rules

And set a simple rule for release:

```text
Release only if:   Hit rate @3 does not drop
                   AND staff chunks shown to students = 0
```

---

## Quick Recap

- Measure **retrieval** before generation: if the right chunk isn't found, no prompt can fix the answer
- Retrieval tests need **no AI calls**: they're fast, free and repeatable
- A **golden set** pairs questions and roles with the chunk ids that should be found. Include rewordings, other languages, every role and unanswerable questions
- **Hit rate @ k**: was the right chunk in the top k? **MRR**: how high up was it?
- Some checks, like **access leaks = 0**, must pass. They're not averaged
- Always read the **misses**: the numbers say how much, the misses say why
- Use the metrics to compare options, like two embedding models, and change **one thing at a time**
- Small golden sets give **noisy** numbers. Grow them with real questions

> **Interview tip:** If asked how you'd evaluate a RAG system's retrieval, describe a golden set of questions labelled with the chunks that should be retrieved, including paraphrases, other languages, different user roles and unanswerable questions, then measuring hit rate (recall) at k and MRR, with hard checks such as zero access-control leaks. Emphasise reading the failures, changing one thing at a time, and running the evaluation on every change to documents, chunking, embedding model or thresholds.

---

## What Is Next

Finding the right chunk is only half the job. The next topic checks the other half: does the AI's answer **stick to** the chunks it was given, and is it actually useful? That's **faithfulness and answer quality**.
