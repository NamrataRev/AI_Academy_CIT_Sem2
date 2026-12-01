# Review Checklist

---

On Day 4, you swap specs with a classmate. You review theirs; they review yours.

A peer reviewer catches different things from an AI. A classmate knows the brief, can judge what matters, and will notice when something is **confusing to a real reader** — not just technically incomplete.

---

## How the Review Works

```text
1. Swap specs (share the repository link)
2. Read the whole spec once, without commenting
3. Go through the checklist below, section by section
4. Write comments, each tied to a requirement ID or section
5. Label each comment: Must fix / Should fix / Suggestion
6. Share the completed checklist and comments
```

Allow **45 minutes** for the review. Use the comment format in **Giving and Receiving Feedback**.

---

## The Checklist

Mark each row **Yes**, **Partly** or **No**, and add a short note for anything not marked Yes.

### Problem and goals

| Check | Y / P / N | Notes |
|---|---|---|
| The problem statement has no solution in it | | |
| The problem is backed by at least two numbers | | |
| Every goal has today's value and a target | | |

### Users and scope

| Check | Y / P / N | Notes |
|---|---|---|
| All user groups are named, including people affected but not using it | | |
| Out-of-scope items are listed | | |

### Requirements

| Check | Y / P / N | Notes |
|---|---|---|
| Each requirement describes one behaviour | | |
| No vague words (fast, appropriate, usually, help) without a number or example | | |
| Happy path, gap path and out-of-scope path are all covered | | |
| Non-functional requirements have numbers and a way to measure them | | |
| Facts and limits are precise; wording and method are left open | | |

### Hard limits

| Check | Y / P / N | Notes |
|---|---|---|
| Every money, safety or privacy risk has a "never" rule | | |
| Each "never" rule has a critical acceptance criterion | | |

### Acceptance criteria and tests

| Check | Y / P / N | Notes |
|---|---|---|
| Scenarios use Given-When-Then, with all needed context in GIVEN | | |
| THEN checks facts and behaviour, not exact wording | | |
| Each scenario is marked critical or standard, with a run count | | |
| Tests cover happy path, edge case, adversarial and boundary | | |

### Risks and open questions

| Check | Y / P / N | Notes |
|---|---|---|
| At least one failure mode comes from outside the AI (data, people, other systems) | | |
| Scores seem reasonable | | |
| Open questions are listed honestly | | |

### Versioning

| Check | Y / P / N | Notes |
|---|---|---|
| Commit messages explain what and why | | |
| The changelog matches the commits | | |

---

## The Three-Minute Test

Before writing detailed comments, try this: **explain the spec back to its writer in three minutes.**

What the system is for, who uses it, what it must never do, and how you'd know it worked. If you can't, or the writer says "that's not what I meant", that is your most important finding.

---

## Labelling Your Comments

| Label | Meaning | Canteen example |
|---|---|---|
| **Must fix** | A gap that could cause harm or make the spec untestable | FR-04 has no rule for a dish with an empty allergen column |
| **Should fix** | Makes the spec clearer or more complete | G1 doesn't say when "peak time" is |
| **Suggestion** | Optional improvement; the writer decides | Group the payment requirements together |

Aim for **quality over quantity**. Three must-fix comments that are right are worth more than twenty suggestions.

---

## The Review Record

Save your review in the other person's repository as `reviews/peer-review-from-[your initials].md`:

```text
Spec reviewed: Canteen pre-order assistant, v0.2
Reviewer: [initials]          Date:

Three-minute test: Passed / Problems (describe)

Summary
- Strongest part:
- Biggest risk:

Comments
1. [Must fix] FR-04 — ...
2. [Should fix] G1 — ...
3. [Suggestion] Section 4 — ...
```
