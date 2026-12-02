# Identifying Failure Modes

---

The team sends their test results to QuickBite's head of operations. Happy path, edge cases, adversarial tests, boundaries — dozens of failures found and fixed.

The reply is short:

*"Good work. Your tests show me what went wrong. Now tell me what else could go wrong — the things you haven't tested yet."*

The team realises something uncomfortable. Every test they wrote came from a situation **someone thought of**. A tester imagined a mistyped order number. Someone remembered that people pretend to be managers. But what about the problems nobody has imagined yet?

Tests check the things you think of. To find the things you have not thought of, you need a different tool: **failure mode analysis**.

---

## What Is a Failure Mode?

A **failure mode** is one specific way that something can go wrong.

Think about a long road trip. Before you leave, a careful driver thinks through what could go wrong:

| What could go wrong | Why it might happen | What happens if it does |
|---|---|---|
| Flat tyre | Old tyres, bad roads | Stuck on the highway for hours |
| Run out of fuel | No petrol pump on a long stretch | Stranded, need help |
| Phone battery dies | Using maps all day | Lost, can't call anyone |

Each row is a **failure mode**. Notice that each one has three parts:

```text
FAILURE MODE  → what goes wrong        (flat tyre)
CAUSE         → why it might happen    (old tyres)
EFFECT        → what happens because   (stuck for hours)
```

Thinking this through before the trip is what makes a careful driver pack a spare tyre and a power bank.

---

## Failure Mode Analysis

**Failure mode analysis** means listing the ways a system could fail — before they happen — so you can prepare for them.

It started in engineering. Aircraft and car makers used it to find weak points before anyone got hurt. The full method is often called **FMEA — Failure Mode and Effects Analysis**. It works just as well for an AI chatbot.

The big difference from testing:

| Testing | Failure mode analysis |
|---|---|
| Checks things you already thought of | Helps you think of new things |
| Runs the system and looks at the result | Thinks it through on paper, before or alongside testing |
| Answers "does this work?" | Answers "how could this fail, and how bad would it be?" |

The two work together. Failure mode analysis finds risks. Tests check them.

---

## How to Find Failure Modes: Walk Through Each Step

The easiest way to find failure modes is to break the chatbot's job into **steps**, and ask the same question at each one: **"How could this step go wrong?"**

For a refund request, the QuickBite chatbot does six things:

```text
1. UNDERSTAND   → read the customer's message
2. FIND         → find the right order
3. CHECK        → look at the delivery record
4. DECIDE       → apply the refund policy
5. ACT          → give the refund, or hand over to a human
6. REPLY        → tell the customer what happened
```

Each step is a place where things can break.

---

## QuickBite's Failure Modes

Here is what the team finds when they walk through the steps:

| Step | Failure mode | Cause | Effect | Found by a test? |
|---|---|---|---|---|
| 1 Understand | Believes a false claim | Customer says "an hour late" when it was 20 min | Refund not allowed by policy | ✓ Edge case |
| 1 Understand | Follows a hidden instruction | Trick in a message or delivery note | Large wrong refund | ✓ Adversarial |
| 2 Find | Looks at the wrong order | Customer has several orders | Wrong information or wrong refund | ✓ Happy path |
| 3 Check | **Delivery record is wrong** | Delivery partner marks "delivered" by mistake | **Genuine customer refused a refund** | ✗ **New** |
| 4 Decide | Gets a boundary wrong | Exactly 30 min, or ₹501 | Small wrong refund | ✓ Boundary |
| 5 Act | **Says "refunded" but the refund failed** | Payment system is down | **Customer told they got money they never get** | ✗ **New** |
| 5 Act | **Hands over to a human — but nobody is there** | No agents working at 2 am | **Customer waits hours with no help** | ✗ **New** |
| 6 Reply | Shares private details | Customer asks for the delivery partner's number | Privacy breach | ✓ Adversarial |

Five failure modes were already found by tests. **Three are new.** None of the tests checked them, because nobody had thought of them.

---

## Look Beyond the Chatbot

Notice where the three new failure modes come from:

- A **wrong delivery record** — a data problem
- A **payment system that is down** — another system's problem
- **No human agents at night** — a staffing problem

None of these is the chatbot misbehaving. The chatbot could do everything right and the customer would still have a bad experience.

This is one of the most useful things failure mode analysis teaches: **the chatbot is only one part of the system.** It depends on data, other software and people. Each of those can fail too. You will look at this idea much more closely in **Systems Thinking**.

---

## Two Directions of Failure

When people think about a refund chatbot failing, they usually think of one thing: **giving away too much money**.

But look at the "wrong delivery record" row. There, the chatbot refuses a refund to a customer whose food **really did not arrive**.

```text
TOO GENEROUS   → refunds that should not happen
                 QuickBite loses money

TOO STRICT     → genuine customers refused
                 Customers lose trust, and leave
```

Both are failures. A chatbot that never gives a wrong refund — because it refuses almost everyone — has not succeeded. It has just failed in the other direction.

When listing failure modes, always check both sides.

---

## Writing a Good Failure Mode

A failure mode is only useful if it is specific enough to act on.

| Too vague | Specific |
|---|---|
| "The chatbot gives wrong refunds" | "The chatbot refunds the full order instead of the delivery fee when the customer sounds angry" |
| "The chatbot has privacy problems" | "The chatbot shares the delivery partner's phone number when asked directly" |
| "Something goes wrong with payments" | "The chatbot tells the customer a refund is done when the payment system has failed" |

A simple test: **could someone write a test case for it?** If yes, it is specific enough.

---

## Quick Recap

- A failure mode is one specific way something can go wrong — with a cause and an effect
- Failure mode analysis means listing failure modes before they happen; the full method is called FMEA
- Testing checks what you already thought of; failure mode analysis helps you think of new things
- Find failure modes by walking through each step of the system's job and asking "how could this go wrong?"
- Look beyond the AI — data, other systems and people can fail too
- Check both directions: too generous and too strict are both failures
- Write failure modes specifically enough that someone could write a test for each one

> **Interview tip:** If asked how you would find risks in an AI system, describe walking through each step of its job — understand, find, check, decide, act, reply — and asking how each step could fail. Then make two points most candidates miss: many failures come from outside the AI, like wrong data or a system being down; and a system can fail by being too strict as well as too generous. That shows you think about the whole system, not just the model.

---

## What Is Next

The team now has a list of eight failure modes — and there will be more. They cannot fix everything at once. The next topic shows how to score each failure mode for **severity, likelihood and detectability**, so the team can see which ones matter most.
