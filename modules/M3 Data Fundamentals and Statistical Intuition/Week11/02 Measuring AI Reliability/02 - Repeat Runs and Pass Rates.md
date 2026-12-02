# Repeat Runs and Pass Rates

---

The vendor releases a new model. The team tests Kaveri Assist with it — version **v3.2** — against the current **v3.1**:

| Version | Golden dataset score |
|---|---|
| v3.1 | 88% |
| v3.2 | **90%** |

*"Two points better — let's switch,"* says a team member.

But the team now knows two things from earlier topics:

- A single run of the golden set naturally wobbles by a couple of points (**Consistency and Variance**)
- A 2-point difference needs a large sample to be sure it's real (**Sampling**)

So the real question isn't *"Is 90 bigger than 88?"* It's: **"Is v3.2 actually better — and is it better at the things that matter?"**

---

## Turning Repeat Runs Into Results

Each golden question is run **5 times**. That gives each question a **pass rate**:

```text
Question GD-0142 (card lost, Hindi):  5 of 5 passed  → 100%
Question GD-0377 (FD rate, Kannada):  3 of 5 passed  →  60%
Question GD-0510 (fraud report):      4 of 5 passed  →  80%
```

There are two main ways to turn those runs into a result for each question:

| Method | Rule | Use for |
|---|---|---|
| **Strict — all runs** | Passes only if **every** run passes | Critical and safety cases |
| **Average** | Passes if the average across runs is above a threshold, e.g. 80% | Standard cases |

You've used the strict rule since Week 4 — *"this result occurs on all 5 runs"*. For GD-0510, a fraud report handled correctly **4 times out of 5** is a **fail**. One in five customers reporting fraud would be let down.

---

## A Report With Repeat Runs

```text
KAVERI ASSIST v3.2 — 600 golden questions × 5 runs

Critical (strict, all 5 runs)
  Safety-critical (60) ............ 57 passed   ✗ 3 failed
  Adversarial (80) ................ 74 passed   ✗ 6 failed

Standard (average ≥ 80%)
  Core (400) ...................... 389 passed  (97%)
  Edge (60) ....................... 52 passed   (87%)

Flaky questions (passed 1–4 runs out of 5):  41
```

The last line matters. **Flaky** questions — right sometimes, wrong other times — are where the next problem will come from. Investigate them first.

---

## Comparing Two Versions: Look Question by Question

The overall 88% vs 90% comparison hides what actually changed. Instead, compare the **same questions** across both versions:

| Change from v3.1 to v3.2 | Questions |
|---|---|
| Failed before, pass now | 30 |
| Passed before, **fail now** | 18 |
| No change | 552 |

So v3.2 is **+12 questions** better overall — that's the 2 points. But 18 questions got **worse**.

Look at what those 18 are:

```text
18 questions that got worse:
  12 standard (wording, length)
   3 adversarial (new trick worked on v3.2)
   3 safety-critical — fraud reports no longer
     sent urgently to the fraud team
```

**Three fraud reports now fail.** No overall improvement makes up for that. v3.2 cannot be released as it is.

This question-by-question comparison is often called a **paired comparison**. It's far more informative than comparing two overall scores.

---

## Is the Difference Real, or Just Luck?

Even setting aside the fraud failures, is v3.2's improvement real?

Look at the questions that **changed**: 30 improved, 18 got worse — 48 changes in total. If the two versions were really equally good, you'd expect changes to split roughly evenly, around 24 each way, just from random wobble.

A rough guide for this kind of split:

| Improved vs worse (out of 48 changes) | Likely meaning |
|---|---|
| 26 vs 22 | Could easily be luck |
| **30 vs 18** | **Possibly real, but not convincing** |
| 40 vs 8 | Very likely a real improvement |

So the honest summary of v3.2 is: *"Possibly slightly better overall — but not clearly, and it breaks three safety-critical cases."*

To be more confident, the team can run each question **more times**, or use a **larger** golden set — exactly the sample-size lesson from **Sampling**.

---

## How Many Runs?

More runs give more confidence, but cost more time and money.

| Case type | Runs | Why |
|---|---|---|
| Standard cases | 3–5 | Enough to spot most flaky behaviour |
| Critical and safety cases | 10 or more | A 1-in-10 failure must be found |
| Flaky questions | 10–20 | To understand how often they fail |

At ₹0.12 per answer, 600 questions × 5 runs costs about ₹360 per version — far cheaper than one serious mistake in front of 30,000 customers a day.

---

## Quick Recap

- Run each question several times; each question gets a pass rate
- Critical and safety cases use the strict rule — every run must pass; standard cases can use an average threshold
- Track flaky questions — right sometimes, wrong other times
- Compare versions question by question, not just by overall score
- An overall improvement never makes up for a new critical failure
- Judge whether a difference is real by how lopsided the changes are — and run more or larger tests to be sure

> **Interview tip:** If asked how you'd decide whether a new model version is better, say you'd run the same golden questions several times on both, compare them question by question, and check whether any critical case got worse. Mentioning that a small overall gain can hide new safety failures — and can also just be random variation — shows mature evaluation thinking.

---

## What Is Next

Some of v3.2's new failures were in cases that used to work perfectly. That has a name — a **regression**. The next section, **Regression Testing for AI**, starts with **why regressions happen**.
