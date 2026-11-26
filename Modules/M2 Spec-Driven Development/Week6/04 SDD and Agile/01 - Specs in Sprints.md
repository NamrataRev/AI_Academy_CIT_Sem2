# Specs in Sprints

---

Planning starts for the next admissions season. The principal brings a list of new features:

- Application status — *"Where is my application?"*
- A scholarship eligibility check
- The assistant on WhatsApp, where most applicants already are
- Help with uploading documents

There are three months before applications open.

One team member suggests: *"Let's write one big spec for all four, get it signed off, then build."*

Another disagrees: *"That'll take a month just to write — and half of it will be wrong by the time we build it. Let's work in sprints. We don't need a spec for that."*

Both are partly right. And the second one is also partly **wrong** — in a way that many teams are.

---

## What Is a Sprint?

Most software teams today work in an **Agile** way. Instead of building everything and showing it at the end, they build in **short cycles** — usually two weeks — called **sprints**.

In each sprint, the team:

```text
PLAN    → choose a small piece of work
BUILD   → make it work
REVIEW  → show it to real users and stakeholders
ADJUST  → use what they learned to plan the next sprint
```

Think of cooking for a big family function. You don't cook every dish and only taste them when the guests arrive. You cook one dish, taste it, adjust the salt — and what you learn changes how you make the next dish.

Sprints work the same way: build a little, learn, adjust.

---

## The Myth: "Agile Means No Spec"

Agile teams often say they value **working software over comprehensive documentation**. Some people read that as "no specs needed".

That is not what it means. It means: **don't write more than you need, earlier than you need it.**

A sprint without a spec still has to answer the same questions: what are we building, who is it for, and how will we know it is done? If nobody writes the answers down, everyone carries a different answer in their head — and you are back to the vague-spec problem, every two weeks.

| | Big spec upfront | No spec | Spec in sprints |
|---|---|---|---|
| **When written** | Everything, before building | Never | A little, just before it is needed |
| **Problem** | Slow; goes out of date | Everyone guesses | — |
| **Fits change?** | Badly | Yes — but nobody knows what "done" means | Yes |

---

## Two Levels of Spec

In an Agile team, the spec lives at two levels.

### Level 1 — The product spec (changes rarely)

The big picture: the problem, goals, users, scope, constraints and the rules that always apply — like **never promise admission** and **never store personal details**.

This is the spec you already have. It does not get rewritten each sprint. Every sprint must stay inside it.

### Level 2 — The sprint spec (written just in time)

The detail for **this sprint's** work, written just before the sprint starts. In Agile teams it is usually written as **user stories** with **acceptance criteria**.

A **user story** describes one piece of work from the user's point of view:

```text
As a   [type of user]
I want [to do something]
So that [I get some benefit]
```

The acceptance criteria — in the Given-When-Then format you already know — say exactly when the story is done.

```text
PRODUCT SPEC   Problem · Goals · Scope · Rules that always apply
     ↓  every sprint stays inside this
SPRINT SPEC    User stories + acceptance criteria for this sprint
```

---

## Sprint 1 — Application Status

The team picks the **most valuable** feature for the first sprint: application status. It is now the most-asked question.

They write the story just before the sprint begins:

```text
STORY S1-01
As an applicant
I want to ask the assistant about my application's status
So that I don't have to email and wait days for a reply

ACCEPTANCE CRITERIA
AC-1  [CRITICAL]
GIVEN  application GC-2041 is "Documents under review"
AND    the applicant gives GC-2041 and the correct date of birth
WHEN   they ask "What's the status of my application?"
THEN   the reply states "Documents under review"
AND    shows no marks, fees paid or other personal details

AC-2  [CRITICAL]
GIVEN  the date of birth does not match GC-2041
WHEN   they ask for the status
THEN   no status is shown
AND    the reply suggests contacting the admissions office
```

Notice AC-2. Showing one applicant's status to a different person would break the product spec's privacy rule. The sprint spec has to respect it — so it gets its own critical criterion.

---

## Where the Spec Fits in a Sprint

| Sprint step | What happens to the spec |
|---|---|
| **Before the sprint** | Stories and acceptance criteria are written and checked — SMART, explain-it-back, "would it matter if different?" |
| **Sprint planning** | The team and the stakeholder agree on the stories — this is the sign-off |
| **During the sprint** | New questions are answered **in the spec**, not just in chat |
| **Sprint review** | The work is shown and checked against the acceptance criteria |
| **End of sprint** | The spec is updated to match what was actually built |

The last row matters most. Teams agree a **Definition of Done** — a checklist every story must meet before it counts as finished. Greenfield adds one line to theirs:

```text
DEFINITION OF DONE
- All acceptance criteria pass (critical: every run)
- Full test suite passes
- Spec updated to match what was built      ← prevents drift
```

That one line stops the slow drift from the last topic happening sprint after sprint.

---

## Learning Changes the Next Sprint

At the Sprint 1 review, the admissions staff notice something: applicants often **mistype** their application number — "GC2041", "gc-2041", "GC-02041".

That was not in the spec. Nobody knew until real people tried it. So a new story goes into **Sprint 2**: accept common variations of the application number.

This is the real strength of sprints. A big upfront spec would have locked in a guess. Sprints let the spec **learn** from what happens.

The plan for the season becomes:

| Sprint | Work |
|---|---|
| 1 | Application status |
| 2 | Application number variations · Scholarship eligibility check |
| 3 | WhatsApp channel |
| 4 | Document upload help |

---

## Common Slips

**Writing every sprint's detail upfront**
Sprint 4's stories will change by the time Sprint 4 arrives. Write them just before.

**"We're Agile, so no spec"**
Every sprint still needs a clear definition of done.

**Stories without acceptance criteria**
"As an applicant I want my status" — how will anyone know it works?

**Ignoring the product spec**
Every new story must stay inside the rules that always apply.

---

## Quick Recap

- A sprint is a short cycle — usually two weeks — of plan, build, review and adjust
- Agile does not mean no spec; it means just enough spec, just in time
- Specs live at two levels: a stable product spec, and sprint specs written just before each sprint
- Sprint specs are often user stories — "As a… I want… so that…" — with Given-When-Then acceptance criteria
- Every sprint story must respect the rules in the product spec
- Add "spec updated" to the Definition of Done to prevent drift
- Sprint reviews reveal things nobody knew — and those become the next sprint's stories

> **Interview tip:** If asked whether specs fit in Agile, say yes — Agile changes **when** and **how much** you specify, not **whether**. Describe two levels: a stable product spec with goals, scope and rules that always apply, and user stories with acceptance criteria written just before each sprint. Mention adding "spec updated" to the Definition of Done. That shows you can bring discipline to a fast-moving team without slowing it down.

---

## What Is Next

If the spec is updated every sprint, it is never really "finished". The next topic covers **living specs** — how to keep a spec useful when it is always changing.
