# Feedback Loops and Second-Order Effects

---

The 7 am queue is fixed — callbacks are now spread across the morning, and customers can pick a time. For six weeks, everything looks steady.

Then the head of operations notices a number creeping up: **missing-item refunds**.

| Week | Missing-item refunds |
|---|---|
| 1 | 400 |
| 2 | 430 |
| 3 | 510 |
| 4 | 650 |
| 5 | 900 |
| 6 | 1,300 |

Orders have not grown. Restaurants have not got worse at packing food. So what changed?

The team searches online and finds the answer. A post on a popular forum says: *"QuickBite's new chatbot refunds any missing item, no questions asked. Just say your drink was missing."* The post has been shared hundreds of times. Every week, more people try it — and when it works, some of them post about it too.

Nothing in the chatbot changed. The policy (RP-2) was followed perfectly. The problem grew by itself — because it was **feeding itself**.

This is a **feedback loop**.

---

## What Is a Feedback Loop?

A **feedback loop** happens when the result of something comes back and affects the thing that caused it.

```text
Something happens → it causes a result → the result affects
the first thing → which causes more of the result → …
```

There are two kinds, and they behave very differently.

---

## Reinforcing Loops — The Snowball

A **reinforcing loop** makes something grow faster and faster — like a snowball rolling down a hill, picking up more snow the bigger it gets.

Here is QuickBite's missing-item loop:

```text
   More easy refunds
          ↓
   More people post about it online
          ↓
   More people try fake claims
          ↓
   More easy refunds  ← back to the start, but bigger
```

That is why the numbers in the table did not rise steadily. They rose **faster each week**: +30, +80, +140, +250, +400. That speeding-up shape is the sign of a reinforcing loop.

Reinforcing loops can work in a good direction too. Good, fast answers → customers trust the chatbot → more customers use it → the team sees more real questions → the chatbot improves → even better answers. Same shape, happier result.

---

## Balancing Loops — The Thermostat

A **balancing loop** pushes things back towards a target — like a room thermostat. When the room gets too hot, the cooling switches on. When it gets too cool, it switches off. The temperature stays steady.

QuickBite needs a balancing loop for refunds:

```text
   Refund rate goes above target
          ↓
   Operations team is alerted
          ↓
   Checks are tightened
          ↓
   Refund rate comes back down  ← towards the target
```

A reinforcing loop with **nothing** to balance it will keep growing until something breaks. That is what happened here: there was no alert, so nobody noticed for five weeks.

---

## Delays Make Loops Hard to See

Look at the table again. In weeks 1 to 3, the rise was small. It looked like normal ups and downs. By the time it was obvious, in week 5, the loop had been running for a month.

This is common. The forum post took time to spread. People took time to try it. The weekly numbers took time to show it.

```text
DELAY = the time between a cause and its visible effect
```

The longer the delay, the bigger the problem is by the time anyone sees it. That is why the balancing loop above starts with an **alert** — it shortens the delay between the problem starting and someone noticing.

---

## Second-Order Effects — "And Then What?"

The team needs to stop the fake claims. Someone suggests the obvious fix:

*"Require a photo for every missing-item claim."*

The **first-order effect** — the direct result — is exactly what they want. Fake claims drop, because people can't photograph a drink that was never missing.

But a **second-order effect** is the result **of the result**. To find it, ask: **"and then what?"**

| Level | What happens |
|---|---|
| **First-order** | Every missing-item claim needs a photo → fake claims drop ✓ |
| **Second-order** | Honest customers who already opened the bag, or ate the rest, can't easily prove what's missing → genuine claims refused |
| **Third-order** | Honest customers feel accused → bad reviews → some stop ordering |

The fix solves the problem for fake claimers — and punishes the honest customers, who are most of the people asking. Remember the two directions of failure from **Identifying Failure Modes**: a system can fail by being too strict as well as too generous. This fix swaps one failure for the other.

---

## A Better Fix

Using systems thinking, the team designs a fix that breaks the loop without hurting honest customers:

```text
RP-7  Missing-item claims:
      - First or second claim in 30 days → refund as normal (RP-2)
      - Third or more claim in 30 days → photo required,
        or hand over to a human agent
```

And they add the balancing loop:

```text
ALERT  If missing-item refunds rise more than 20% in a week,
       the operations team is notified the same day.
```

Now ask "and then what?" again:

- **First-order:** repeat fake claimers need a photo → their fake claims stop working
- **Second-order:** the forum tip stops working → fewer people try it → the loop runs backwards and shrinks
- **For honest customers:** nothing changes — almost nobody honestly loses items three times a month

The fix is aimed at the **structure** of the loop — repeat claims — not at every customer.

---

## How to Spot Loops and Effects

Three habits help:

**1 — Watch trends, not single numbers**
One week of 650 refunds looks fine. Six weeks of numbers that speed up shows a loop.

**2 — Ask "and then what?" at least twice**
The first answer is the effect you want. The second and third show the effects you didn't plan for.

**3 — Build in an alarm**
Every important number should have a balancing loop — an alert that tells someone when it moves too far, before the delay hides it.

---

## Quick Recap

- A feedback loop is when a result comes back and affects its own cause
- Reinforcing loops make things grow faster and faster, like a snowball — in a good or bad direction
- Balancing loops push things back towards a target, like a thermostat
- Delays hide loops until they are large — alerts shorten the delay
- A second-order effect is the result of a result; find it by asking "and then what?"
- A fix that stops one failure can create another — aim fixes at the structure of the loop, not at everyone

> **Interview tip:** If asked about the risks of deploying an AI system, mention feedback loops. Give an example of a reinforcing loop — users discovering and sharing a way to get something from the system, causing more users to try it. Then show you think in second-order effects: explain why the obvious fix, like adding checks for everyone, can punish honest users, and how a targeted fix plus an alert breaks the loop instead.

---

## What Is Next

The team now has a new rule, RP-7. But a rule written in a document does nothing on its own. The chatbot has to actually **follow** it — every time, with every customer. The final section, **How Specs Constrain AI**, shows how a spec becomes the guardrail that keeps an AI system inside its rules.
