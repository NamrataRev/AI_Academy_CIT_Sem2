# Text Quality Metrics

---

The comment AI writes text, not categories — so precision and recall don't apply. The team needs another way to score it.

Someone suggests a quick method: ask teachers to write their own comment for 200 students, then measure **how many words the AI's comment shares** with the teacher's. More shared words = better.

They try it on one student, who had 92% attendance and improved marks:

**Teacher's comment:** *"Attendance has been excellent and marks have improved steadily this term."*

| AI comment | Shared words | Is it actually good? |
|---|---|---|
| A: *"Attendance has been poor and marks have dropped steadily this term."* | **High** — most words match | ✗ **Completely wrong** |
| B: *"A strong term — regular in class, with clear progress in exams."* | **Low** — almost no words match | ✓ **Correct and well written** |

The scoring method rewarded the **wrong** comment and punished the **right** one.

Text is harder to measure than categories, because **there are many correct ways to say the same thing** — and a small change in wording can turn a right answer into a wrong one.

---

## Why Text Is Hard to Score

With a classification, there's one right answer: *needs support* or *doing fine*.

With text, there are hundreds of right answers. *"Excellent attendance"*, *"rarely missed a class"* and *"present almost every day"* all mean the same thing. And text can be wrong in many different ways — wrong facts, wrong tone, too long, missing something important.

So no single number captures "good text". Instead, you use **several kinds of measures**, each checking something different.

---

## Four Kinds of Text Measure

### 1 — Word-overlap scores

**What they do:** compare the AI's text with a **reference** text written by a person, and count shared words and phrases. Common examples are **BLEU** and **ROUGE**.

**Good for:** tasks with a narrow range of right answers, like translation or short summaries.

**Weakness:** as the opening showed, they reward **similar wording**, not **correct meaning**. One word — *poor* instead of *excellent* — flips the meaning, but barely changes the score.

### 2 — Meaning-similarity scores

**What they do:** use an AI model to compare the **meaning** of two texts, not just the words. Comment B would score well, because "regular in class" means much the same as "excellent attendance".

**Good for:** checking whether the AI's text says roughly the same thing as a reference.

**Weakness:** texts can be similar in topic but differ in an important fact. *"Attendance has been poor"* and *"attendance has been excellent"* are both "about attendance" — and may still score as fairly similar.

### 3 — Rule-based checks

**What they do:** check specific, clear-cut things with simple rules or code.

| Check | Rule |
|---|---|
| **Length** | Under 60 words |
| **Facts match the record** | Any attendance % or mark mentioned must match the student's data |
| **Includes a next step** | Contains a suggestion for what to do next |
| **No banned phrases** | Never says "lazy", "weak student", or similar |
| **Right student** | Uses the correct name and no other student's details |

**Good for:** anything you can define precisely. They're fast, cheap and completely consistent.

**Weakness:** they can't judge tone, kindness or whether the comment really fits the student.

### 4 — Human ratings

**What they do:** people rate each comment using the **labelling guidelines** from **Labelling** — correct, appropriate, respectful, useful.

**Good for:** judging real quality, including things rules can't capture.

**Weakness:** slow and costly. You can only rate a sample — and you need good agreement between raters.

---

## The Four Measures Compared

| Measure | Checks | Speed and cost | Trust it for |
|---|---|---|---|
| Word overlap | Similar wording | Fast, cheap | Narrow tasks only |
| Meaning similarity | Similar meaning | Fast, cheap | A rough first check |
| Rule-based checks | Specific, clear-cut properties | Fast, cheap | Facts, format, safety rules |
| Human ratings | Real overall quality | Slow, costly | The final word on quality |

---

## Combine Them

No single measure is enough. The team uses a **combination** — cheap checks on everything, careful checks on a sample:

```text
COMMENT AI — QUALITY CHECKS

On every comment (automatic):
  ✓ Under 60 words .......................... 97%
  ✓ Facts match the student's record ........ 94%
  ✓ Includes a next step .................... 88%
  ✓ No banned phrases ....................... 100%

On a random sample of 200 (human, using guidelines):
  Good ........................ 78%   (± 6 points)
  Needs edit .................. 16%
  Wrong ........................ 6%
```

The automatic checks catch clear problems across **all 40,000** comments. The human ratings judge real quality on a **sample**. Together, they give a full picture.

Notice the most important automatic check: **facts match the record**. It would have caught Comment A instantly — something the word-overlap score completely missed.

---

## Quick Recap

- Text is hard to score because there are many right answers, and small wording changes can flip the meaning
- Word-overlap scores (like BLEU and ROUGE) reward similar wording, not correct meaning
- Meaning-similarity scores compare meaning, but can miss important factual differences
- Rule-based checks are fast and reliable for clear-cut properties — especially facts and safety rules
- Human ratings judge real quality, but only on a sample
- Combine them: automatic checks on everything, human ratings on a sample

> **Interview tip:** If asked how you'd measure the quality of AI-generated text, say no single metric is enough. Explain that word-overlap scores can reward a wrong answer that uses similar words, so you'd combine rule-based checks for facts and format with human ratings on a sample. Mentioning a check that verifies facts against the source data shows practical thinking.

---

## What Is Next

Human ratings are the most trustworthy — but slow. What if an **AI** could do the rating instead? The next topic covers **LLM-as-Judge** — and how to check whether you can trust it.
