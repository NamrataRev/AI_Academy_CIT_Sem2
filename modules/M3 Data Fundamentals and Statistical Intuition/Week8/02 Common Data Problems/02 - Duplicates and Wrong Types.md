# Duplicates and Wrong Types

---

The principal asks for one simple number: **the average mark in Class 2A**.

The spreadsheet says **78**. The class teacher is surprised: *"That's far too high. My class averages around 70."*

The team digs in and finds two problems:

- The **top student** in the class appears **three times** — so their high mark is counted three times
- Nine students' marks were typed as text, like **"72 marks"** or **"seventy"**. The spreadsheet couldn't read them as numbers, so it **skipped them** — without any warning

Fixed, the average is **71**.

No error message appeared. The spreadsheet just quietly gave the wrong answer — and an AI using this data would do the same.

---

## Part 1 — Duplicates

A **duplicate** is the same record appearing more than once.

### Two kinds

| Kind | What it looks like | How easy to spot |
|---|---|---|
| **Exact duplicate** | Every value identical, row repeated | Easy — the rows match perfectly |
| **Near duplicate** | Same student, small differences — a spelling change, an extra space, a different email | Harder — the rows look different |

Near duplicates are more common. They happen when data is entered twice, by different people, or combined from two files.

Finding and removing duplicates is called **deduplication** (often shortened to **dedup**). Finding near duplicates by allowing small differences, like "Kendriya Vidyalaya" vs "Kendriya Vidyalya" in a school-name column, is called **fuzzy matching**.

### Why duplicates matter

- **Counts are wrong** — 1,200 rows, but only 1,164 real students
- **Averages are wrong** — a repeated student counts more than everyone else
- **AI decisions are wrong** — a student may be flagged twice, or a repeated pattern may look more common than it is

### How to find them

Use a value that should be **unique** for every person — like the **roll number**. If one roll number appears twice, it's almost certainly a duplicate.

A value like this is called a **unique identifier** (**unique ID**). In a database, the column chosen as each record's unique ID is called the **primary key**. Sometimes one column isn't enough, and two columns together make the ID. You'll see that in **Validating Cleaned Data**.

Names are **not** safe for this. Two different students can share a name. Merging them would delete a real student.

```text
Same roll number, slightly different name  → probably a duplicate
Same name, different roll numbers          → probably two students
```

### Which copy to keep?

When you find duplicates, decide which row to keep — usually the **most recent** or the **most complete**. Write down the rule you used, so the same rule is applied every time. This is your **deduplication rule**. In pandas, it becomes `drop_duplicates(subset="roll_no", keep="last")` (**Cleaning in Code**).

---

## Part 2 — Wrong Types

Every column should hold **one kind** of value. That kind is called its **data type**.

| Data type | What it holds | Example |
|---|---|---|
| **Number** | Values you can calculate with | 72 |
| **Text** | Words and labels | "Section B" |
| **Date** | A day, month and year | 4 March 2025 |
| **Yes / No** | One of two answers | Yes |

In code, these types have their own names. You'll see them in Python and pandas:

| Everyday name | Python name | pandas shows | Example |
|---|---|---|---|
| Whole number | **integer** (`int`) | `int64` | 72 |
| Decimal number | **float** | `float64` | 85.5 |
| Text | **string** (`str`) | `object` or `str`, depending on the pandas version | "Section B" |
| Date | **datetime** | `datetime64[...]` | 2025-04-03 |
| Yes / No | **boolean** (`bool`) | `bool` | `True` |

A column with a fixed set of labels, like section A, B, C or D, is called a **categorical** field.

A **wrong type** is when a value is stored as the wrong kind — so calculations or comparisons break.

**A quick check:** in pandas, `df.dtypes` shows the type of every column. If marks shows `object` or `str` instead of `int64` or `float64`, some marks are stored as text.

### Common wrong-type problems

| Problem | Sunrise College example | What goes wrong |
|---|---|---|
| Number stored as text | "72 marks", "seventy", "72 " with a space | Skipped in averages, without warning |
| Mixed formats for one thing | Attendance as "85%", "85" and "0.85" | 0.85 looks like less than 1% attendance |
| Dates written differently | "03/04/2025" | Is that 3 April or 4 March? |
| Many ways to say yes or no | "Y", "yes", "Yes", "1", "TRUE" | Counted as five different answers |

The date problem is easy to miss. To a teacher in India, 03/04 means 3 April. To many software tools, it means **4 March**. The data looks fine — but one month of records quietly moves to the wrong place.

### How to fix them

```text
1. Choose ONE standard format for each column
   Attendance → a number from 0 to 100
   Dates      → 2025-04-03 (year-month-day, impossible to misread)
   Yes / No   → "Yes" or "No" only

2. Convert every value to that format

3. List the values that could not be converted
   ("seventy", "absent") — and fix those by hand
```

Step 3 matters. Automatic conversion can turn "seventy" into a blank — creating a **missing value** you didn't have before.

### The names for these steps

| Step | Name | In pandas |
|---|---|---|
| Choosing one format for each column | **Standardisation** | — |
| Converting a value to another type | **Type conversion** (or **type casting**) | `astype()`, `pd.to_numeric()`, `pd.to_datetime()` |
| Reading text to find the value inside it, like "72 marks" → 72 | **Parsing** | `pd.to_numeric(...)` after removing extra text |
| Turning values that can't be converted into blanks, instead of stopping | **Coercion** | `errors="coerce"` |

The year-month-day date format, **2025-04-03**, is an international standard called **ISO 8601**. Use it whenever you store dates.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Duplicate** | The same record appearing more than once: exact or near |
| **Deduplication** | Finding and removing duplicates |
| **Fuzzy matching** | Finding near matches by allowing small differences |
| **Unique identifier / primary key** | A value that's different for every record; in a database, the column chosen as each record's ID |
| **Data type** | The kind of value a column holds: integer, float, string, datetime, boolean |
| **Categorical field** | A column with a fixed set of labels, like section |
| **Standardisation** | Using one agreed format for each column |
| **Type conversion (casting)** | Changing a value from one type to another |
| **Parsing** | Reading text to pull out the value inside it |
| **Coercion** | Turning values that can't be converted into blanks instead of stopping |
| **ISO 8601** | The standard date format: year-month-day, like 2025-04-03 |

---

## Quick Recap

- Duplicates make counts, averages and AI decisions wrong
- Near duplicates are more common than exact ones, and harder to spot (**fuzzy matching**)
- **Deduplicate** using a unique ID (**primary key**), like roll number — never by name alone
- Decide which copy to keep, and write down the **deduplication rule**
- Every column should hold one **data type**: integer, float, string, datetime or boolean
- Wrong types often break calculations silently — no error, just a wrong answer
- Fix types by **standardising** one format, **converting**, and checking what couldn't be converted (watch out for **coercion** creating blanks)

> **Interview tip:** If asked about common data problems, mention that they often fail silently — like marks stored as text being skipped from an average with no warning. Explain deduplicating on a unique ID or primary key rather than names, checking column types with `df.dtypes`, and standardising formats such as ISO 8601 dates before converting, then reviewing any values coercion turned into blanks.

---

## What Is Next

The last kinds of common problem are values that are **unusually large or small**, and text that shows up as **strange symbols**. The next topic covers **outliers and encoding errors**.
