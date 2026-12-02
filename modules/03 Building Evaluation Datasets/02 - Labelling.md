# Labelling

---

The team picks a random sample of 200 comments. Now someone has to mark each one as **good** or **not good**.

To be safe, two teachers mark the **same 50 comments** separately. Then they compare.

They agree on only **34 out of 50**.

When they talk it through, the reason is clear:

- The first teacher marked a comment **good** if it was well written and polite
- The second teacher marked it **good** only if it was also **correct** — matching the student's actual marks and attendance

So a polite, well-written comment that said *"excellent attendance"* about a student with 60% attendance was **good** to one teacher and **not good** to the other.

If the two people marking the answers don't agree on what "good" means, the evaluation result means nothing. A "90% good" score could just as easily have been "70%" — depending on who did the marking.

---

## What Is a Label?

A **label** is the judgement attached to each example in an evaluation set — the "correct answer" you compare the AI against.

| Example | Label |
|---|---|
| Comment for student 1041 | Good |
| Comment for student 1042 | Wrong — says "excellent attendance", actual is 60% |
| Comment for student 1043 | Needs edit — correct, but too harsh |

Think of labels as the **answer key** for an exam. If the answer key has mistakes — or two teachers use different answer keys — the exam results can't be trusted, no matter how carefully the papers are marked.

**Labelling** is the work of creating that answer key.

---

## Write Labelling Guidelines

The fix for disagreement is a short document that tells every labeller **exactly** what each label means. These are called **labelling guidelines** — sometimes a **rubric**.

Good guidelines include four things:

### 1 — The labels, and what each one means

```text
GOOD        Correct, appropriate, respectful and useful.
            Teacher would send it with no changes.
NEEDS EDIT  Correct, but the tone, length or wording needs work.
WRONG       States something untrue about the student, or is
            inappropriate for their situation.
```

### 2 — The criteria to check

| Criterion | The question |
|---|---|
| **Correct** | Do the facts match the student's record? |
| **Appropriate** | Does it fit the student's situation — including rare ones like a long illness? |
| **Respectful** | Would the student and parents feel it's fair? |
| **Useful** | Does it suggest a next step? |

### 3 — Examples of each label

Show two or three real comments for each label. Examples teach faster than definitions.

### 4 — What to do with hard cases

```text
If unsure between two labels → choose the lower one, and add a note.
If you can't check the facts → mark "Unsure" — never guess.
```

---

## Measure How Much Labellers Agree

Guidelines only work if people actually apply them the same way. So you **measure** it.

**Agreement rate** is the simplest measure:

```text
Agreement = comments both labellers marked the same ÷ all comments
Before guidelines:  34 ÷ 50 = 68%
After guidelines:   45 ÷ 50 = 90%
```

There's one catch. Some agreement happens **by chance** — if almost every comment is "good", two people will often agree just by saying "good" every time. More advanced measures, like **Cohen's kappa**, adjust for this. You don't need to calculate them now — just know that raw agreement can look better than it really is.

**A practical target:** if labellers agree less than about **80%** of the time, fix the guidelines before labelling anything else.

---

## A Labelling Process That Works

```text
1. WRITE      Draft the guidelines
2. PILOT      Two people label the same 30–50 examples
3. COMPARE    Measure agreement; list every disagreement
4. DISCUSS    Talk through disagreements; update the guidelines
5. REPEAT     Until agreement is high enough
6. LABEL      Label the full sample
7. CHECK      Keep double-labelling about 1 in 10 examples
```

Step 4 is where the real value is. Every disagreement shows something the guidelines didn't make clear — like whether "good" includes "correct".

Step 7 catches labellers slowly drifting apart over time.

---

## Who Should Label?

| Option | Good for | Watch out for |
|---|---|---|
| **Experts** (here: teachers) | Judgements that need real knowledge | Slow and costly |
| **Trained non-experts** | Simple, clear-cut labels | May miss subtle problems |
| **AI-assisted** — an AI suggests a label, a person checks it | Speeding up large sets | People may just accept the AI's suggestion |

For the comment AI, **correctness** needs someone who can check the student's record. **Tone** can be judged by trained non-experts using the guidelines.

You'll see AI used as a labeller in more depth in **LLM-as-Judge**.

---

## Labels Can Be Biased Too

Remember **label bias** from **Sources of Bias**: some teachers wrote detailed comments, others wrote two words. Labellers can be uneven in the same way — stricter with some kinds of students or situations than others.

Two simple protections:

- **Hide information** the labeller doesn't need — like the student's name or section
- **Check agreement by group** — if labellers disagree much more on one type of student, the guidelines need work there

---

## Quick Recap

- A label is the "correct answer" for each example — the answer key for your evaluation
- If labellers don't agree on what a label means, evaluation results can't be trusted
- Labelling guidelines define each label, the criteria, examples and how to handle hard cases
- Measure agreement between labellers; below about 80%, fix the guidelines first
- Raw agreement can be inflated by chance — measures like Cohen's kappa adjust for that
- Pilot, compare, discuss, repeat — then keep double-checking a share of labels
- Hide unneeded information from labellers to reduce bias

> **Interview tip:** If asked how you'd create reliable labels for evaluating an AI, describe writing clear guidelines with examples, having two people label the same items, and measuring how often they agree before labelling at scale. Mentioning that disagreements usually reveal unclear guidelines — not careless labellers — shows practical experience.

---

## What Is Next

You can now choose examples and label them reliably. But is your evaluation set **complete**? Does it include enough of every type of case — and does it match what the AI will really face? The next topic covers **coverage and balance**.
