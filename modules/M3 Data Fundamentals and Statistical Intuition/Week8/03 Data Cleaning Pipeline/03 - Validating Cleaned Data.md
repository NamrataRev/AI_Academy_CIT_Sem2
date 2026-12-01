# Validating Cleaned Data

---

The pipeline runs. Every `assert` passes. No duplicates, no impossible marks. The team is ready to send the clean data to the AI.

Then a teacher glances at the numbers:

*"Why are there only 1,050 students? We have 1,158."*

The team checks. **108 students are missing** — almost all from Section C.

The cause: Section C uses roll numbers **1 to 108**. So does Section D. The pipeline removed duplicates by roll number — so it treated Section C students as copies of Section D students, and **deleted them**.

The checks all passed — because there really were **no duplicates left**. The pipeline had done its job perfectly. It had just been given the wrong rule.

Passing your own checks doesn't mean the data is right. That is why you **validate**.

---

## What Is Validation?

**Validation** (or **data validation**) means checking that cleaning did **what you intended — and nothing else**.

Cleaning fixes problems. But every fix can also cause new ones: deleting real records, creating blanks, changing values that were right. Validation is how you catch them before the AI uses the data.

Think of proofreading an essay after using spell-check. Spell-check fixes typos — but it can also "correct" a name into a different word. You still read it through.

> **Don't mix these up.** In **Garbage In, Garbage Out**, you met the **validation set**: a part of the data kept aside to adjust an AI model. **Data validation** is different: checking that a dataset is correct. Same word, two meanings. The context tells you which one is meant.

---

## Six Validation Checks

### 1 — Explain every lost row

Compare the number of rows before and after cleaning. **Every row that disappeared must have a reason.**

```text
Rows in:           1,200
Duplicates:          –36   (same student entered twice)
Left the college:     –6
Expected out:      1,158
Actual out:        1,050   ✗ 108 rows not explained
```

If the numbers don't add up, stop and find out why. This one check caught the Section C problem.

Matching the numbers before and after a step, and explaining every difference, is called **reconciliation**. Banks do the same thing every day, matching their records with the money actually in the account.

### 2 — Compare with the real world

Check totals against an outside source you trust. The college register says **1,158** current students. The clean data should say the same.

### 3 — Compare groups before and after

Look at the numbers **for each group** — each section, each class — before and after cleaning:

| Section | Students before | After | Change |
|---|---|---|---|
| A | 290 | 286 | –4 |
| B | 302 | 298 | –4 |
| **C** | **110** | **0** | **–110** ✗ |
| D | 498 | 466 | –32 |

A small change in every group is normal. A big change in **one** group is a warning sign. Remember from **Missing Values**: problems that hit one group can quietly treat that group unfairly.

### 4 — Check the rules still hold

Run the rule checks from the pipeline — values in range, no duplicates, required columns filled. These are the `assert` lines from **Cleaning in Code**. They're necessary — just not enough on their own.

Many of these rules check the data's **schema**: its expected structure, meaning which columns must exist, what type each one is, and what values are allowed:

```text
SCHEMA — Student data
roll_no      number    required
section      text      required, one of A, B, C, D
marks        number    0 to 100
attendance   number    0 to 100 (percent)
comments     text      optional
```

Checking every row against this is called **schema validation**. If next month's spreadsheet arrives with a column renamed, or marks typed as text, schema validation catches it before anything else runs.

### 5 — Spot-check by eye

Pick **20 random rows** and compare each one with the raw data. Did each value change in the way you expected? Did anything change that shouldn't have?

Then check the **golden dataset** from **Measuring Data Quality**: the 50 rows whose correct values were confirmed by hand. After cleaning, every one of them should still match.

### 6 — Check the important things are still there

Make sure cleaning didn't remove what the AI most needs to find. The three students with very low attendance — are they still in the data? The comments in Hindi — are they readable now?

### Bonus check — Compare with last month

Once the pipeline runs every month, compare this month's clean data with last month's:

| Measure | February | March |
|---|---|---|
| Average attendance | 86% | 61% ✗ |
| Average marks | 63 | 64 |

Average attendance dropping from 86% to 61% in a month is suspicious. It might be real (an exam month, an illness going around), or a problem (attendance suddenly recorded on a different scale).

When data slowly or suddenly changes from what it used to be, it's called **data drift**. Drift isn't always an error, but it always needs an explanation, because an AI built for February's data may behave badly on March's. You'll learn how to measure it in Week 9, as **distribution shift**.

---

## The Fix

The team changes the duplicate rule to use **section and roll number together** — a combination that really is unique for every student. A unique ID made from two or more columns together is called a **composite key**. They re-run the pipeline and validate again:

```text
Rows out: 1,158   ✓ matches the college register
Section C: 108    ✓
Low-attendance students still present: 3   ✓
```

Notice what fixed it: a change to the **rule**, then a full re-run. Not a manual patch to the output file.

---

## A Validation Report

Every time the pipeline runs, record a short report alongside the cleaning log:

```text
VALIDATION REPORT — Student data, March
✓ Every lost row explained (1,200 → 1,158)
✓ Matches college register (1,158)
✓ No group changed by more than 10%
✓ All rules pass (marks 0–100, no duplicates)
✓ Schema valid (all columns present, correct types)
✓ 20 random rows spot-checked — all correct
✓ Golden dataset: 50 of 50 rows still match
✓ Low-attendance students and Hindi comments present
✓ No unexplained drift from February
Checked by: data team · Approved by: class coordinator
```

The last line matters. Someone who **knows the real students** — a teacher or coordinator — should look at the results. They spot things the data team can't.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Data validation** | Checking that cleaned data is correct, and that cleaning did nothing unintended |
| **Reconciliation** | Matching counts before and after a step, and explaining every difference |
| **Schema** | The expected structure of a dataset: columns, types and allowed values |
| **Schema validation** | Checking every row against the schema |
| **Composite key** | A unique ID made from two or more columns together, like section + roll number |
| **Data drift** | Data changing over time from what it used to be. Covered in Week 9 as distribution shift |
| **Validation report** | A short record of every check run and its result, kept with the cleaning log |

---

## Quick Recap

- Validation checks that cleaning did what you intended — and nothing else. Don't confuse it with a model's **validation set**
- Passing your own rule checks isn't enough; the rule itself can be wrong
- **Reconcile** every lost row, and compare totals with a trusted outside source
- Compare groups before and after — a big change in one group is a warning
- Check the data against its **schema**
- Spot-check random rows by eye, check the **golden dataset**, and make sure the important cases are still there
- Compare with last month to catch **data drift**
- Fix problems by changing the rule and re-running — not by editing the output
- Get someone who knows the real data to look at the results

> **Interview tip:** If asked how you know a cleaned dataset is correct, say that passing your own checks isn't enough — you reconcile row counts, validate against the schema, compare against an outside source and a golden dataset, compare groups before and after, check for drift from the last run, and spot-check by eye. A short example, like a "unique ID" that wasn't unique across groups and needed a composite key, shows real experience.

---

## What Is Next

You've seen how bad data gets cleaned. The next section, **Dirty Data and AI Outputs**, shows what happens when it **doesn't** — starting with **garbage in, garbage out**.
