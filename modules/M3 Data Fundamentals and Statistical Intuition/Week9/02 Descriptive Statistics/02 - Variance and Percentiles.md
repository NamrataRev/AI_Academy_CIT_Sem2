# Variance and Percentiles

---

Two bus routes go from the city to Sunrise College. Both take **30 minutes on average**.

Over 10 days, students record the journey times:

```text
Route 1:  29, 30, 31, 30, 28, 32, 30, 29, 31, 30   minutes
Route 2:  15, 45, 20, 60, 18, 25, 40, 16, 38, 23   minutes
```

Same average. But on the morning of your final exam, which bus would you take?

Route 1 — every time. It's **predictable**. Route 2 might get you there in 15 minutes, or it might take an hour.

The average tells you the centre. It doesn't tell you how much the values **vary**. For that, you need measures of **spread**.

---

## Range: The Simplest Measure

The **range** is the largest value minus the smallest.

```text
Route 1:  32 − 28 = 4 minutes
Route 2:  60 − 15 = 45 minutes
```

Easy to understand — but it depends on just **two** values. One unusual day (a strike, a flat tyre) can change it completely.

---

## Variance and Standard Deviation

**Standard deviation** — which you met in **Normal Distribution** — measures the **typical distance of values from the average**. It uses **every** value, not just the two extremes.

Here's how it's calculated, using five students' marks:

```text
Marks:                        50   55   60   65   70
Average:                      60
1. Distance from average:    −10   −5    0   +5  +10
2. Square each distance:     100   25    0   25  100
3. Average of the squares:   250 ÷ 5 = 50       ← variance
4. Square root:              √50 ≈ 7.1          ← standard deviation
```

- **Variance** is the average of the squared distances
- **Standard deviation** is its square root — which brings it back into the **same units** as the data (marks, minutes, seconds)

Why square the distances? Because otherwise the negative and positive ones cancel out and always add to zero.

In practice, software does this for you. *(Some tools divide by one less than the count — for large datasets, the result is almost the same.)*

**What to remember:**

| | Route 1 | Route 2 |
|---|---|---|
| Average | 30 min | 30 min |
| Standard deviation | about 1 min | about 14 min |

A small standard deviation means **predictable**. A large one means **unpredictable**.

---

## Percentiles

Standard deviation works best for bell-shaped data. For skewed data — like response times — **percentiles** are usually clearer.

You've probably already met percentiles. In many entrance exams, results are given as a **percentile**:

> A **95th percentile** score means you scored **higher than 95%** of the people who took the exam.

It does **not** mean you got 95% of the marks. Percentile is about your **position** among others, not your score.

### Percentiles for any data

The same idea works for any measurement:

| Percentile | Meaning | Comment-AI response time |
|---|---|---|
| **50th** (the median) | Half the values are below this | 3 seconds |
| **90th** | 90% are below this | 8 seconds |
| **95th** | 95% are below this | 12 seconds |
| **99th** | 99% are below this | 40 seconds |

So "the 95th percentile response time is 12 seconds" means: **95 out of 100 replies arrive within 12 seconds.** That's the number from the strong report in the last topic.

Percentiles are often written as **p50, p90, p95, p99**.

### How to find a percentile

```text
1. Sort all the values from smallest to largest
2. For the 95th percentile, go 95% of the way along the list
3. The value there is the 95th percentile
```

With 2,000 response times, the 95th percentile is around the **1,900th** value in the sorted list.

---

## Why Percentiles Matter for AI

**They describe what users actually experience**
"p95 = 12 seconds" means 1 in 20 teachers waits longer than 12 seconds. That's far more useful than an average.

**They make good requirements**
Remember Week 4's FAQ assistant: *"95% of answers within 5 seconds."* That's a p95 requirement. Now you know the name for it.

**They show the tail**
The gap between p50 (3 s) and p99 (40 s) shows how long the slow tail is.

---

## Spread Matters for AI Quality Too

Spread isn't only about time. In Week 11, you'll run the same question through an AI many times. Two AIs might both be correct **80% of the time on average** — but one is steady, and the other swings between 50% and 100% depending on the day.

Like the two bus routes: **predictable is often more valuable than a good average.**

---

## Quick Recap

- The average shows the centre; spread shows how much values vary
- Range = largest minus smallest — simple, but changed by one unusual value
- Variance is the average squared distance from the mean; standard deviation is its square root, in the same units as the data
- Small standard deviation = predictable; large = unpredictable
- The Nth percentile is the value below which N% of values fall — p50 is the median
- Percentiles suit skewed data, describe what users experience, and make good requirements like "p95 under 5 seconds"

> **Interview tip:** If asked how you'd measure AI latency, say you'd report percentiles — p50 for the typical experience, and p95 or p99 for the slow tail — rather than the average, because response times are skewed. Explaining that percentile means position, not a score, shows you understand the idea, not just the term.

---

## What Is Next

You now have several ways to describe data: mean, median, mode, range, standard deviation and percentiles. The next topic brings them together: **choosing the right statistic** for the question you're asking.
