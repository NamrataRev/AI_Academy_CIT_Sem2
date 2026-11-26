# Choosing the Right Statistic

---

At the end of the term, the principal sends the team five questions about the report-comment AI:

1. *How long do teachers usually wait for a comment?*
2. *How bad does the waiting get?*
3. *How much will the AI cost us next term?*
4. *What's the most common problem teachers report?*
5. *Is the new version better than the old one?*

The first draft of the report answers every question with an **average** — because that's the number everyone reaches for.

Three of the five answers are misleading.

You now know many statistics: mean, median, mode, range, standard deviation and percentiles. This topic is about choosing **the right one for the question** — and avoiding a few common traps.

---

## Start With the Question, Not the Statistic

Every statistic answers a different question. So start by asking: **what exactly do I want to know?**

| The question | The right statistic | Comment AI answer |
|---|---|---|
| What's **typical**? (skewed data) | **Median** | 3 seconds |
| What's **typical**? (bell-shaped data) | **Mean** | — |
| How **bad** does it get? | **High percentile** (p95, p99) | p95 = 12 s, p99 = 40 s |
| How **predictable** is it? | **Standard deviation** or the gap between p50 and p95 | p50 = 3 s, p95 = 12 s |
| What's the **total** or **cost**? | **Mean** × count | 5 s × 40,000 comments |
| What's **most common**? (categories) | **Mode** or a count of each category | "Wrong reason for absence" |

So the principal's answers become:

```text
1. Usual wait            → median 3 seconds
2. Worst cases           → 95% within 12 s; 1 in 100 over 40 s
3. Cost                  → based on the MEAN (5 s), not the median
4. Most common problem   → mode: "wrong reason for absence"
5. Better or worse?      → see below
```

Notice question 3: using the median (3 s) would have **underestimated the cost by 40%**.

---

## Then Check the Shape

Before trusting any statistic, look at the distribution — as you learned in the last section:

```text
Bell-shaped     → mean and standard deviation work well
Skewed          → use median and percentiles
Two peaks       → split into groups first
Long tail       → report the tail separately
```

A quick test from **Mean, Median and When Each Lies**: if the mean and median are far apart, the data is skewed.

---

## Common Trap 1 — Big-Sounding Percentages

The team's draft says: ***"The new version cuts wrong comments by 50%!"***

The actual numbers:

```text
Old version:  2 wrong comments out of 1,000
New version:  1 wrong comment  out of 1,000
```

It **is** a 50% cut — from 2 to 1. But it's a change of **one comment in a thousand**.

| Type of change | What it says | Example |
|---|---|---|
| **Relative** | How big the change is compared to where you started | "50% fewer" |
| **Absolute** | The actual difference | "1 fewer per 1,000" |

Relative changes can make tiny differences sound huge. **Always report both.**

And with numbers this small, the difference may just be luck — you'll learn how to check that in **Sampling**.

---

## Common Trap 2 — Averaging Averages

The team checks how often teachers accept the AI's comment **without editing**:

| Section | Comments | Accepted | Rate |
|---|---|---|---|
| A | 10 | 9 | 90% |
| B | 100 | 50 | 50% |

The draft says: *"Average acceptance rate: 70%"* — the average of 90% and 50%.

But that treats Section A's **10** comments as equal to Section B's **100**. The real overall rate is:

```text
(9 + 50) ÷ (10 + 100) = 59 ÷ 110 ≈ 54%
```

**Rule:** when groups are different sizes, don't average their percentages. Add up the counts first.

---

## Common Trap 3 — A Single Number With No Context

A number on its own can't be judged. *"p95 = 12 seconds"* — is that good?

Give it something to compare with:

- **A target:** "Our requirement is p95 under 15 seconds ✓"
- **A previous value:** "Down from 18 seconds last term"
- **The count behind it:** "Based on 40,000 comments"

The count matters most. A result based on 40 comments is far less reliable than one based on 40,000.

---

## A Checklist Before Reporting Any Number

```text
1. What question am I answering?
2. What shape is the data?
3. Which statistic answers that question for that shape?
4. What could this number hide?  → add a second number
5. What should it be compared with?  → a target or a previous value
6. How many values is it based on?
```

---

## Quick Recap

- Start with the question: typical, worst case, predictability, total or most common
- Check the shape before choosing: bell → mean; skewed → median and percentiles; two peaks → split
- Use the mean for totals and costs — even when the median describes the typical case
- Report both relative ("50% fewer") and absolute ("1 fewer per 1,000") changes
- Don't average percentages from groups of different sizes — add up the counts
- Give every number context: a target, a previous value, and how many values it's based on

> **Interview tip:** If asked how you'd summarise an AI system's performance, say the statistic depends on the question — median for typical, high percentiles for worst case, mean for cost — and that you'd always add context such as the sample size and a comparison. Mentioning the relative-versus-absolute trap shows you won't be fooled by impressive-sounding percentages.

---

## What Is Next

So far, the data has been the college's own records. To **evaluate** an AI system, you need a different kind of data: a carefully built set of test examples. The next section, **Building Evaluation Datasets**, starts with **sampling** — how to choose those examples, and how many you need.
