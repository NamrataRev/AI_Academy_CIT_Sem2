# Dimensions of Data Quality

---

**Sunrise College** wants an AI tool that answers one question for teachers: *"Which students need extra support this semester?"*

The college gives the AI a spreadsheet of student records — marks, attendance and teachers' comments. The first list the AI produces looks strange:

- A student with excellent marks is on the "needs support" list
- A student who failed two subjects is missing from it
- One student appears twice

The teachers check the spreadsheet and find the reasons:

- One student's marks were typed as **450 out of 100**
- Some students had **no attendance** entered for the whole month
- The **same student** was entered twice — once with a spelling mistake in the name
- Some marks were from **last semester**

The AI did exactly what it was told. It just worked with bad data — so it gave bad answers.

**Before you trust any AI result, you need to know if the data behind it is good.** This topic shows you how to judge that.

---

## First: What Does Data Look Like?

Data comes in two broad kinds:

| Kind | What it is | Sunrise College example |
|---|---|---|
| **Structured** | Fits neatly in rows and columns | Roll number, marks, attendance % |
| **Unstructured** | Free text, images, audio | A teacher's comment: *"Struggling after missing two weeks"* |

Most AI data has **both**. Structured data usually lives in a spreadsheet or a file like a CSV. Unstructured data is written text, photos or recordings. Quality problems can hide in either.

There's also a middle kind, **semi-structured** data: it has labels, but not fixed rows and columns. JSON, which you'll use in Week 12, is an example.

### The words for each part

A whole collection of data, like the student spreadsheet, is called a **dataset**. Inside it:

```text
                 FIELD (column)
                     ↓
        roll_no   section   marks   attendance
RECORD →  114       C         45       88%        ← one VALUE: 45
(row)     237       A         72       91%
```

| Term | Also called | Means | Example |
|---|---|---|---|
| **Record** | Row | Everything about **one** thing | One student |
| **Field** | Column, attribute | **One kind** of information, for every record | Marks |
| **Value** | Cell | **One** piece of information | 45 |

The **schema** is the plan for the dataset: which fields it has, what type each one is, and what values are allowed. You'll use a schema to check data in **Validating Cleaned Data**.

**Metadata** is **data about the data**: who collected it, when, what each column means, what units are used. For example: *"attendance: percentage of classes attended this month, entered by class teachers."* Without metadata, nobody knows whether attendance 85 means 85% or 85 days.

---

## What "Good Quality" Means

Data quality means: **is this data fit for what we want to use it for?**

The same data can be good for one job and bad for another. Sunrise College's spreadsheet was fine for printing class lists. It was poor for deciding who needs support — because that depends on the marks and attendance being right.

So always ask: **good enough for what?**

---

## The Six Dimensions

Data quality is checked along six **dimensions** — six different questions you ask about the data.

Think of checking vegetables before cooking: are they fresh, is anything missing, is anything spoiled, did you buy the same thing twice by mistake?

| Dimension | The question | Sunrise College example |
|---|---|---|
| **Accuracy** | Is it correct? | Marks typed as 45 instead of 54 |
| **Completeness** | Is anything missing? | No attendance entered for some students |
| **Consistency** | Is the same thing written the same way? | Attendance written as "85%", "85" and "0.85" |
| **Validity** | Does it follow the rules? | 450 out of 100 — impossible |
| **Timeliness** | Is it up to date? | Last semester's marks mixed in |
| **Uniqueness** | Is anything repeated? | The same student listed twice |

A dataset can pass one dimension and fail another. The spreadsheet had attendance for most students — fairly **complete** — but it was written three different ways, so it was not **consistent**.

---

## Why This Matters More for AI

When a person reads a spreadsheet, they notice that 450 out of 100 looks wrong.

An AI usually doesn't. It uses the number as it is — and moves on:

```text
Bad data → AI uses it without question → wrong answer
         → given confidently, for every student, every time
```

And the AI won't warn you. A teacher could spend weeks helping the wrong students, while a struggling student gets no help at all.

---

## A Quick Quality Check

Not every dimension matters equally. Start with the ones your AI depends on most:

```text
Sunrise College — "who needs support?"
Most important:  Accuracy and Validity of marks and attendance
                 (the AI's decision depends on them)
Important:       Uniqueness, Timeliness
Less important:  Consistency of how teachers' comments are written
```

---

## Key Terms

| Term | Meaning |
|---|---|
| **Dataset** | A collection of data, like a spreadsheet of student records |
| **Structured / unstructured / semi-structured** | Rows and columns / free text, images, audio / labelled but flexible, like JSON |
| **Record (row)** | Everything about one thing, like one student |
| **Field (column, attribute)** | One kind of information, like marks |
| **Value** | One piece of information, like 45 |
| **Schema** | The plan for a dataset: its fields, their types and allowed values |
| **Metadata** | Data about the data: who collected it, when, and what each field means |
| **Data quality** | Whether data is fit for the purpose it will be used for |
| **Data quality dimensions** | Accuracy, completeness, consistency, validity, timeliness, uniqueness |

---

## Quick Recap

- Data can be structured (rows and columns), unstructured (text, images, audio) or semi-structured (like JSON); most AI data has a mix
- A **dataset** is made of **records** (rows) and **fields** (columns). Its **schema** describes the fields; its **metadata** explains them
- Data quality means "fit for its purpose" — always ask: good enough for what?
- Six dimensions: accuracy, completeness, consistency, validity, timeliness, uniqueness
- AI uses bad data without question, and gives wrong answers confidently
- Check the dimensions that matter most for your task first

> **Interview tip:** If asked what data quality means, say "fit for its purpose" — then name a few dimensions with a simple example, like an AI flagging the wrong students because marks were entered as 450 out of 100. Mention that good metadata, such as what each field means and its units, prevents many of these problems.

---

## What Is Next

Knowing the dimensions is the start. Next, you need to **measure** them — with numbers, not guesses. The next topic covers **measuring data quality**.
