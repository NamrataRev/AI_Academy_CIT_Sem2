# Missing Values

---

The scorecard shows that **96 students have no attendance** entered.

A team member suggests a quick fix: *"Just put 0 in the empty cells. Then the AI can run."*

They try it. The AI immediately adds all 96 students to the "needs support" list — because, according to the data, they never attended a single class.

The teachers check. Most of those students attended almost every day. Their attendance was simply never typed in.

So the team tries the opposite: *"Then delete those 96 rows."*

Now the AI runs smoothly — but 96 students have **disappeared** from the results. Some of them really were struggling. Nobody will ever be told.

Both "quick fixes" gave a wrong answer. Missing data needs more thought than that.

---

## What Is a Missing Value?

A **missing value** is an empty spot where data should be — a cell with nothing in it.

Missing values are not always blank. Look out for these too:

| How it appears | Example |
|---|---|
| Empty cell | ` ` |
| A placeholder word | "NA", "N/A", "none", "unknown", "-" |
| A fake number | 0, -1 or 999 typed in to fill a gap |

The fake numbers are the most dangerous. A 0 looks like real data — so nobody notices it is actually "missing".

---

## First Ask: Why Is It Missing?

Before fixing anything, find out **why** the value is missing. The reason decides the fix.

The team looks at the 96 students and finds three different reasons:

| Reason | How many | What it means |
|---|---|---|
| A teacher forgot to enter it | 60 | Random — the students attended normally |
| One whole section's attendance was never uploaded | 30 | Not random — all from Section B |
| The student left the college | 6 | The missing value is meaningful — there is nothing to record |

Notice the second row. If all the missing values come from **one group**, filling or deleting them affects that group more than anyone else. Section B would be treated unfairly — without anyone meaning to.

---

## Ways to Handle Missing Values

There is no single right answer. Here are the main options:

| Option | What it means | Good when | Risk |
|---|---|---|---|
| **Find the real value** | Get it from the original source | The source exists | Takes time — but it's the most accurate |
| **Remove the row** | Leave that record out | Very few rows are missing, for random reasons | The removed people disappear from results |
| **Fill with a typical value** | Use the average or middle value of the column | A small number missing, for random reasons | Makes everyone look "average" — hides real problems |
| **Keep it as missing, and flag it** | Leave it empty and mark it clearly | The AI or person using it can handle "unknown" | Some tools can't use empty cells |
| **Ask** | Check with the person who owns the data | The reason is unclear | Slower |

**Never fill with 0 (or any number) unless 0 is actually true.** That was the first mistake.

---

## What Sunrise College Does

| Group | Decision |
|---|---|
| 60 students — teacher forgot | **Find the real value:** teachers re-enter attendance from their registers |
| 30 students — Section B not uploaded | **Find the real value:** upload Section B's register |
| 6 students — left the college | **Remove the rows:** they are no longer students |

Attendance completeness goes from **92% to 100%** of current students — with real numbers, not guesses.

---

## If You Fill a Value, Mark It

Sometimes you can't find the real value and must fill it in. When you do, **add a note** so everyone knows which values are real and which are estimates:

| Roll no. | Attendance | Attendance filled? |
|---|---|---|
| 1041 | 88% | No |
| 1042 | 81% | **Yes — class average used** |

This matters for AI. If the AI flags a student based on an **estimated** value, a teacher should know to double-check.

---

## Quick Recap

- Missing values can be blank, a word like "NA", or a fake number like 0
- Always ask **why** it is missing before deciding what to do
- If missing values all come from one group, any fix affects that group unfairly
- Options: find the real value, remove the row, fill with a typical value, flag it, or ask
- Never fill with 0 unless 0 is true
- Mark any value you fill in, so it can be checked later

> **Interview tip:** If asked how you handle missing data, don't jump to "fill with the average". Say you first find out why it's missing — random, from one group, or meaningful — and choose the fix from there, marking any filled values.

---

## What Is Next

Missing values are about data that **isn't there**. The next topic covers data that is there **twice**, or in the **wrong form**: **duplicates and wrong types**.
