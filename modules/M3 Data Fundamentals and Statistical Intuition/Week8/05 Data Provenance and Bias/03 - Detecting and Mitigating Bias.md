# Detecting and Mitigating Bias

---

The bus problem was spotted by chance — one coordinator happened to know which students travelled by bus.

The principal asks the obvious next question:

*"What other unfairness is in there that nobody has noticed yet? And how do we fix it?"*

Waiting for someone to notice by chance is not a plan. The team needs a way to **look for bias on purpose**, and a way to **reduce it** when they find it.

---

## Part 1 — Detecting Bias

### Check 1 — Break the results down by group

The single most useful check: **don't just look at the overall result. Look at it for each group.**

| Group | Share of all students | Share of the "needs support" list |
|---|---|---|
| Travel by bus | 20% | **46%** |
| Live in the hostel | 25% | 14% |
| Live nearby | 55% | 40% |

If the AI were fair, each group's share of the list would be **roughly similar** to its share of the college — unless there's a real reason. Bus students are **more than twice** as likely to be flagged. That gap needs explaining.

Do this for every group that matters: programme, section, language of teacher comments, hostel or day student, and so on.

### Check 2 — Compare mistakes by group

A difference in flag rates **might** be real — maybe one group genuinely needs more support. To find out, check whether the AI is **more often wrong** for one group.

Teachers review 100 flagged students and 100 students who weren't flagged:

| Group | Flagged, but doing fine | Not flagged, but struggling |
|---|---|---|
| Bus students | **48%** | 5% |
| Everyone else | 12% | 9% |

Almost half the flagged bus students were actually fine. That's not a real difference in need — it's a mistake that falls mostly on one group.

### Check 3 — Check who's in the data

Count each group in the data and compare with reality. Are any groups **missing or very small** — like the 40 Data Science students? Results for small groups are less reliable and need extra care.

### Check 4 — Question every signal

For each input the AI uses, ask: **"Could this be standing in for a group?"**

| Signal | Could it stand for a group? |
|---|---|
| First-period attendance | Yes — bus travellers |
| Fee instalments | Yes — family income |
| Exam marks | Less likely — but check by group anyway |

### Check 5 — Ask the people affected

The coordinator knew about the bus because she talks to the students. The people closest to the data often spot bias that numbers alone miss.

### A note on group data and privacy

To check bias, you need to know **which group** each student belongs to — like how they travel, or family income. That's sensitive data. Use it **only for bias checks**, keep it separate, and never give it to the AI as a signal. This follows the **purpose** and **only what's needed** ideas from **Data Provenance**.

---

## Part 2 — Mitigating Bias

**Mitigating** means reducing. Bias can be reduced at three points:

```text
1. THE DATA        → fix how it's collected
2. THE DECISION    → change what the AI relies on
3. THE OUTPUT      → check results before acting on them
```

### 1 — Fix the data

| Problem | Fix |
|---|---|
| Late bus marked as absent | Add a register option: **"Late — college bus"**. It no longer counts as absent. |
| Too few Data Science students | Collect another semester of data before relying on the AI for them |
| Broken Hindi comments | Re-export as UTF-8 (from **Outliers and Encoding Errors**) |

**Fixing the data at the source** is the strongest fix — it helps every future use of the data, not just this AI.

### 2 — Change the decision

| Problem | Fix |
|---|---|
| Fee instalments stand in for income | **Remove** that signal |
| Attendance alone is too powerful | Require **at least two** warning signs — for example, low marks **and** low attendance — before flagging |

One common mistake: simply deleting the "travels by bus" column and assuming the bias is gone. It isn't — first-period attendance still carries the same pattern. **Removing the group label doesn't remove the bias.** You have to fix the signals that carry it.

### 3 — Check the output

| Fix | How |
|---|---|
| **Human review** | A teacher reviews every flagged student before any action is taken |
| **Group check on every run** | Check 1 runs automatically each month; a big gap triggers a review |
| **A way to object** | Students and teachers can flag a wrong decision |

---

## The Result

The team makes the fixes and runs the checks again:

| | Before | After |
|---|---|---|
| Bus students' share of the list | 46% | 22% |
| Flagged bus students who were actually fine | 48% | 10% |
| Struggling students missed — everyone | 9% | 7% |

Bus students now appear on the list in about the same proportion as in the college — and the AI is **better for everyone**, not just for them.

---

## Bias Can Be Reduced, Not Erased

No dataset is perfectly fair. The goal is to **know** where bias might be, **reduce** it, and be **honest** about what's left.

So the team adds a short note to the provenance record:

```text
KNOWN LIMITATIONS
- Data Science programme: only one semester of data.
  AI results for these students are reviewed by hand.
- Bias checks run monthly by travel type, programme,
  section and comment language.
```

---

## Quick Recap

- Look for bias on purpose — don't wait to notice it by chance
- Break results down by group, compare mistakes by group, check who's in the data, question every signal, and ask the people affected
- Use group information only for bias checks, kept separate from the AI
- Reduce bias at three points: fix the data, change the decision, check the output
- Removing a group label doesn't remove bias — fix the signals that carry it
- Bias can be reduced, not erased — record known limitations honestly

> **Interview tip:** If asked how you'd check an AI system for bias, say you'd compare results and error rates across groups — not just overall accuracy. Then mention that simply removing a sensitive column doesn't work, because other signals can carry the same pattern, and that the strongest fixes often happen at the data source.

---

## What Is Next

This completes Week 8. You can now judge data quality, find and fix common problems, build and validate a cleaning pipeline, understand how bad data affects AI, and check data for provenance, privacy and bias.

Week 9 moves from **cleaning** data to **understanding** it — starting with **distributions**.
