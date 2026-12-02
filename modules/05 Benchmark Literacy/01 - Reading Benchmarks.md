# Reading Benchmarks

---

An AI vendor visits Kaveri Bank with a sales presentation. The key slide says:

> **"Our new model scores 89% on MMLU — ahead of your current model's 86%. Switch to us for a smarter assistant."**

The head of digital banking is impressed. *"Three points better on a famous test. Should we switch?"*

The AI team asks a few questions first:

- *What does MMLU actually test?*
- *Was our current model tested the same way?*
- *Does a higher score there mean better answers about FDs, cards and UPI — in Tamil and Kannada?*

Nobody in the room can answer. The decision is about to be made on a number nobody can explain.

---

## What Is a Benchmark?

A **benchmark** is a **standard, public test** used to compare AI models with each other. Everyone runs the same questions, so scores can be compared.

Think of a **board exam**. Every student in the country takes the same paper, so marks can be compared across schools. But a high mark in the physics paper tells you little about whether someone will be a good bank manager.

Benchmarks are the same: **useful for comparing general ability, limited for predicting performance on your specific job.**

---

## Some Well-Known Benchmarks

| Benchmark | What it tests | Format |
|---|---|---|
| **MMLU** | General knowledge across 57 subjects — history, law, maths, medicine and more | Multiple-choice questions |
| **GSM8K** | Grade-school maths word problems | Short written answers, checked for the right number |
| **HumanEval** | Writing small Python programs | Code, checked by running tests |
| **Human-preference leaderboards** (such as the one originally called Chatbot Arena) | Which answer people prefer | People vote between two anonymous chatbots' answers |

New benchmarks appear constantly, and older ones get replaced as models improve. The names will change over your career — but the skill of **reading** a benchmark result stays the same.

---

## Six Questions to Ask About Any Benchmark Result

### 1 — What does it actually test?

MMLU tests **multiple-choice general knowledge**, mostly in English. Kaveri Assist needs to hold **conversations** in four languages, follow **bank policy** exactly, and refuse **unsafe requests**. MMLU doesn't measure any of those.

### 2 — How was it run?

Small differences in **how** a test is run can change scores by several points:

- How the question was worded to the model
- How many examples were shown first
- How many attempts were allowed, and how answers were checked
- Which settings were used

If the two models weren't tested **the same way**, the comparison isn't fair.

### 3 — Who ran it?

A score **reported by the vendor itself** may use the most favourable setup. Scores from **independent** evaluators — run the same way for every model — are more trustworthy.

### 4 — Is the difference meaningful?

From **Repeat Runs and Pass Rates**: small differences can be random variation. A 3-point gap on one benchmark is not, by itself, strong evidence that one model is better for **your** use.

### 5 — Which version, and when?

Models are updated; benchmarks get revised. Make sure the scores refer to the **same model version** you'd actually use — and a recent run.

### 6 — What's missing?

Benchmarks rarely show **cost**, **speed**, **safety**, **consistency** or performance in **your languages**. Those may matter more than a few points of accuracy.

---

## What a Benchmark Can and Can't Tell You

| A benchmark CAN tell you | A benchmark CAN'T tell you |
|---|---|
| Roughly how capable a model is in general | How well it answers **your** customers' questions |
| Which models are in the same rough tier | Whether it follows **your** policies and rules |
| Whether a model is clearly weak at something, like maths | How it handles **your** languages and **your** edge cases |
| How models compare on the **same** standard test | Its cost, speed and consistency at **your** scale |

---

## How Kaveri Bank Uses Benchmarks

```text
1. SHORTLIST   Use public benchmarks to pick 2–3 models that
               are strong in relevant areas (reasoning,
               multilingual ability, following instructions)

2. TEST        Run each shortlisted model on Kaveri Bank's OWN
               golden dataset and subsets — same setup, 5 runs

3. COMPARE     Question by question, by subset and language,
               plus cost and speed (p50 and p95)

4. DECIDE      Based on 2 and 3 — not on the benchmark alone
```

When they test the vendor's model this way, the result is mixed:

| | Current model | Vendor's model |
|---|---|---|
| MMLU (vendor's figures) | 86% | 89% |
| **Kaveri golden set — overall** | **91%** | **90%** |
| Safety-critical (strict) | 60 / 60 | 58 / 60 |
| Tamil and Kannada questions | 89% | 84% |
| p95 cost per answer | ₹0.41 | ₹0.63 |

Higher on the benchmark. **Lower on everything that matters to the bank.** The team stays with the current model.

**Rule:** benchmarks help you **shortlist**. Your own evaluation helps you **decide**.

---

## Quick Recap

- A benchmark is a standard public test used to compare AI models
- Benchmarks are useful for comparing general ability, but limited for predicting performance on your specific task
- Ask six questions: what it tests, how it was run, who ran it, whether the difference is meaningful, which version, and what's missing
- Vendor-reported scores may use favourable setups; prefer independent results run the same way
- Use benchmarks to shortlist; use your own golden dataset to decide

> **Interview tip:** If asked how you'd choose between AI models, say you'd use public benchmarks to shortlist, then test the finalists on your own evaluation set — same setup, multiple runs, by subset and language, including cost and speed. An example where a higher benchmark score didn't mean better results for the real task shows sound judgement.

---

## What Is Next

Benchmarks have deeper problems too — including models that may have **seen the test questions** before. The next topic covers **limitations and contamination**.
