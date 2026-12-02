# Cleaning in Code

---

The team has written the pipeline as steps on paper. It works — but every month, someone still has to sit and follow the steps by hand. It takes a day, and it's easy to skip a step when you're busy.

So they write the steps as **code**. Now cleaning next month's spreadsheet takes **one command and a few seconds** — and it's done exactly the same way every time.

This topic shows the same pipeline from the last topic, written in **Python** using a tool called **pandas**. You don't need to memorise the code. Focus on **what each step does** — and notice that it follows the same stages.

Cleaning, converting and reshaping data with code is often called **data wrangling** (or **data munging**). In the ETL terms from **Pipeline Stages**, most of this topic is the **T: transformation**. A file of code that runs these steps from start to finish is called a **script**.

---

## Pandas Essentials

**Pandas** is a Python library for working with tables of data. A table in pandas is called a **DataFrame** — think of it as a spreadsheet inside your code.

These are the only commands used in this topic:

| Code | What it does |
|---|---|
| `pd.read_csv("file.csv")` | Opens a CSV file as a table |
| `df["marks"]` | Picks one column |
| `df.isna().sum()` | Counts missing values in each column |
| `df.duplicated(subset="roll_no").sum()` | Counts repeated roll numbers |
| `pd.to_numeric(...)` | Turns values into numbers |
| `df.drop_duplicates(...)` | Removes repeated rows |
| `df.drop(columns=[...])` | Removes columns |
| `df.to_csv("file.csv")` | Saves the table as a CSV file |

`df` is just a short name for "the data". You'll see it in almost every pandas example.

One column taken out of a DataFrame, like `df["marks"]`, is called a **Series**. A **library** is ready-made code you can use in your own programs. Pandas is one; you install it once with `pip install pandas`.

---

## Stage 1 — Collect

```python
import pandas as pd

raw = pd.read_csv("students_raw.csv", encoding="utf-8")
df = raw.copy()
```

- Opens the file using **UTF-8**, so Hindi and Tamil comments are read correctly
- Makes a **copy** to work on — the original `raw` is never changed

---

## Stage 2 — Inspect

```python
print("Rows:", len(df))
print("Missing values:\n", df.isna().sum())
print("Duplicate roll numbers:", df.duplicated(subset="roll_no").sum())
```

This prints the first scorecard: how many rows, how much is missing in each column, and how many duplicates.

---

## Stage 3 — Clean

### a. Standardise types

```python
# Marks: turn into numbers; anything that can't be converted becomes empty
df["marks"] = pd.to_numeric(df["marks"], errors="coerce")

# List the marks that couldn't be converted, so a person can check them
failed = raw[df["marks"].isna() & raw["marks"].notna()]
print("Marks to check by hand:\n", failed[["roll_no", "marks"]])
```

`errors="coerce"` means: *if a value can't become a number, leave it empty instead of stopping.* That's why the next line lists those values — remember from **Duplicates and Wrong Types**, conversion can quietly create new missing values.

```python
# Attendance: remove "%", turn into a number
df["attendance"] = pd.to_numeric(
    df["attendance"].astype(str).str.replace("%", "").str.strip(),
    errors="coerce"
)
# Values written as 0.85 mean 85% — convert them
df.loc[df["attendance"] < 1, "attendance"] = df["attendance"] * 100
```

The last line is only safe because the team **checked first** that no real attendance is below 1%. Always check before applying a rule like this to every row.

```python
# Dates: read them as day/month/year
df["date"] = pd.to_datetime(df["date"], format="%d/%m/%Y", errors="coerce")
```

Saying `format="%d/%m/%Y"` tells pandas that 03/04 means **3 April** — not 4 March.

### b. Remove duplicates

```python
df = df.sort_values("date").drop_duplicates(subset="roll_no", keep="last")
```

Finds repeated **roll numbers** (not names), and keeps the **most recent** row for each student.

### c. Flag missing values

```python
df["attendance_missing"] = df["attendance"].isna()
print("Attendance missing:", df["attendance_missing"].sum())
```

The code does **not** fill the gaps. It marks them, so the team can find the real values — just as decided in **Missing Values**.

### d. Check outliers

```python
impossible = df[(df["marks"] < 0) | (df["marks"] > 100)]
print("Impossible marks:\n", impossible[["roll_no", "marks"]])

low_attendance = df[df["attendance"] < 20]
print("Very low attendance — check, don't delete:\n",
      low_attendance[["roll_no", "attendance"]])
```

The code **lists** outliers for a person to check. It never deletes them automatically.

Picking rows that match a condition, like `df[df["attendance"] < 20]`, is called **filtering**.

The fixed cut-off of 20% works here because the team knows the data. To use the **IQR rule** from **Outliers and Encoding Errors** instead:

```python
q1 = df["attendance"].quantile(0.25)    # lower quartile
q3 = df["attendance"].quantile(0.75)    # upper quartile
iqr = q3 - q1
flagged = df[(df["attendance"] < q1 - 1.5 * iqr) | (df["attendance"] > q3 + 1.5 * iqr)]
print("Attendance outliers (IQR rule) — check, don't delete:\n", flagged[["roll_no", "attendance"]])
```

### e. Remove personal details

```python
df = df.drop(columns=["phone", "address", "parent_name"])
```

The AI doesn't need these, so they never reach it.

---

## Stage 4 — Validate

```python
assert df["roll_no"].duplicated().sum() == 0, "Duplicates still present!"
assert df["marks"].dropna().between(0, 100).all(), "Invalid marks found!"
print("Validation passed. Rows:", len(df))
```

`assert` means: **stop with an error if this isn't true.** If a duplicate or impossible mark slips through, the pipeline stops — instead of quietly passing bad data to the AI.

For example, the 450 mark listed in step d will stop the pipeline here until it is corrected in the source data and the pipeline is run again. That is exactly what should happen.

Each `assert` line is an **assertion**: a rule the data must pass. Checks like these are often called **data tests**. They work like the test cases you wrote for specs: a clear rule, pass or fail.

---

## Stage 5 — Save

```python
df.to_csv("students_clean.csv", index=False, encoding="utf-8")
print("Saved clean data.")
```

The clean data is saved as a **new file**. The raw file is untouched.

---

## Why This Is Better Than Cleaning by Hand

| By hand | In code |
|---|---|
| A day of work each month | Seconds |
| Steps can be skipped or changed | Same steps, same order, every time |
| Hard to see what was done | The code **is** the record of what was done |
| Easy to forget personal data | Removed automatically, every run |

Save the code in Git alongside your other files — exactly as you did with specs in Week 7. If someone changes a cleaning rule, the change is recorded. Keeping a history of every change like this is called **version control**.

Because the script does the same thing every time, running it on the same raw file always gives the same clean file. That's the **reproducibility** from **Pipeline Stages**. And once it's a script, it can be **scheduled** to run automatically each month.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Data wrangling (munging)** | Cleaning, converting and reshaping data with code |
| **Script** | A file of code that runs a set of steps from start to finish |
| **Library** | Ready-made code you can use in your own programs, like pandas |
| **DataFrame** | A table of data in pandas: rows and columns |
| **Series** | One column of a DataFrame |
| **Filtering** | Picking rows that match a condition |
| **Assertion / data test** | A rule the data must pass; the pipeline stops if it fails |
| **Version control** | Keeping a recorded history of every change to code, with a tool like Git |

---

## Quick Recap

- Writing the pipeline as a **script** makes it fast and **reproducible**. This is **data wrangling**: the **transform** step of ETL
- Pandas works with tables called DataFrames — like spreadsheets in code. One column is a **Series**
- The code follows the same five stages: collect, inspect, clean, validate, save
- Convert types carefully, and list anything that couldn't be converted
- Flag missing values and **filter** out outliers to list them, using a fixed cut-off or the IQR rule — let a person decide; don't delete automatically
- Use `assert` (**data tests**) to stop the pipeline if bad data slips through
- Keep the raw data untouched and save the cleaning code in Git (**version control**)

> **Interview tip:** If asked how you'd clean a dataset in Python, walk through the stages — load a copy, inspect, standardise types, deduplicate on a unique ID, flag missing values, check outliers, drop unneeded personal data, validate with assertions, and save a new file. Mentioning that you never delete outliers automatically shows good judgement.

---

## What Is Next

The pipeline has run and saved clean data. But how sure are you that it's **really** clean? The next topic covers **validating cleaned data**.
