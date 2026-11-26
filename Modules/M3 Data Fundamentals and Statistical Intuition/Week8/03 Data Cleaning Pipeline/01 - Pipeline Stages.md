# Pipeline Stages

---

It took one team member a full week to clean the student spreadsheet by hand — fixing marks, re-entering attendance, removing duplicates, sorting out dates.

One month later, the college sends the **next month's spreadsheet**. It has the same kinds of problems.

But the person who cleaned it last time has moved to another project. Nobody wrote down what they did. Someone else cleans it — differently. They remove some duplicates by name instead of roll number. They fill missing attendance with the class average instead of asking teachers.

Now the AI's results for this month **can't be compared** with last month's. Nobody knows whether a change in the "needs support" list is real — or just a different way of cleaning.

Cleaning by hand, from memory, doesn't scale. The team needs a **pipeline**.

---

## What Is a Data Cleaning Pipeline?

A **data cleaning pipeline** is a fixed set of steps, always done in the same order, that turns raw data into clean data.

Think of a **recipe**. If you write down the steps — how much of each ingredient, in what order, for how long — anyone can make the same dish, every time. Without the recipe, every cook makes it a little differently.

A pipeline is a recipe for your data:

- **Same steps** every time
- **Same order** every time
- **Same result** for the same data — no matter who runs it

---

## The Five Stages

```text
1. COLLECT  →  2. INSPECT  →  3. CLEAN  →  4. VALIDATE  →  5. SAVE
   Get the       Measure        Fix the       Check it        Store clean
   raw data      the problems   problems      worked          data + notes
```

### Stage 1 — Collect

Get the raw data and **keep the original exactly as it is**. Never edit the original file — always work on a copy.

*Why:* if a cleaning step goes wrong, you can always start again.

### Stage 2 — Inspect

Measure the data before touching it — using the **scorecard** from **Measuring Data Quality**. How much is missing? How many duplicates? Any impossible values?

*Why:* you can't fix what you haven't measured, and you'll need these numbers to compare later.

### Stage 3 — Clean

Fix the problems — **in a sensible order**:

```text
a. Fix encoding          → so text can be read and compared
b. Standardise types     → numbers as numbers, one date format
c. Remove duplicates     → using roll number
d. Handle missing values → find, fill, flag or remove
e. Check outliers        → fix impossible, check unlikely, keep real
f. Remove personal details the AI doesn't need
```

### Stage 4 — Validate

Run the scorecard **again**, and compare with the targets. Did every number improve? Did anything get worse?

*Why:* cleaning can create new problems — like converting "seventy" into a blank.

### Stage 5 — Save

Save the clean data as a **new file**, plus a short **cleaning log**: what was changed, how many rows, and why.

*Why:* anyone using the data later can see exactly what was done to it.

---

## Why the Order Matters

The steps in Stage 3 are in that order for a reason. Doing them out of order gives wrong results:

| If you do this first… | …this goes wrong |
|---|---|
| Remove duplicates **before** fixing types | "72" and "72 " look different, so a duplicate isn't spotted |
| Fill missing values **before** removing duplicates | A repeated student pulls the class average up — and that wrong average is used to fill the gaps |
| Check outliers **before** fixing types | "0.85" attendance looks like a 1% outlier, but it's really 85% |

A good rule: **make the data readable and consistent first, then fix what's wrong in it.**

---

## Don't Forget Personal Data

Look at step **f** in Stage 3. The student spreadsheet contains **phone numbers, home addresses and parents' names**.

The AI only needs marks, attendance and comments to decide who needs support. It doesn't need anyone's phone number.

So the pipeline removes or hides personal details the AI doesn't need — **every time, automatically**. If it's done by hand, one tired evening is enough for it to be forgotten.

You'll learn more about this in **Data Provenance**.

---

## The Cleaning Log

Every pipeline run produces a short log:

```text
CLEANING LOG — Student data, March
Rows in: 1,200          Rows out: 1,158

- Encoding: 214 Hindi comments re-exported as UTF-8
- Types: 9 marks converted from text; 3 couldn't be
  converted ("absent") → sent to teachers to check
- Duplicates: 36 removed (same roll number, kept latest)
- Missing attendance: 90 re-entered from registers;
  6 students removed (left the college)
- Outliers: 1 impossible mark (450) fixed to 45;
  3 low attendance values kept (confirmed real)
- Personal data: phone, address, parent names removed
```

Next month, anyone can run the same steps — and compare the two logs.

---

## Quick Recap

- Cleaning by hand, from memory, gives different results each time
- A pipeline is a fixed set of steps, in a fixed order — like a recipe
- Five stages: collect, inspect, clean, validate, save
- Never edit the original data — always work on a copy
- The order of cleaning steps matters: make data readable and consistent first, then fix errors
- Remove personal details the AI doesn't need, as a fixed step
- Keep a cleaning log every time

> **Interview tip:** If asked how you clean data, describe a repeatable pipeline — collect, inspect, clean, validate, save — rather than one-off fixes. Mention keeping the raw data untouched, the order of cleaning steps, and a cleaning log, so results can be compared over time.

---

## What Is Next

A pipeline written as steps on paper is a good start. But to make it truly repeatable, the steps should run **automatically**. The next topic covers **cleaning in code**.
