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

**Validation** means checking that cleaning did **what you intended — and nothing else**.

Cleaning fixes problems. But every fix can also cause new ones: deleting real records, creating blanks, changing values that were right. Validation is how you catch them before the AI uses the data.

Think of proofreading an essay after using spell-check. Spell-check fixes typos — but it can also "correct" a name into a different word. You still read it through.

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

### 5 — Spot-check by eye

Pick **20 random rows** and compare each one with the raw data. Did each value change in the way you expected? Did anything change that shouldn't have?

### 6 — Check the important things are still there

Make sure cleaning didn't remove what the AI most needs to find. The three students with very low attendance — are they still in the data? The comments in Hindi — are they readable now?

---

## The Fix

The team changes the duplicate rule to use **section and roll number together** — a combination that really is unique for every student. They re-run the pipeline and validate again:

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
✓ 20 random rows spot-checked — all correct
✓ Low-attendance students and Hindi comments present
Checked by: data team · Approved by: class coordinator
```

The last line matters. Someone who **knows the real students** — a teacher or coordinator — should look at the results. They spot things the data team can't.

---

## Quick Recap

- Validation checks that cleaning did what you intended — and nothing else
- Passing your own rule checks isn't enough; the rule itself can be wrong
- Explain every lost row, and compare totals with a trusted outside source
- Compare groups before and after — a big change in one group is a warning
- Spot-check random rows by eye, and make sure the important cases are still there
- Fix problems by changing the rule and re-running — not by editing the output
- Get someone who knows the real data to look at the results

> **Interview tip:** If asked how you know a cleaned dataset is correct, say that passing your own checks isn't enough — you reconcile row counts, compare against an outside source, compare groups before and after, and spot-check by eye. A short example, like a "unique ID" that wasn't unique across groups, shows real experience.

---

## What Is Next

You've seen how bad data gets cleaned. The next section, **Dirty Data and AI Outputs**, shows what happens when it **doesn't** — starting with **garbage in, garbage out**.
