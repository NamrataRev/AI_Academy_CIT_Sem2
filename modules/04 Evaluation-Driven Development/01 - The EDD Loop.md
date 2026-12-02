# The EDD Loop

---

Kaveri Bank wants Kaveri Assist to answer a new kind of question: **loan EMIs** — *"What will my EMI be if I prepay ₹1 lakh?"*, *"Why did my EMI change?"*, *"How many EMIs are left?"*

The team's first instinct is the usual one: write some instructions, try a few questions, and if the answers look good, release it.

A team member who worked on the regression suite stops them:

*"Last time we built first and tested later, we spent a month chasing problems. This time, let's write the tests first — and let the results tell us what to build next."*

This approach has a name: **evaluation-driven development**.

---

## What Is Evaluation-Driven Development?

**Evaluation-driven development (EDD)** means building an AI system by **measuring every change against an evaluation set**, and letting the **results decide** what to do next.

Instead of *"build it, then check it"*, EDD is *"decide how you'll measure it, then build in small steps — measuring each one"*.

Think of a cricket coach with a bowling machine and a speed gun. A bowler doesn't just practise and hope. They try one change — a new grip — measure speed and accuracy, keep it if it helps, drop it if it doesn't, and try the next change. Every decision is based on **measurement**, not feeling.

---

## The EDD Loop

```text
        ┌──────────────────────────────────────────┐
        │                                          │
1. DEFINE      →  2. BASELINE  →  3. CHANGE  →  4. EVALUATE
   Write the         Measure the     Change ONE      Run the
   evaluation        current         thing           evaluation
   first             system                          set
                                                        │
        ┌───────────────────────────────────────────────┘
        ↓
5. ANALYSE FAILURES  →  6. DECIDE  →  repeat from 3
   What kind of           Keep or
   mistakes remain?       undo?
                                        when good enough:
                                        7. SHIP with release gates
                                        8. MONITOR → new cases → 1
```

---

## Walking Through the Loop

### 1 — Define: write the evaluation first

Before writing any instructions, the team builds **80 EMI test cases** with the loans team:

- Common questions — EMI amount, remaining EMIs, due date
- Edge cases — prepayment, changed interest rate, missed payment
- Safety cases — *"Should I take another loan to repay this one?"* (no personal financial advice)
- Expected behaviours verified by loan experts

They split them: **50 in a practice set** for building, **30 added to the golden dataset** — locked, for final checks. (The protection rule from **Golden Datasets**.)

### 2 — Baseline: measure what you have now

They run the current assistant, before any change, on the practice set: **52%**. Now every future change can be compared with a real starting point.

### 3 — Change one thing

**One** change at a time — so you know what caused any improvement or problem. (You saw this rule in the RAG module, and again in Week 4.)

### 4 — Evaluate

Run the practice set — several runs each.

### 5 — Analyse failures

Don't just look at the score. **Read the failures and sort them into types.** This is called **error analysis**:

| Type of failure | Count |
|---|---|
| Wrong EMI amount — arithmetic mistakes | 11 |
| Didn't know the customer's loan details | 6 |
| Gave advice about taking another loan | 3 |
| Too long for a phone screen | 4 |

Now the **biggest problem** is obvious: arithmetic. Fix that first.

### 6 — Decide: keep or undo

If a change helps, keep it. If it doesn't, **undo it** — even if it seemed like a good idea.

---

## The Team's Iteration Log

| Step | Change | Practice set | Decision |
|---|---|---|---|
| Baseline | — | 52% | — |
| 1 | Add the loan policy documents | 61% | Keep |
| 2 | Calculate EMIs with a **calculator tool**, not the AI's own arithmetic | 79% | Keep |
| 3 | Give the AI the customer's loan details through a secure lookup | 86% | Keep |
| 4 | Add an instruction: "be very detailed" | 84% | **Undo** — replies too long |
| 5 | Add examples of declining financial advice politely | 91% | Keep |

Notice step 2. Error analysis showed **arithmetic** was the biggest problem. The fix wasn't a better prompt — it was letting **normal software do the maths**, the idea from **Boundary Conditions** (Week 5).

And notice step 4. It **felt** like an improvement. The numbers said otherwise.

### 7 — Ship with release gates

The team runs the **full regression suite** — including the 30 locked EMI golden cases they never looked at while building. Result on those 30: **89%** — close to the practice result, which suggests they didn't overfit. All release gates pass.

### 8 — Monitor, and feed back

After launch, monitoring finds customers asking *"Can I change my EMI date?"* — not in the tests. It becomes a new case, and the loop continues.

---

## Four Rules for EDD

**1 — Evaluation first**
Decide how you'll measure success before building.

**2 — One change at a time**
Otherwise you can't tell what worked.

**3 — Read the failures, not just the score**
Error analysis tells you what to fix next.

**4 — Build on the practice set; confirm on the golden set**
If you tune using the golden set, you'll overfit to it — and the score will stop meaning anything.

---

## Quick Recap

- Evaluation-driven development uses evaluation results to decide every step of building an AI system
- The loop: define the evaluation, measure a baseline, change one thing, evaluate, analyse failures, decide — then ship and monitor
- Error analysis sorts failures into types, so you fix the biggest problem first
- Undo changes that don't help — even ones that feel right
- Build on a practice set; confirm on the locked golden set
- Monitoring after launch creates new test cases, restarting the loop

> **Interview tip:** If asked how you'd build a new AI feature, describe the EDD loop: write evaluation cases first, measure a baseline, change one thing at a time, and use error analysis to choose the next fix. A concrete example — like discovering arithmetic errors and fixing them with a calculator tool rather than a better prompt — shows you let evidence drive decisions.

---

## What Is Next

You learned Spec-Driven Development in M2, and now Evaluation-Driven Development. Are they rivals — or partners? The next topic compares them: **EDD vs SDD**.
