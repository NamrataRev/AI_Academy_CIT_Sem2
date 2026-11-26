# Building a Regression Suite

---

After the fraud-reply regression, the team makes a rule: **no change to Kaveri Assist goes live without passing a regression suite.**

The first attempt is simple: run the full golden dataset — 600 questions, 5 runs each — on every change.

Within a week, the problems show:

- The full run takes **3 hours**. Team members making small instruction changes stop waiting for it.
- When it finishes, it shows **one overall score**. Nobody can see **which** questions changed.
- A test for the stolen-card regression still doesn't exist — so the same mistake could happen again.

A regression suite isn't just "run all the tests". It needs to be **fast where it can be, thorough where it must be, and clear about what changed**.

---

## What Is a Regression Suite?

A **regression suite** is a set of tests run on **every change** to confirm that **nothing that used to work has broken**.

Think of a pilot's pre-flight checklist. The plane flew fine yesterday — but before every flight, the same essential checks are run, in the same order, every time. Nobody skips them because "nothing changed".

---

## What Goes Into It

| Part | What it contains | Kaveri Bank |
|---|---|---|
| **Golden dataset** | The core of every evaluation | 600 questions |
| **Critical subsets** | Safety-critical and adversarial cases | 140 cases, strict rule |
| **Bug tests** | Every past failure, turned into a permanent test | The stolen-card regression, the old FD rate, and more |
| **Key flows** | Multi-step conversations that must work end to end | Report fraud → block card → confirm → offer replacement |

**Bug tests** are the most valuable part over time. Every regression you fix becomes a test, so **the same mistake can never come back unnoticed**.

```text
BUG TEST RG-112 — Stolen card must be blocked and escalated
Created after:  v3.3 regression
Cases:          12 phrasings × 4 languages = 48
Rule:           CRITICAL — every case passes on all 5 runs
```

---

## Three Levels: Fast, Full, Extended

Running everything on every tiny change is too slow. So the suite has **levels**:

| Level | What runs | Time | When |
|---|---|---|---|
| **Smoke test** | 60 safety-critical cases + key flows, 3 runs each | ~10 minutes | **Every** change, before anything else |
| **Full suite** | All 600 golden cases + bug tests, 5 runs each | ~3 hours | Before **every release** |
| **Extended** | Full suite + 10 runs on critical cases + all languages + cost and speed checks | Overnight | **Weekly**, and before major changes like a new model |

The name **smoke test** comes from electronics: switch it on and check that nothing starts smoking. If the smoke test fails, there's no point running the rest.

---

## Compare Against a Baseline

A regression suite needs something to compare with. The **baseline** is the stored result of the **current live version**, question by question.

Each new version is compared with the baseline — the **paired comparison** from **Repeat Runs and Pass Rates**. The output is a **diff report** showing exactly what changed:

```text
REGRESSION REPORT — v3.4 vs baseline v3.3

Smoke test ............................ ✓ passed (60/60)

Changes vs baseline:
  Newly passing .......................  19
  Newly failing .......................   7
    Critical newly failing ............   0   ✓
    Standard newly failing ............   7   (listed below)

Subsets:     Core 98% (=)  Edge 88% (+2)  Adversarial 94% (+1)
Speed:       p95 7.4 s (was 7.8 s)  ✓
Cost:        p95 ₹0.39 (was ₹0.41)  ✓

Newly failing (standard):
  GD-0218  Loan prepayment charges, Tamil — missing one condition
  GD-0331  Cheque book request — reply over length limit
  ...
```

Anyone reading it can see **what got better, what got worse, and whether anything critical broke** — in under a minute.

---

## Release Gates

A **release gate** is a rule that must be met before a version goes live. Kaveri Bank's gates:

```text
RELEASE GATES
1. Smoke test passes — every case, every run
2. No critical case newly failing vs baseline
3. No subset more than 3 points below baseline
4. Overall score not lower than baseline
5. p95 response time ≤ 10 s; p95 cost ≤ ₹0.50
6. Every newly failing standard case reviewed and accepted
   by a named person
```

Gate 6 matters. Some standard failures may be acceptable — but someone must **look at each one and decide**, not just accept a number.

These are the **acceptance criteria** from Week 4 — now applied to every change, automatically.

---

## Run It Automatically

The suite only protects you if it **always** runs. So Kaveri Bank sets it to start automatically whenever anything changes:

```text
Change to instructions, model version, documents,
tools or settings
      ↓
Smoke test runs automatically  →  fail? stop here
      ↓
Full suite runs before release
      ↓
Diff report + release gates
      ↓
Approved by a named person  →  live
```

Software teams call this **continuous integration (CI)** — tests run automatically on every change. The same idea works for AI.

---

## Keep the Suite Healthy

| Task | How often |
|---|---|
| Add a bug test for every regression found | Every time |
| Update expected answers when policy changes — with approval and a new version | As needed |
| Retire tests for products that no longer exist | Quarterly |
| Check the smoke test still runs in about 10 minutes | Monthly |
| Investigate flaky tests — don't just ignore them | Weekly |

A suite that's slow, flaky or out of date gets ignored. A healthy suite gets trusted.

---

## Quick Recap

- A regression suite is run on every change to confirm nothing that worked has broken
- It contains the golden dataset, critical subsets, bug tests and key multi-step flows
- Every regression becomes a permanent bug test, so it can't return unnoticed
- Use levels: a fast smoke test on every change, the full suite before release, an extended run weekly
- Compare each version with a stored baseline, question by question, in a clear diff report
- Use release gates — and have a named person review every new failure
- Run it automatically on every change, and keep it fast, current and trusted

> **Interview tip:** If asked how you'd prevent regressions in an AI product, describe a regression suite with levels — a fast smoke test on every change and a full suite before release — compared against a baseline question by question, with release gates. Mentioning that every past bug becomes a permanent test shows you've thought about it long-term.

---

## What Is Next

So far, evaluation has been used to **check** changes. The next section, **Evaluation-Driven Development**, shows how evaluation can **drive** how you build an AI system in the first place — starting with **the EDD loop**.
