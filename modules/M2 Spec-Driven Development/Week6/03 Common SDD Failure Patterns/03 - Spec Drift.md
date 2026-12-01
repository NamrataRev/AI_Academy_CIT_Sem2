# Spec Drift

---

The admissions assistant's first season is a success. Answers arrive in seconds. Repeat emails to the admissions office drop by more than half. The principal gets her monthly update, and every goal is met.

Then, eight months later, a new IT team member joins. Their first job: get the assistant ready for next season. They do the sensible thing — they read the spec.

Then they look at the live assistant. It does not match.

- The spec says scholarships are **out of scope**. But the assistant explains scholarship eligibility. Someone added an instruction mid-season, when the admissions staff asked for it.
- The spec lists five programmes. The college now has six — **B.Sc Data Science** was added in January. The assistant has a hard-coded line: *"Data Science details coming soon."* That was true in January. It is now November.
- The fee test cases still check for **₹85,000**. The fee rose to ₹92,000 in March. Those tests were "fixed" by changing the expected number — but nobody updated the spec.

Nobody did anything wrong on purpose. Each change was small and sensible at the time. But added together, the spec no longer describes the system.

This is **spec drift**.

---

## What Is Spec Drift?

**Spec drift** is the gap that slowly grows between what the spec says and what is really true.

Think of a map of your town printed five years ago. On the day it was printed, it was perfect. Since then, a new flyover was built, two roads became one-way, and a market moved. Nobody changed the printed map. If a visitor uses it today, they will get lost — and they will **trust** the map while it happens.

A drifted spec is worse than no spec at all, because people still believe it.

---

## Three Ways a Spec Drifts

### 1 — The world changes, the spec doesn't

Facts change: fees, deadlines, programmes, rules. The spec and its sources fall behind.

*Greenfield:* the new Data Science programme, and the March fee rise.

### 2 — The system changes, the spec doesn't

Someone makes a quick change directly to the system — an instruction, a setting, a test — and never records it in the spec.

*Greenfield:* scholarship answers added mid-season; "coming soon" hard-coded; test numbers changed.

### 3 — The users' needs change, the spec doesn't

The problem the spec was written for moves on.

*Greenfield:* now the most common question is **"What is the status of my application?"** — which the spec still lists as "planned for later".

```text
         SPEC (v1.2)
        ↗     ↑     ↖
   THE WORLD  THE SYSTEM  THE USERS
   (facts     (quick      (new
    change)    changes)    needs)

Each arrow pulls a little further away, every month.
```

---

## Why Drift Is Hard to Notice

Drift happens in **small, sensible steps**. Each one is too small to feel like a problem:

| Month | Change | Felt like… |
|---|---|---|
| Nov | Scholarship instruction added | Helping the admissions staff |
| Jan | "Data Science coming soon" | A sensible stopgap |
| Mar | Fee test changed to ₹92,000 | Fixing a failing test |
| Jun | Deadline instruction tweaked | A one-line fix |

None of these felt like "changing the spec". Together, they changed it completely.

Remember the **delays** from **Feedback Loops and Second-Order Effects**: the longer the gap between a cause and its effect, the bigger the problem when it is finally seen. Drift is the same. Here it was found only when someone new read the spec.

---

## What Drift Costs

**Wrong decisions by people who trust the spec**
The new team member's first instinct was to **remove** the scholarship instruction — the spec said it was out of scope, so it looked like a bug. The admissions staff, who rely on it, would have found out from angry applicants.

**Tests that no longer mean anything**
When tests are changed to pass without asking why, they stop checking the spec. They just check whatever the system currently does.

**Knowledge stuck in people's heads**
"Ask the person who built it" works — until that person leaves.

**Out-of-date answers reaching users**
"Data Science details coming soon", in November, to applicants trying to choose a programme.

---

## How to Prevent Drift

### Rule 1 — Change the spec first

Any change to what the system does — an instruction, a scope change, a new rule — goes into the spec **first**, or at the same time. Never after "when we get a moment".

```text
WRONG   Change the system → (maybe) update the spec later
RIGHT   Update the spec → change the system → update the tests
```

### Rule 2 — When a test fails, ask why before changing it

A failing test is either a **bug** (fix the system) or a **change** (update the spec, then the test). Changing the test alone hides the question. This is the same "fix the build or fix the spec" decision from the **Spec, Build, Verify, Revise** cycle.

### Rule 3 — Version the spec and keep a change log

```text
v1.0  Signed off before launch
v1.1  FR-06 hostel rules rewritten
v1.2  Over-specified rules removed
v1.3  Scholarship eligibility moved into scope (requested by
      admissions, agreed by principal)
```

Every change says **what**, **why** and **who agreed**.

### Rule 4 — Give every source an owner

The assistant is only as current as the admissions page. The head of admissions owns the page — and the "update within one working day" promise from the **Worked Example** is now written into the spec as a requirement, with her name against it.

### Rule 5 — Review on a schedule

Drift is guaranteed to build up over time. So the team sets a regular check: **before every admissions season**, compare three things side by side:

```text
THE SPEC  ↔  THE LIVE SYSTEM  ↔  THE REAL WORLD
```

Anything that does not match gets a decision: update the spec, fix the system, or both.

---

## Fixing Greenfield's Drift

The team spends one afternoon bringing everything back in line:

| Drift | Decision |
|---|---|
| Scholarship answers | Keep — add to scope as v1.3, with acceptance criteria |
| "Data Science coming soon" | Remove — add the programme to the admissions page |
| Fee tests changed by hand | Rewrite tests to check against the admissions page, not a fixed number |
| Application status is now the top question | Add to the plan for the next season |

The spec describes the system again — and the next new team member will be able to trust it.

---

## Quick Recap

- Spec drift is the gap that grows between the spec and reality
- A drifted spec is dangerous because people still trust it
- Specs drift three ways: the world changes, the system changes, or the users' needs change
- Drift builds up through small, sensible changes that nobody records
- It leads to wrong decisions, meaningless tests, knowledge stuck in people's heads and out-of-date answers
- Prevent it: change the spec first, ask why before changing a failing test, version the spec with a change log, give every source an owner, and review on a schedule

> **Interview tip:** If asked how you keep documentation accurate over time, talk about spec drift. Give an example of small, sensible changes — a quick instruction fix, a test changed to pass — that together made the spec wrong. Then describe the habits that prevent it: change the spec first, treat a failing test as a question rather than something to silence, keep a versioned change log, and review the spec against the live system on a schedule.

---

## What Is Next

Spec drift happens partly because change is constant — and most teams today work in short cycles called sprints, where change is expected every two weeks. The next section, **SDD and Agile**, shows how specs work inside sprints, starting with **specs in sprints**.
