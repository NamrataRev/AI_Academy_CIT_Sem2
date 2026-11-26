# Verifying AI Analysis

---

The AI returns its analysis, with code and a confident summary:

> *"Students who attended the free after-school tutoring improved by an average of **1.2 grades** — far more than other students. **Tutoring causes improvement.** Recommendation: make tutoring compulsory for all students."*

It's exactly the kind of clear finding a principal likes. Making tutoring compulsory would mean hiring six more tutors.

Before passing it on, the team checks it. They find three problems:

1. **The data:** the analysis used **1,050 students**, not 1,158. The AI had loaded an old file — the one with Section C missing, from **Validating Cleaned Data**.
2. **A number:** re-calculated in a spreadsheet, the improvement is **0.7 grades**, not 1.2. The AI's code had counted some students twice when combining two tables.
3. **The claim:** tutoring was **optional**. The students who chose to go were often the most motivated ones — who might have improved anyway. The data shows tutoring and improvement **go together**. It doesn't show that tutoring **caused** it.

The finding wasn't false. But it was **less certain, smaller and different** from how the AI described it. Without checking, the college might have spent a year's budget on the wrong conclusion.

---

## Six Checks for Any AI Analysis

### Check 1 — The data it used

- How many rows? Does it match what you expect?
- Which file, which columns, which filters?
- Were any rows excluded — and why?

**This check alone caught problem 1.** Always compare the row count with a number you trust.

### Check 2 — The method

Read the code — or ask the AI to explain each step in plain words. Look for:

- Tables combined in a way that duplicates rows
- Assumptions that don't match reality — like treating grades A–F as numbers without saying how
- Missing values silently dropped

### Check 3 — The key numbers

Re-calculate the **one or two numbers that matter most**, another way — in a spreadsheet, by hand on a small sample, or with a simple count.

Then do a **sense check**: *does this number make sense?* An average improvement of more than one full grade, across hundreds of students, in one term, would be remarkable. Remarkable results deserve extra checking.

**This caught problem 2.**

### Check 4 — The claims

Look at the **words** around the numbers:

| Watch for | Ask |
|---|---|
| **"Causes", "leads to", "because of"** | Does the data really show cause — or only that two things go together? |
| **"Significantly", "far more"** | How big is the difference? How many students? Could it be luck? |
| **Recommendations** | Does the evidence actually support this action? |

**This caught problem 3** — explained below.

### Check 5 — Invented facts

AI tools sometimes state numbers, names or sources that **don't appear anywhere** in the calculation. Every number in the summary should be traceable to the code's output. If it isn't, remove it.

### Check 6 — Someone who knows the real situation

Show the finding to someone who knows the students. A teacher immediately said: *"The tutoring group is mostly students who were already trying hard."* That one sentence was worth more than any statistic.

---

## Correlation Is Not Causation

This is the most common — and most important — trap in data analysis.

- **Correlation** means two things tend to **go together**: when one is higher, the other tends to be higher (or lower).
- **Causation** means one thing actually **makes** the other happen.

A classic example: **ice cream sales and drowning** both go up at the same time each year. Does ice cream cause drowning? No. Both are caused by a third thing — **hot weather**, when more people buy ice cream **and** more people go swimming.

When two things go together, there are four possible explanations:

| Explanation | What it means | Tutoring example |
|---|---|---|
| **A causes B** | The obvious story | Tutoring causes improvement |
| **A third factor causes both** | A hidden cause behind both | **Motivation** leads students to attend tutoring **and** to improve |
| **B causes A** | The direction is reversed | Students who start improving get keen and join tutoring |
| **Chance** | Coincidence, especially in small groups | A small tutoring group happened to do well this term |

The data alone usually **can't tell these apart**. So an honest report says what the data **shows**, not what it **proves**.

### How to actually test a cause

The strongest way is an **experiment**: offer tutoring to a **randomly chosen** half of the students who want it, and compare them with the other half. Because the groups are chosen randomly, motivation is roughly equal in both. If the tutored group improves more, tutoring is the likely cause.

---

## The Finding, Rewritten

```text
AI's version
"Tutoring causes improvement of 1.2 grades. Make it compulsory."

Verified version
"Students who chose to attend tutoring improved by about
0.7 grades more than others (1,158 students; 210 attended).
Because tutoring was optional, this may partly reflect which
students chose to attend. We recommend a one-term trial:
offer extra tutoring places by random selection and compare
results, before deciding whether to expand it."
```

The verified version is less exciting. It's also **correct** — and it leads to a better decision: a cheap trial instead of a costly guess.

---

## Quick Recap

- AI analysis can be wrong in its data, its method, its numbers and its claims — often while sounding confident
- Check the data used, the method, the key numbers, the claims, any invented facts — and ask someone who knows the situation
- Re-calculate the most important numbers another way, and sense-check them
- Correlation means two things go together; causation means one makes the other happen
- A pattern can come from a hidden third factor, reversed direction or chance
- The best test of a cause is an experiment with random groups
- Report what the data shows — not more

> **Interview tip:** If asked how you'd verify an AI-generated analysis, describe checking the data it used (starting with the row count), reading the method, re-calculating the key numbers another way, and challenging any claim of cause. A clear correlation-versus-causation example — like optional tutoring attracting already-motivated students — shows strong analytical judgement.

---

## What Is Next

You can now produce data, chart it clearly, tell its story and check AI-generated analysis. The final section of this week brings it all together into one document: the **data-backed technical brief** — starting with its **structure**.
