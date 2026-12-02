# Measuring Data Quality

---

After the strange results, the principal of Sunrise College asks the teachers: *"How bad is the spreadsheet, really?"*

One teacher says: *"It's mostly fine. Just a few mistakes."*

Another says: *"It's a mess. I wouldn't trust any of it."*

Both are guessing. And the principal can't make a decision from two guesses.

What she needs is **numbers**: how much is missing, how much is wrong, how much is repeated. This topic shows you how to turn "mostly fine" into something you can measure.

---

## Turn Each Dimension Into a Number

In the last topic, you met six dimensions of data quality. Each one can be measured with a simple count or percentage.

The spreadsheet has **1,200 student rows**. Here is how the team measures it:

| Dimension | How to measure it | Result |
|---|---|---|
| **Completeness** | Rows where attendance is filled ÷ all rows | 1,104 ÷ 1,200 = **92%** |
| **Validity** | Rows where marks are between 0 and 100 ÷ all rows | 1,188 ÷ 1,200 = **99%** |
| **Uniqueness** | Number of repeated students | **36** duplicates |
| **Consistency** | Rows where attendance is written as a % ÷ all filled rows | 828 ÷ 1,104 = **75%** |
| **Timeliness** | Rows with this semester's marks ÷ all rows | 1,140 ÷ 1,200 = **95%** |
| **Accuracy** | Check a sample against the original records (see below) | **94%** correct |

Now the principal has a clear picture. The data is **not** a mess — but it is **not** "mostly fine" either. Attendance has real problems, and 36 students are counted twice.

Each of these numbers is a **data quality metric**. Running counts like these across a whole dataset to see what's in it (how many rows, how much is missing, what values appear) is called **data profiling**. It's usually the first thing a data team does with any new dataset.

---

## Measuring Accuracy: Check a Sample

Most dimensions can be counted directly in the spreadsheet. **Accuracy** can't — a mark of 54 looks just as valid as 45. To know if it's correct, you have to compare it with the **original source**, like the teacher's paper mark sheet.

Checking all 1,200 rows would take days. So the team checks a **random sample**:

```text
Pick 50 rows at random
Compare each one with the original mark sheet
47 of 50 match → about 94% accurate
```

"Random" is important. If you only check the first 50 rows — or the rows that look odd — your number won't represent the whole spreadsheet.

You will learn more about how big a sample needs to be in **Sampling** (Week 9).

### Keep the checked rows: a golden dataset

The team spent time checking those 50 rows against the original mark sheets. Now they **know** the correct values for each one. Throwing that work away would be a waste.

So they save the 50 checked rows, with their confirmed correct values, as a **golden dataset**: a small set of examples whose correct answers have been carefully checked and agreed. You may also hear it called a **gold standard**, a **golden set** or a **reference dataset**.

```text
GOLDEN DATASET — 50 students, checked against original mark sheets
Roll no.   Marks (confirmed)   Attendance (confirmed)   Checked by
S-0114     45                  88%                      Maths dept
S-0237     72                  91%                      Maths dept
...
```

They reuse it again and again:

- **After every cleaning run**, compare the cleaned data with the golden dataset. If a row that should say 45 now says 54, something in the pipeline is wrong
- **To check the AI**, teachers also record whether each of the 50 students really needs support. That's the **ground truth** (from **Garbage In, Garbage Out**). Run the AI on these students and compare its answers

A golden dataset is only useful if you can trust it completely:

| Rule | Why |
|---|---|
| **Checked by people who know** | A golden set with mistakes judges everything wrongly |
| **Kept fixed** | Change it only on purpose, with a note of what and why |
| **Kept separate** | Never use it to train the AI or to write its instructions. That's **leakage** (Week 9) |

Golden datasets are used everywhere in AI. In **Week 11**, you'll build one to test a whole AI system.

---

## Set a Target for Each Column

A number on its own doesn't tell you if the data is good enough. You need a **target**, also called a **threshold**: the minimum level that counts as good enough. The target depends on what the data is used for.

Remember: quality means **fit for purpose**.

| Column | Measured | Target | Why this target | Pass? |
|---|---|---|---|---|
| Marks — validity | 99% | 100% | The AI's decision depends on marks | ✗ |
| Attendance — completeness | 92% | 98% | Missing attendance hides struggling students | ✗ |
| Duplicates | 36 | 0 | A repeated student skews the results | ✗ |
| Teacher comments — completeness | 60% | 50% | Useful, but the AI doesn't rely on them | ✓ |

Notice the last row. Only 60% of students have a comment — and that **passes**, because comments are less important for this task. The same 60% would fail if the AI depended on the comments.

---

## Build a Quality Scorecard

Put the numbers together in a simple **scorecard** — one table that shows the health of a dataset at a glance:

```text
SUNRISE COLLEGE — STUDENT DATA SCORECARD
Rows: 1,200          Checked on: start of semester

Marks valid (0–100) ............ 99%   target 100%   ✗
Attendance filled .............. 92%   target 98%    ✗
Attendance in one format ....... 75%   target 100%   ✗
This semester's data only ...... 95%   target 100%   ✗
Duplicates ..................... 36    target 0      ✗
Accuracy (sample of 50) ........ 94%   target 95%    ✗
```

The scorecard does three jobs:

- It shows **what to fix first**
- It lets you **compare before and after** cleaning
- It gives everyone the **same facts** — no more arguing over guesses

---

## Measure Again After Every Fix

Measuring once is not enough. After cleaning the data, run the same checks again:

| Check | Before | After cleaning |
|---|---|---|
| Marks valid | 99% | 100% |
| Attendance filled | 92% | 98% |
| Duplicates | 36 | 0 |

If a number didn't improve, the fix didn't work. If a number got **worse**, the fix broke something.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Data quality metric** | A number that measures one aspect of quality, like % complete |
| **Data profiling** | Running counts across a dataset to see what's in it and what's wrong |
| **Random sample** | Rows picked by chance, so they represent the whole dataset |
| **Golden dataset** | A small set of examples with carefully checked, agreed correct answers, used to check data and AI. Also called a gold standard, golden set or reference dataset |
| **Ground truth** | The confirmed correct answer for each example |
| **Threshold (target)** | The minimum level that counts as good enough |
| **Quality scorecard** | One table showing every quality metric against its target |

---

## Quick Recap

- Replace guesses like "mostly fine" with numbers: **data quality metrics**
- **Data profiling** measures each dimension as a count or a percentage
- Accuracy needs a random sample checked against the original source
- Save the checked sample as a **golden dataset**, and reuse it to check the pipeline and the AI. Keep it accurate, fixed and separate
- Set a target (**threshold**) for each column, based on how the data will be used
- Put the results in a scorecard, and measure again after every fix

> **Interview tip:** If asked how you'd check whether a dataset is usable, say you'd profile it and measure each quality dimension as a number, set thresholds based on how the data will be used, and check accuracy on a random sample against the original source. Then mention saving that checked sample as a golden dataset, so every future cleaning run and AI version can be checked against the same trusted answers.

---

## What Is Next

The scorecard shows **where** the problems are. The next section, **Common Data Problems**, looks at the most common ones in detail — starting with **missing values**.
