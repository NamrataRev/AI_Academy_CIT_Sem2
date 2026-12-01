# Giving and Receiving Feedback

---

A review is only useful if the comments are clear enough to act on — and if the writer is willing to act on them.

Both sides take practice. In most jobs, you will review other people's work, and they will review yours, every week. This lab is a safe place to practise.

---

## Giving Feedback

### Five rules

**1 — Comment on the spec, not the person.**
"FR-03 is unclear" — not "you didn't think about this".

**2 — Point to the exact place.**
Every comment names a requirement ID or section.

**3 — Explain the impact.**
Say what could go wrong if it isn't fixed. That is what makes a comment convincing.

**4 — Suggest, don't rewrite.**
Offer a direction. The writer owns the spec.

**5 — Ask when you're unsure.**
"Does FR-03 include walk-in orders?" is often better than assuming it's wrong.

### A simple comment format

```text
[Label] ID — What you noticed.
Impact: what could go wrong.
Suggestion: one possible fix (optional).
```

### Weak and strong comments

| Weak | Strong |
|---|---|
| "The allergen part is bad." | **[Must fix] FR-04** — No rule for a dish whose allergen column is empty. **Impact:** the assistant may tell an allergic student it's safe. **Suggestion:** treat empty as "unknown — ask canteen staff". |
| "Make it faster." | **[Should fix] NFR-01** — 5 seconds is clear, but doesn't say what happens when the menu sheet is slow. **Impact:** testers will disagree on whether a slow reply is a fail. |
| "Nice spec!" | **Strongest part:** the pickup-slot limit (FR-03) is precise and easy to test. |
| "Why didn't you add loyalty points?" | — (out of scope; don't comment) |

Notice the third row. Saying **what works, and why**, is useful feedback too — it tells the writer what to keep.

---

## Receiving Feedback

### Five rules

**1 — Read everything before replying.**
First reactions are often defensive. Read it all, then come back.

**2 — Assume it's meant to help.**
Your reviewer spent 45 minutes on your work.

**3 — Ask before you argue.**
If a comment doesn't make sense, ask for an example: *"What message would break FR-03?"*

**4 — Decide on every comment.**
Accept, partly accept or decline. Never ignore one.

**5 — Decline with a reason.**
Declining is fine. Declining without explaining is not.

### The response table

Save this as `reviews/response-to-peer-review.md`:

| # | Comment | Decision | Reason | Change |
|---|---|---|---|---|
| 1 | [Must fix] FR-04 empty allergen column | Accept | Could harm a student | FR-04 updated: empty = "unknown, ask staff" |
| 2 | [Should fix] NFR-01 slow menu sheet | Partly accept | Real issue, but loading is a build detail | Added: if menu can't load in 5 s, say so and retry |
| 3 | [Suggestion] Group payment requirements | Decline | Current order follows the order steps | — |

Make the accepted changes in a **branch**, and open a **pull request** that links to this table. Ask your reviewer to look at the pull request before you merge. (See **Git Workflow for Specs**.)

---

## When You Disagree

Sometimes you and your reviewer will simply disagree. That's normal.

- If it's about **facts in the brief**, check the brief together.
- If it's a **client decision** — like whether cash is accepted — add it to your open questions.
- If it's **judgement**, the writer decides — and records the reason.

What matters is that the decision and its reason are written down.

---

## Quick Recap

- Give feedback on the spec, tied to an ID, with the impact and an optional suggestion
- Label every comment: must fix, should fix or suggestion
- Say what works, too
- When receiving feedback, read it all first, ask before arguing, and decide on every comment
- Decline with a reason; record every decision in a response table
- Make changes through a pull request your reviewer can check
