# Limitations and Contamination

---

A few months later, the team reads about a new model that scores **over 95%** on a well-known maths benchmark. They test it on simple bank calculations — interest on a deposit, an EMI after prepayment.

It makes **basic mistakes** — the kind a model scoring 95% on maths shouldn't make.

One team member wonders aloud: *"Is it actually good at maths? Or has it just seen those benchmark questions before?"*

That question points to one of the biggest problems with benchmarks: **contamination**.

---

## Contamination

**Contamination** happens when a benchmark's test questions — or very close copies — appear in the data an AI model was **trained on**.

Most AI models learn from enormous amounts of text collected from the internet. Popular benchmarks are **published on the internet** — in papers, websites and code repositories. So the questions, and sometimes the answers, can end up in the training data.

The model may then **remember** answers rather than **work them out**. Its score goes up — but its real ability hasn't.

You've seen this idea before. In **Coverage and Balance**, it was called **data leakage**: test examples getting into the AI. Contamination is the same problem, **at internet scale** — and usually nobody did it on purpose.

Think of a student who found last year's exam paper with the answers. They might score 95% — but give them **new questions on the same topics**, and you find out what they actually know.

### A real example

In 2024, researchers wrote **1,000 new maths problems** designed to match a popular benchmark of school maths word problems (GSM8K) in style and difficulty — but which no model could have seen before. They called it **GSM1k**.

When they tested many models on both, several scored noticeably **lower on the new problems** — some by up to around **13 percentage points**. That gap suggests some models had partly learned the original benchmark, rather than the underlying skill. Other models, including several of the strongest, showed little or no drop.

**Lesson:** a high score on a famous benchmark may partly reflect **memory**, not ability. Fresh questions reveal the difference.

---

## Other Limitations of Benchmarks

### 1 — They test narrow tasks

Most benchmarks test one kind of task in one format — like multiple-choice questions. Real use is messy conversations, unclear questions and mixed languages.

### 2 — Top scores get "saturated"

When the best models all score 90% or more, the benchmark can no longer tell them apart. A 1-point difference at the top often means very little.

### 3 — Often English-heavy

Many popular benchmarks are mostly in English. A strong score says little about Hindi, Tamil or Kannada.

### 4 — They miss what matters in real use

Safety, consistency, cost, speed, following a company's policies — most benchmarks don't measure these at all.

### 5 — Scores become targets

When a benchmark becomes famous, model makers work hard to improve **that score** — sometimes in ways that don't improve real ability.

There's a well-known idea for this, often called **Goodhart's law**:

> *When a measure becomes a target, it stops being a good measure.*

You've seen it at a smaller scale: in **Choosing the Right Statistic** and **Coverage and Balance**, tuning an AI to a specific test made the score look better without making the AI better.

---

## How to Protect Yourself

| Problem | Protection |
|---|---|
| Contamination in public benchmarks | Prefer **newer** benchmarks, and results on **fresh or private** test sets |
| Memorised answers | Test with **reworded** versions of questions — if the score drops a lot, be suspicious |
| Vendor-friendly setups | Prefer **independent** evaluations run the same way for every model |
| Narrow, English-heavy tests | Test on **your own** tasks and languages |
| Scores as targets | Treat any single score with caution; look at several measures |

---

## Protect Your Own Golden Dataset Too

Contamination isn't only a problem for public benchmarks. **Your own golden dataset can become contaminated** if:

- Golden questions are pasted into public AI tools, forums or shared documents
- Golden questions are used as examples in the AI's instructions
- The team tunes the AI by looking at specific golden failures

So Kaveri Bank treats its golden dataset like an exam paper before the exam:

```text
- Stored privately, with limited access
- Never pasted into outside tools
- Never used to build or tune the assistant (use the practice set)
- Refreshed regularly with new, unseen questions
```

Your golden dataset is valuable precisely **because the AI hasn't seen it**. Keep it that way.

---

## Quick Recap

- Contamination means benchmark questions ended up in a model's training data, so it may remember rather than reason
- It's data leakage at internet scale — usually not intentional
- Fresh questions can reveal it: in the GSM1k study, some models scored up to around 13 points lower on new problems
- Benchmarks also test narrow tasks, saturate at the top, are often English-heavy, miss real-world needs, and can become targets (Goodhart's law)
- Protect yourself with newer, private and reworded tests, independent evaluations, and your own tasks
- Protect your own golden dataset from contamination too

> **Interview tip:** If asked about the limitations of AI benchmarks, mention contamination — benchmark questions leaking into training data — and describe how fresh or reworded questions can expose it. Add Goodhart's law: when a score becomes the target, it stops being a reliable measure. Ending with how you'd keep your own test set private shows you apply the lesson, not just know it.

---

## Sources

- [Zhang et al. — A Careful Examination of Large Language Model Performance on Grade School Arithmetic (2024)](https://arxiv.org/abs/2405.00332)

---

## What Is Next

You now have many ways to evaluate an AI system. The final topic brings them together into something organisations and regulators expect: **evaluation and governance**, using the NIST AI Risk Management Framework.
