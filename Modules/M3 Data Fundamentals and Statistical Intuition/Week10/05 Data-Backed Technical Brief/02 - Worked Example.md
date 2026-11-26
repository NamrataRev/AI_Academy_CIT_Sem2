# Worked Example

---

The team now writes the brief for the governing board, using the structure from the last topic.

Everything in it comes from work you've already seen: the data cleaned in Week 8, the evaluation and monitoring from Week 9, and the charts, story and checks from this week. Nothing new is invented — it's **assembled, selected and written for one reader**.

Read the brief first. Then look at the notes on why it works.

---

## The Brief

```text
THE COMMENT AI SAVES TEACHERS TIME, BUT NEEDS THREE
FIXES BEFORE NEXT YEAR

Prepared for: Governing Board · Sunrise College · March

SUMMARY
The report-comment AI saved teachers an estimated 1,400–1,900
hours in term 2 alone. In term 2, quality dropped because the AI misread
attendance during online classes. We recommend three fixes,
costing ₹2 lakh and two weeks of IT time, before term 1 begins.

BACKGROUND
Since July, an AI tool has drafted report-card comments, which
teachers review and edit before sending to parents. It was
introduced to reduce the time teachers spend writing comments.
This brief reviews its first year and asks for approval to
continue with fixes.

KEY FINDINGS
1. It saves teachers significant time.
   Teachers spend about 4 minutes writing a comment themselves,
   and about 1.5 minutes reviewing an AI draft. Across 40,000
   comments in term 2, that is an estimated 1,400–1,900 hours
   saved. (Based on a timing study of 30 teachers.)

2. Quality dropped in term 2 because of a data change.
   Teachers accepted 60% of comments without changes in term 2,
   down from 78% in term 1 (Chart 1). 4 in 10 edits were about
   absence. During three weeks of online classes, attendance was
   recorded in a new way that the AI read as "absent". 1,840
   records were affected.

3. The warning signs were visible early — now we watch for them.
   The problem started in week 3 but was found in week 9. A
   monitoring dashboard with alerts, added in term 2, would have
   flagged it on day 1.

EVIDENCE AND METHOD
- All 40,000 term-2 comments and teachers' accept/edit actions
- A random sample of 200 comments rated by two teachers using
  written guidelines (agreement: 90%)
- Student data cleaned and checked against the college register
  (1,158 students); personal details removed before analysis

LIMITATIONS
- Time saved is an estimate from 30 teachers; the true figure
  could be higher or lower
- "Accepted without changes" may include some comments accepted
  without careful reading; the teacher-rated sample checks this
- The AI is less tested for the new Data Science programme
  (one term of data); those comments are reviewed by hand

RECOMMENDATION
Option A — Fix and continue (recommended)
  1. Update the AI to recognise all attendance values, with an
     alert for any new one
  2. When a student's record shows a long absence or missing
     marks, the AI asks the teacher for the reason
  3. Re-test on term-2 data before term 1
  Cost: ₹2 lakh and two weeks of IT time. Keeps the time saving.

Option B — Pause until fully re-tested
  Lower risk, but teachers lose the time saving for one term.

Option C — Continue unchanged
  No cost, but the same errors could recur. Not recommended.

DECISION NEEDED
Approve Option A — ₹2 lakh and two weeks of IT time — by
15 March, so fixes are in place before term 1.

APPENDIX: Chart 1 (weekly acceptance), edit reasons, data notes,
glossary
```

---

## Why It Works

| Part | What it does well |
|---|---|
| **Title** | States the conclusion — both the benefit **and** the problem — in one line |
| **Summary** | A board member who reads nothing else knows what happened, what it costs and what's being asked |
| **Background** | Assumes no prior knowledge; three sentences |
| **Finding 1** | Starts with the **benefit** — the board needs to know why the AI is worth keeping |
| **Finding 2** | Gives the number with its comparison (78% → 60%), the cause, and the count (1,840 records) |
| **Finding 3** | Shows the problem has already been addressed — builds confidence |
| **Evidence** | Short, plain, and every number traceable to a log, sample or validation |
| **Limitations** | Honest about the time estimate, the acceptance measure and the Data Science gap |
| **Options** | Three choices, each with cost and trade-off; the recommendation is clear |
| **Decision** | One exact ask, with an amount and a deadline |

---

## What Was Left Out — and Why

Look at everything the team **didn't** include:

| Left out | Why |
|---|---|
| The cleaning steps, duplicates and encoding fixes | Important work — but the board doesn't need it to decide. It's in the data notes. |
| Precision, recall, p95 response times | Technical; translated or not needed for this decision |
| The tutoring analysis | A separate question; it would distract from this decision |
| 11 of the 12 charts | Only Chart 1 is needed; the rest are in the appendix |

**Leaving things out is a skill.** Every extra point makes the main message harder to find.

---

## Checking the Brief Before Sending

The team runs one final check:

```text
✓ Title states the conclusion
✓ Summary alone gives the answer and the ask
✓ Three findings, each with a number in context
✓ Every number traceable to its source
✓ Facts separated from interpretation
✓ Limitations stated honestly
✓ Options with costs; recommendation clear
✓ Decision needed: what, how much, by when
✓ Fits on two pages
```

Then one more test: they give it to a teacher who **hasn't worked on the project** and ask, *"What is this asking for, and why?"* She answers correctly in under a minute.

The brief is ready.

---

## Quick Recap

- A good brief assembles work you've already done — selected and written for one reader
- Lead with the conclusion; start findings with the benefit, then the problem and its cause
- Show that problems are already being addressed
- Keep evidence short, plain and traceable; state limitations honestly
- Offer options with costs, and end with one exact decision
- Leaving things out is a skill — move detail to the appendix
- Test the brief on someone who hasn't seen the project

> **Interview tip:** If asked to share an example of communicating technical results, describe a short brief: a conclusion-first title, three findings with numbers in context, honest limitations, options with costs, and one clear decision. Mention what you deliberately left out, and that you tested it on someone outside the project — that shows real communication skill.

---

## What Is Next

This completes Week 10. You can now choose and design clear charts, tell a story with data for different audiences, avoid misleading visuals, use and verify AI-assisted analysis, and write a data-backed brief that leads to a decision.

Week 11 moves to **advanced data evaluation and AI system testing** — starting with **golden datasets**.
