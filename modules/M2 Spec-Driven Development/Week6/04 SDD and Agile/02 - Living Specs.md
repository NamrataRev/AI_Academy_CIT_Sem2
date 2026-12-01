# Living Specs

---

Four sprints later, the season is going well. Applicants can check their status, see if they qualify for a scholarship and chat on WhatsApp.

Then a new developer joins to work on the WhatsApp version. Their first question:

*"Which one is the current spec?"*

Nobody can give a quick answer. There is:

- The original **spec PDF** — v1.3, from before the season started
- **User stories** for four sprints, in the team's task tool
- A **chat thread** where the principal approved scholarship checks
- A **notes document** explaining why the assistant asks for date of birth

Every piece is correct. But the spec is now spread across four places — and nobody can see the whole picture without asking around.

The team has been **updating** the spec. They have not been **keeping it in one living place**.

---

## What Is a Living Spec?

A **living spec** is a spec that is kept current all the time, in one place, so that it always describes the system as it really is — and is trusted as the **single source of truth**.

In **Spec Drift**, you met a printed town map that slowly went out of date. Now think of a maps app on your phone. When a road closes or a new flyover opens, the map updates. You trust it today because it was correct yesterday, and it keeps itself correct.

A living spec is the maps app, not the printed map.

| | Static spec | Living spec |
|---|---|---|
| **Written** | Once, before building | Continuously, as the system changes |
| **Lives in** | A file that gets emailed around | One shared place everyone links to |
| **Describes** | The plan, at one moment | The system, as it is now |
| **Changes recorded?** | Rarely | Every change — what, why, who agreed |
| **Trusted?** | Less, over time | More, over time |

---

## Five Habits of a Living Spec

### 1 — One home

The spec lives in **one** shared place. Stories, decisions and notes link to it — they do not replace it.

Greenfield moves everything into one shared document. The task tool still holds the sprint stories, but each story links to the section of the spec it changes. Chat approvals get copied into the spec's decision log.

### 2 — A structure that separates stable from changing

Some parts of the spec rarely change. Others change every sprint. Keeping them apart makes the spec easy to update without breaking it:

```text
GREENFIELD ADMISSIONS ASSISTANT — LIVING SPEC

1. CORE                       (changes rarely)
   Problem · Goals · Users · Constraints
   Rules that always apply — never promise admission,
   never store personal details

2. FEATURES                   (one section each)
   2.1 Admissions answers     Status: Live
   2.2 Hostel information     Status: Live
   2.3 Application status     Status: Live (Sprint 1–2)
   2.4 Scholarship check      Status: Live (Sprint 2)
   2.5 WhatsApp channel       Status: In progress
   2.6 Document upload help   Status: Planned

3. DECISION LOG               (why things are the way they are)

4. CHANGE LOG                 (what changed, when, who agreed)
```

A new team member can read section 1 in five minutes and understand the whole project. Then they can jump to the feature they are working on.

### 3 — A status on every feature

Every feature has one of four statuses: **Planned**, **In progress**, **Live** or **Retired**.

This answers the most common question about any spec — *"Is this actually built?"* — at a glance. It would have saved the confusion in **Spec Drift**, where scholarships were "out of scope" on paper but live in reality.

### 4 — A decision log

The change log says **what** changed. The decision log says **why**:

```text
DECISION LOG

D-04  Application status needs application number + date of
      birth.
      Why: showing one applicant's status to someone else would
      break the privacy rule. Agreed: principal, admissions head.

D-07  Scholarship eligibility moved into scope.
      Why: 2nd most-asked question; criteria are published and
      stable. The assistant explains eligibility only — it never
      says whether a scholarship will be awarded.
```

When the new developer asks *"Why does it ask for date of birth? It's annoying for applicants,"* the answer is already written down. The team doesn't have to re-argue a decision every time someone new joins.

### 5 — Linked to the tests and the system

Every requirement lists the test cases that check it. Every test links back to a requirement. When a requirement changes, its tests change with it — and the full suite runs.

And remember **Putting the Spec into Context**: the assistant's instructions are built from the spec's rules. In a living spec, that link is kept up to date too. Change a rule in the spec, and the instructions and tests change with it — in the same update.

```text
SPEC  ↔  TESTS  ↔  ASSISTANT'S INSTRUCTIONS
Change one → check and update the other two
```

---

## Retiring a Feature Properly

Next year, the college builds enough new hostels for every first-year. The lottery is no longer needed.

The tempting move is to delete the hostel lottery rule from the spec. Instead, the team **retires** it:

```text
2.2 Hostel information   Status: Live (updated)
    Lottery rule — RETIRED in v2.4
    Why: new hostels give every first-year a place (D-11)
```

Then they update the instructions and the tests in the same change.

Retiring instead of deleting keeps the history. If someone later wonders *"Didn't we use to mention a lottery?"*, the answer is there — along with why it changed.

---

## A Living Spec Is Not Constant Rewriting

"Living" does not mean the spec is rewritten all the time, or that every small idea goes into it. Most updates are small: a status change, a new decision, one requirement edited.

Two rules keep it calm:

- **Only agreed changes go in.** Ideas and discussions stay in the task tool or chat until they are agreed.
- **Every change goes through the same checks** as the first version — SMART, explain-it-back, "would it matter if different?".

---

## The New Developer, One Week Later

With the living spec in place, the new WhatsApp developer reads section 1, then section 2.5. They check the decision log when something looks strange. Their questions to the team drop from twenty a day to two.

The spec is no longer a document the team wrote once. It is the place where the system is **described, decided and remembered**.

---

## Quick Recap

- A living spec is kept current all the time, in one place, and trusted as the single source of truth
- It is like a maps app that updates itself, not a printed map
- Five habits: one home, a structure that separates stable from changing, a status on every feature, a decision log, and links to tests and the system
- The decision log records **why** — so decisions aren't re-argued every time someone new joins
- Retire features instead of deleting them, so the history is kept
- Living does not mean constant rewriting: only agreed changes go in, and each goes through the same checks

> **Interview tip:** If asked how you keep a spec useful in a fast-moving project, describe a living spec: one shared home, a stable core separated from feature sections, a status on every feature, and a decision log that records why things were decided. Mention that requirements, tests and — for AI systems — the model's instructions are linked, so a change to one triggers updates to the others. That shows you treat the spec as part of the system, not paperwork.

---

## What Is Next

The final topic steps back from Greenfield and asks a bigger question: why does writing a good spec matter for **your career**? The last topic covers **spec quality as a professional skill**.
