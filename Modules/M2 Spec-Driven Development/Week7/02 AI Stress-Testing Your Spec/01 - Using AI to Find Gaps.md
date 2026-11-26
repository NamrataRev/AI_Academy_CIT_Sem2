# Using AI to Find Gaps

---

By Day 3, your spec has a draft, acceptance criteria and a risk table. It probably looks finished.

It isn't. Every spec has gaps its writer cannot see — because the writer already knows what they **meant**. You saw this many times: the hostel rule that "everyone knew", the 30-minute boundary nobody questioned, the order number nobody imagined being mistyped.

An AI assistant can help here. Not as the **author** of your spec — as a **critic** who reads it with fresh eyes.

---

## Why Use AI as a Critic

| AI is good at | AI is bad at |
|---|---|
| Spotting vague words quickly | Knowing facts about your project that aren't in the spec |
| Imagining many kinds of user and question | Knowing which suggestions really matter to your client |
| Finding conflicts between requirements | Judging cost, effort or priority |
| Suggesting edge cases and tricks | Saying "nothing more to find" — it will always suggest something |

The last row is important. An AI will **always** give you a list. Some items will be excellent. Some will be wrong, out of scope or just noise. **Your job is to judge each one.**

---

## The Stress-Test Loop

```text
1. GIVE CONTEXT    → paste your spec, say who it is for
2. ASK ONE THING   → one focused prompt at a time
3. JUDGE EACH      → accept, reject or question every finding
4. UPDATE          → change the spec for accepted findings
5. RECORD          → log everything, including rejections
```

### Ask one thing at a time

"Find all problems with my spec" gives a long, shallow list. "Find every requirement where two readers might disagree" gives fewer, sharper findings. Use the focused prompts in **Stress-Test Prompts**.

### Judge each finding

Every finding goes into one of three groups:

| Decision | When | Canteen example |
|---|---|---|
| **Accept** | It reveals a real gap inside your scope | *"What happens if the student is allergic and the recipe changes after ordering?"* → new requirement |
| **Reject** | It's out of scope, already covered, or wrong | *"Add loyalty points to encourage repeat orders"* → out of scope |
| **Question** | Only the client can decide | *"Should students be able to pay in cash?"* → add to open questions for the canteen manager |

A good stress test has findings in **all three** groups. If you accepted everything, you probably didn't judge carefully.

---

## Rules for Using AI in This Lab

**1 — AI reviews, you write.**
Never paste AI-written text straight into your spec. Understand the gap, then write the requirement yourself.

**2 — No real personal data.**
Use the made-up names, IDs and orders from your spec. Never paste real student details or confidential documents into an AI tool.

**3 — Check its facts.**
If the AI says "most canteens allow 15-minute slots", that is not evidence. Facts about your project come from the brief and your client — not the AI.

**4 — Record everything.**
Your stress-test log is a deliverable. It shows how well you **judged** the findings, not how many you got.

---

## The Stress-Test Log

Keep this in `reviews/ai-stress-test.md`:

| # | Prompt used | Finding (short) | Decision | Reason | Spec change |
|---|---|---|---|---|---|
| 1 | Missing edge cases | Dish sells out after ordering | Accept | Real gap, happens daily | New FR-05: notify and refund |
| 2 | Missing edge cases | Loyalty points | Reject | Out of scope | — |
| 3 | Ambiguity | "Peak time" not defined in G1 | Accept | Two readers disagreed | G1: "12:30–1:00 pm" |
| 4 | Adversarial users | Paying in cash | Question | Client decision | Added Q3 |

When you finish, commit the updated spec and the log together: `v0.2 — after AI stress test`.

---

## Quick Recap

- Use AI as a critic of your spec, not its author
- AI is fast at spotting vague words, edge cases and conflicts — but doesn't know your project and always finds *something*
- Run one focused prompt at a time
- Judge every finding: accept, reject or question — and expect all three
- Write the changes yourself, use no real personal data, and check any facts with the client
- Record every finding and decision in your stress-test log
