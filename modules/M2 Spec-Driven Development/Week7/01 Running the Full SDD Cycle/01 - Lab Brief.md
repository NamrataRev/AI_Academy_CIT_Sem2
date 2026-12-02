# Lab Brief

---

This week you run the **full SDD cycle yourself** — from a vague request to a reviewed, stress-tested and version-controlled spec.

You will not learn new theory this week. Everything you need was covered in Weeks 4 to 6. This lab is where you put it together.

You do **not** need to build the AI system. The deliverable is the **spec** and everything around it: tests, risks, reviews and versions. (If you want to build a small prototype as well, you may — but it is not marked.)

---

## Your Project

You will receive this request from a client:

> *"Students keep complaining about the lunch queue at the campus canteen. Can we get an AI chatbot for ordering food?"*
> — Canteen manager

The canteen manager has shared these facts with you:

| Fact | Value |
|---|---|
| Students on campus | 2,000 |
| Lunch break | 12:30 pm – 1:15 pm (45 minutes) |
| Average time in the queue at peak | 22 minutes |
| Students who say they skip lunch at least twice a week because of the queue | 3 in 10 |
| Payment | Campus wallet (students top it up online) |
| Menu | Changes daily; 8–12 dishes; prices and allergens kept in a menu sheet by the kitchen |
| Kitchen capacity | About 60 meals every 10 minutes |

Some things are **not** in this table. Finding them is part of the lab.

### Option: your own problem

You may choose your own problem instead, with your instructor's approval. It must have:

- A real user and a problem you can describe with at least two numbers
- An AI system as one possible solution
- At least one **hard limit** — something involving money, safety or privacy that must never go wrong

The canteen pre-order assistant is used as the **reference example** in every guide this week, whichever project you choose.

---

## What You Will Submit

| # | Deliverable | Minimum |
|---|---|---|
| 1 | Problem statement | Who, what, why it matters, how you'll know — no solution in it |
| 2 | Spec | All seven sections: problem, goals, users and scope, requirements, constraints, acceptance criteria, open questions |
| 3 | Acceptance criteria | 5 scenarios in Given-When-Then; at least 2 marked critical |
| 4 | Test cases | 12, covering happy path, edge case, adversarial and boundary |
| 5 | Failure mode table | 6 failure modes scored for severity, likelihood and detectability, with RPN |
| 6 | AI stress-test log | At least 4 prompts run; every finding marked accepted, rejected or question |
| 7 | Peer review | The review you gave, the review you received, and your response to each comment |
| 8 | Git repository | At least 5 commits, one pull request, a `v1.0` tag and a `CHANGELOG.md` |
| 9 | Systems thinking worksheet | System map, one feedback loop, "and then what?" on 3 requirements |
| 10 | Presentation | 5 minutes, using the one-page structure from **Structuring the Presentation** |

---

## Suggested Timeline

| Day | Work | Commit |
|---|---|---|
| **1** | Problem statement, goals, scope, first requirements | `v0.1` — first draft |
| **2** | Acceptance criteria, test cases, failure mode table | Tests and risks added |
| **3** | AI stress test; revise the spec | `v0.2` — after stress test |
| **4** | Peer review — give one, receive one; revise | `v0.3` — after peer review |
| **5** | Systems thinking worksheet; final checks; presentation | Tag `v1.0` |

Commit **as you go** — not all at the end. Your Git history is part of the evidence of how you worked.

---

## How You Will Be Assessed

| Area | What we look for | Weight |
|---|---|---|
| **Problem and goals** | Real problem found, with numbers; measurable goals | 15% |
| **Requirements** | Testable, right level of detail, hard limits written down | 25% |
| **Acceptance criteria and tests** | Clear Given-When-Then; all four test types | 15% |
| **Risks and systems thinking** | Sensible scores; at least one non-obvious risk or loop | 15% |
| **Stress test and peer review** | Findings judged carefully, not just accepted | 10% |
| **Version control** | Clear commits, pull request, tag, useful changelog | 10% |
| **Presentation** | Bottom line first; clear to a non-technical listener | 10% |

---

## Rules

- **No real personal data.** Use made-up names, IDs and orders in examples and tests.
- **AI tools** may be used as **reviewers**, as described in **Using AI to Find Gaps** — not to write your spec for you. Every AI finding you act on must be in your stress-test log.
- **Every change has a reason.** If it is not in a commit message or the changelog, it did not happen.

---

## Where to Start

Open **Step-by-Step Walkthrough**. It takes you through the whole cycle in order, with a short example from the canteen spec at every step.
