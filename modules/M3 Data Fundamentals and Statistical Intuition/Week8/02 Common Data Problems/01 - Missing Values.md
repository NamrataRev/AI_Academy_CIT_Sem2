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

The fake numbers are the most dangerous. A 0 looks like real data — so nobody notices it is actually "missing". A made-up number used to mean "missing", like 999 or -1, is called a **sentinel value**.

### What missing looks like in code

Tools show "missing" in their own way. You'll see these words often:

| Where | Shown as | Example |
|---|---|---|
| Databases (SQL) | `NULL` | `WHERE attendance IS NULL` |
| Python | `None` | `attendance = None` |
| pandas | `NaN` ("not a number") | `df["attendance"].isna()` finds them |
| JSON | `null` | `"attendance": null` |

All of them mean the same thing: **no value here**. They're different from 0, and from an empty piece of text.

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

### The formal names

Data teams describe **why** data is missing with three standard terms. You'll hear them in interviews:

| Term | Means | Example |
|---|---|---|
| **MCAR**: missing completely at random | The gap has nothing to do with anything in the data | A teacher forgot, for no particular reason |
| **MAR**: missing at random | The gap is linked to **something else you can see** in the data | All the gaps are in Section B |
| **MNAR**: missing not at random | The gap is linked to **the missing value itself** | Students who rarely attend are the ones whose attendance doesn't get entered |

**MNAR is the most dangerous.** The data hides exactly the students the AI is meant to find. Filling those gaps with the class average would make struggling students look normal.

The 6 students who left are a separate case: the value isn't really missing, because there's **nothing to record**. This is sometimes called **not applicable**.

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

### Imputation

Filling a missing value with an estimate is called **imputation**. The common types:

| Type | Fills with | Use for |
|---|---|---|
| **Mean** imputation | The average | Numbers with no extreme values |
| **Median** imputation | The middle value | Numbers that may have extreme values; less affected by them |
| **Mode** imputation | The most common value | Categories, like section or gender |

Imputation is always a **guess**. It's fine for a few random gaps (MCAR). It's risky when gaps are MNAR, because the guess hides the real pattern.

Removing every row that has a missing value is called **dropping** rows. In pandas, it's `df.dropna()`, which is quick to type and easy to misuse.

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

A yes/no column like "Attendance filled?" is called a **missing-value indicator** (or **flag**).

---

## Key Terms

| Term | Meaning |
|---|---|
| **Missing value** | An empty spot where data should be |
| **NULL / None / NaN** | How databases, Python and pandas show "no value" |
| **Sentinel value** | A made-up number used to mean "missing", like 999 or -1 |
| **MCAR / MAR / MNAR** | Missing completely at random / linked to something else you can see / linked to the missing value itself |
| **Imputation** | Filling a missing value with an estimate: mean, median or mode |
| **Dropping rows** | Removing records that have missing values |
| **Missing-value indicator** | A yes/no column showing which values were filled in |

---

## Quick Recap

- Missing values can be blank, a word like "NA", or a fake number like 0 (a **sentinel value**). In code, look for **NULL**, **None** and **NaN**
- Always ask **why** it is missing before deciding what to do: **MCAR**, **MAR** or **MNAR**
- If missing values all come from one group, any fix affects that group unfairly
- Options: find the real value, remove the row (**drop**), fill with a typical value (**impute**), flag it, or ask
- Never fill with 0 unless 0 is true
- Mark any value you fill in with a **missing-value indicator**, so it can be checked later

> **Interview tip:** If asked how you handle missing data, don't jump to "fill with the average". Say you first find out why it's missing — MCAR, MAR or MNAR — and choose the fix from there: recover the real value where possible, impute with the median only for random gaps, and add a missing-value indicator for anything filled in. Mention that MNAR is the most dangerous, because imputing hides exactly the cases you care about.

---

## What Is Next

Missing values are about data that **isn't there**. The next topic covers data that is there **twice**, or in the **wrong form**: **duplicates and wrong types**.
