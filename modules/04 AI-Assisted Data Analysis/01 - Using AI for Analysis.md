# Using AI for Analysis

---

At the end of the year, the principal asks a question the team hasn't looked at yet: *"Which students improved most this year — and why?"*

A team member uploads the cleaned student data to the college's **approved AI tool** and types:

*"What does this data show?"*

Thirty seconds later, the AI returns ten confident findings. Some are useful. Others are not:

- *"Average marks rose by 6.2%."* — Nobody can tell how it calculated that
- *"Students in Section C performed significantly worse."* — Section C had been removed from that file by mistake; the AI didn't notice
- *"Better attendance causes higher marks."* — The data can't show that something **causes** something else

Then the team tries again, with a **specific question**, an explanation of the data, and a request to **show its working as code**. This time they get a clear analysis they can check, re-run and trust.

AI can make data analysis much faster. But how you use it decides whether you get **insight** or **confident nonsense**.

---

## What AI Is Good — and Bad — At

| AI is good at | AI is bad at |
|---|---|
| Writing analysis code (like pandas) quickly | Doing arithmetic "in its head" reliably |
| Suggesting which charts and statistics to use | Knowing what your columns really mean |
| Explaining a statistic in plain words | Noticing data quality problems unless asked |
| Summarising patterns it has calculated | Telling correlation from causation |
| Suggesting possible explanations to check | Saying "I don't know" — it usually gives an answer anyway |
| Producing a first draft of a chart or report | Knowing your organisation's context and history |

The pattern: **AI is a fast, capable assistant — not an expert who knows your data.** It needs clear instructions, context and checking.

---

## A Five-Step Workflow

### Step 1 — Prepare the data

- Use **clean** data — the output of your pipeline from Week 8
- **Remove personal details** the analysis doesn't need
- Use only **approved tools** for college data — as decided in **Data Provenance**

### Step 2 — Give context

The AI doesn't know what *"att_t2"* means, or that grades replaced marks in term 2. Tell it:

```text
CONTEXT
This file has one row per student (1,158 rows).
Columns: section, programme, term1_marks (0–100),
term2_grade (A–F, replaced marks in term 2),
attendance_t1 and attendance_t2 (% of classes attended).
"Online — present" was converted to present in cleaning.
```

### Step 3 — Ask a specific question

| Vague | Specific |
|---|---|
| "What does this data show?" | "Which programmes had the largest share of students whose grade improved between term 1 and term 2?" |
| "Analyse attendance." | "Compare term 2 grades for students with attendance below 75% and above 75%. Report the count in each group." |
| "Make a chart." | "Make a sorted bar chart of improvement rate by programme, starting at zero, with the count on each bar." |

A specific question gets a specific, checkable answer.

### Step 4 — Ask for the working, not just the answer

Ask the AI to **write the code** and run it — not to calculate in its head:

```text
Write Python (pandas) code to answer this. Show the code,
then the result. State any assumptions you made, and list
any rows you had to exclude and why.
```

This does three things:
- The numbers come from **code**, not from guessing
- You can **read** the steps and spot mistakes
- You can **re-run** it next term on new data

### Step 5 — Check, then record

Never pass an AI's analysis on without checking it — the next topic shows exactly how. And keep a short record of the prompts you used, like the cleaning log, so others can see how a finding was produced.

---

## A Good Prompt, Put Together

```text
CONTEXT: [the context block from Step 2]

QUESTION: Which programmes had the highest share of students
whose grade improved from term 1 to term 2?

To compare term 1 marks with term 2 grades, convert marks to
grades using: A ≥ 85, B 70–84, C 55–69, D 40–54, F < 40.

INSTRUCTIONS:
- Write pandas code, then show the result as a table
- Include the number of students in each programme
- List any assumptions and any rows excluded
- Don't claim causes — only describe what the data shows
```

The last line matters. It stops the AI from turning a pattern into a cause — a common and serious mistake you'll look at in **Verifying AI Analysis**.

---

## Quick Recap

- AI can speed up analysis a lot — but it's an assistant, not an expert on your data
- It's good at writing code, suggesting charts, explaining statistics and drafting; bad at mental arithmetic, knowing your context, spotting data problems and telling cause from correlation
- Prepare the data: clean, no unneeded personal details, approved tools only
- Give context, ask specific questions, and ask for code and assumptions — not just answers
- Always check the result, and keep a record of the prompts you used

> **Interview tip:** If asked how you use AI for data analysis, describe giving it context about the data, asking specific questions, and asking it to write code rather than calculate directly — so the result can be checked and re-run. Mention that you never share personal data with unapproved tools and always verify the output before using it.

---

## What Is Next

The AI has produced an analysis. Now comes the most important step: **checking whether it's right**. The next topic covers **verifying AI analysis** — including the most common trap of all, confusing correlation with causation.
