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

You've seen this pattern before. In Week 4, the FAQ assistant gave wrong answers when the handbook was out of date. In Week 6, the admissions assistant would have quoted the wrong fees from PDFs that disagreed. **The AI was fine both times. The data it relied on wasn't.**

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

---

## Quick Recap

- Garbage in, garbage out: output can only be as good as the data put in
- With AI, it's worse — AI makes bad results look convincing, repeats mistakes at scale, and can learn errors as patterns
- Every data problem has a matching symptom in AI output
- When AI output looks wrong, check the data first, then the instructions, then the model
- Data quality sets the ceiling for AI quality

> **Interview tip:** If asked why data quality matters for AI, explain that AI makes bad data look convincing — a wrong answer comes out as neat and confident as a right one. Give a simple before-and-after example, like the same AI flagging very different people when run on messy versus clean data.

---

## What Is Next

The next topic looks at **real case examples** — well-known situations where poor data led AI systems to make serious mistakes.
