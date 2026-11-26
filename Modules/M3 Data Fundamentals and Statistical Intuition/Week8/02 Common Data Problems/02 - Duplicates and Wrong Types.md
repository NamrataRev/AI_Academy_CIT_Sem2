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

### Why duplicates matter

- **Counts are wrong** — 1,200 rows, but only 1,164 real students
- **Averages are wrong** — a repeated student counts more than everyone else
- **AI decisions are wrong** — a student may be flagged twice, or a repeated pattern may look more common than it is

### How to find them

Use a value that should be **unique** for every person — like the **roll number**. If one roll number appears twice, it's almost certainly a duplicate.

Names are **not** safe for this. Two different students can share a name. Merging them would delete a real student.

```text
Same roll number, slightly different name  → probably a duplicate
Same name, different roll numbers          → probably two students
```

### Which copy to keep?

When you find duplicates, decide which row to keep — usually the **most recent** or the **most complete**. Write down the rule you used, so the same rule is applied every time.

---

## Part 2 — Wrong Types

Every column should hold **one kind** of value. That kind is called its **data type**.

| Data type | What it holds | Example |
|---|---|---|
| **Number** | Values you can calculate with | 72 |
| **Text** | Words and labels | "Section B" |
| **Date** | A day, month and year | 4 March 2025 |
| **Yes / No** | One of two answers | Yes |

A **wrong type** is when a value is stored as the wrong kind — so calculations or comparisons break.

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

---

## Quick Recap

- Duplicates make counts, averages and AI decisions wrong
- Near duplicates are more common than exact ones, and harder to spot
- Find duplicates using a unique ID, like roll number — never by name alone
- Decide which copy to keep, and write down the rule
- Every column should hold one data type: number, text, date or yes/no
- Wrong types often break calculations silently — no error, just a wrong answer
- Fix types by choosing one standard format, converting, and checking what couldn't be converted

> **Interview tip:** If asked about common data problems, mention that they often fail silently — like marks stored as text being skipped from an average with no warning. Then explain finding duplicates with a unique ID rather than names.

---

## What Is Next

The last kinds of common problem are values that are **unusually large or small**, and text that shows up as **strange symbols**. The next topic covers **outliers and encoding errors**.
