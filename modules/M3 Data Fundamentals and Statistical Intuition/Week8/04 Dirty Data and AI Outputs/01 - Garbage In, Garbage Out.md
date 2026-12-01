# Garbage In, Garbage Out

---

To show the principal why all the cleaning was worth it, the team runs the AI **twice**: once on the original messy spreadsheet, and once on the clean data.

| | Messy data | Clean data |
|---|---|---|
| Students flagged as "needs support" | 140 | 85 |
| Flagged in **both** lists | 60 | 60 |

Look closely at what that means:

- **80 students** were flagged by the messy run, but don't actually need support — teachers would have spent time on them for nothing
- **25 students** who really need support were **missed** by the messy run — including the student who was in hospital for two months

Same AI. Same question. The only thing that changed was the data.

And the messy list **looked just as convincing** as the clean one — neat, sorted, confident. Nobody could have told which was wrong just by reading it.

How did the team know which list was right? **Teachers checked each flagged student's records by hand.** A confirmed, trusted answer like this is called **ground truth**: what is actually true, used to judge whether the AI got it right.

---

## Garbage In, Garbage Out

There's an old saying in computing: **garbage in, garbage out** — often written **GIGO**.

It means: **a system's output can only be as good as the data you put in.** If the data is wrong, the result will be wrong — no matter how clever the system is.

Think of a calculator. Type in the wrong numbers, and it will give you a wrong answer — instantly, and with perfect confidence.

---

## Why GIGO Is Worse With AI

GIGO applies to every system. With AI, it's more dangerous, for three reasons.

**1 — AI makes garbage look good**
A messy spreadsheet looks messy. But an AI turns messy data into a clean, confident list or a fluent paragraph. The mess is hidden behind good presentation.

**2 — AI repeats mistakes at scale**
One wrong mark in a spreadsheet affects one row. An AI using that data makes the same mistake for every student, every week — until someone notices.

**3 — AI can learn the garbage**
If an AI is trained on data with errors, it learns the errors as if they were patterns. Fix the data later, and the AI may still carry the wrong lessons.

---

## Two Ways Data Reaches an AI

An **AI model** is the part of an AI system that has learned patterns and produces answers. Data reaches it in two ways:

| Way | What it means | Example |
|---|---|---|
| **Training** | The model **learns** from lots of examples, before it's used | Past students' records, with whether each one later needed support |
| **Inference** | The trained model **uses** what it learned to answer something new | This month's spreadsheet, given to the AI to flag students |

The data used for learning is called **training data**. GIGO applies to both: bad training data teaches wrong lessons; bad input at inference time gives wrong answers. Sunrise College's problem was bad **input** data.

### Features and labels

In training data, each example has two parts:

- **Features**: the information the model looks at, like marks, attendance and comments
- **Label**: the answer it should learn to give, like "needs support: yes" or "no"

If the labels are wrong, for example a student marked "no" who really needed support, the model learns the wrong answer. Labels are a common source of garbage. You'll see why in **Sources of Bias**.

### Training data and test data

Before an AI is used, it must be checked on examples it has **never seen**. So the data is divided in two. This is called a **train/test split**:

```text
ALL LABELLED DATA (e.g. 1,000 past students)
   ├── TRAINING DATA  (800)  → the model learns from these
   └── TEST DATA      (200)  → kept aside, used only to check the model
```

Like an exam: if students see the exact questions beforehand, a high score proves nothing. **Test data must never be used for training.** If it leaks in, the results look better than they really are. Week 9 calls this **leakage**. Many teams also keep a third part, a **validation set**, for adjusting the model before the final test.

---

## How Each Problem Shows Up in AI Output

Every data problem from this week has a matching symptom in what the AI produces:

| Data problem | What the AI does | Sunrise College result |
|---|---|---|
| **Missing values filled with 0** | Treats missing as real | Students who attended daily flagged as "never attended" |
| **Duplicates** | Counts some records twice | One student flagged twice; averages pushed up |
| **Wrong types** | Skips or misreads values | Marks stored as text ignored |
| **Outliers deleted** | Never sees the rare cases | Hospitalised student missed |
| **Encoding errors** | Can't read some text | All Hindi comments ignored |
| **Old data mixed in** | Uses out-of-date facts | Decisions based on last semester |

You've seen this pattern before. In Week 4, the FAQ assistant gave wrong answers when the handbook was out of date. In Week 6, the clinic assistant would have given patients the wrong doctor timings if it had read them from an out-of-date paper register. **The AI was fine both times. The data it relied on wasn't.**

---

## When AI Output Looks Wrong, Check the Data First

When an AI gives a strange result, the first instinct is to blame the AI — change the model, rewrite the instructions.

Often, the faster fix is to check the data first:

```text
AI output looks wrong
   ↓
1. Check the data it used     ← most problems are here
   ↓
2. Check the instructions
   ↓
3. Check the model
```

At Sunrise College, changing the AI model would have changed nothing. The 450-out-of-100 mark would still have been there.

---

## The Data Sets the Ceiling

A simple way to remember all of this:

```text
AI quality ≤ Data quality
```

A better AI model can make **better use** of good data. It can't make bad data good. The quality of your data sets the **ceiling** for how good your AI can be.

Focusing on improving the **data** rather than changing the model is called **data-centric AI**. Many teams find it's the quickest way to better results, and it's exactly what this week is about.

---

## Key Terms

| Term | Meaning |
|---|---|
| **GIGO** | Garbage in, garbage out: output can only be as good as the input |
| **Ground truth** | The confirmed, correct answer, used to check whether the AI got it right |
| **AI model** | The part of an AI system that has learned patterns and produces answers |
| **Training / inference** | Training: the model learns from examples. Inference: it uses what it learned to answer something new |
| **Training data** | The examples a model learns from |
| **Features / labels** | Features: the information the model looks at. Label: the answer it should learn to give |
| **Train/test split** | Dividing data into a part to learn from and a part kept aside for checking |
| **Test data** | Examples the model has never seen, used only to check it |
| **Validation set** | A third part, used to adjust the model before the final test |
| **Data-centric AI** | Improving results by improving the data, rather than the model |

---

## Quick Recap

- Garbage in, garbage out: output can only be as good as the data put in
- With AI, it's worse — AI makes bad results look convincing, repeats mistakes at scale, and can learn errors as patterns
- Data reaches a model in two ways: **training** (learning) and **inference** (answering). Bad data harms both
- Training data has **features** and **labels**. Wrong labels teach wrong answers
- Check a model on **test data** it has never seen; never let test data leak into training
- Judge results against **ground truth**
- Every data problem has a matching symptom in AI output
- When AI output looks wrong, check the data first, then the instructions, then the model
- Data quality sets the ceiling for AI quality. Improving the data first is **data-centric AI**

> **Interview tip:** If asked why data quality matters for AI, explain that AI makes bad data look convincing — a wrong answer comes out as neat and confident as a right one. Give a simple before-and-after example, like the same AI flagging very different people when run on messy versus clean data, checked against ground truth. Mention that bad data harms both training and inference, and that test data must be kept separate from training data.

---

## What Is Next

The next topic looks at **real case examples** — well-known situations where poor data led AI systems to make serious mistakes.
