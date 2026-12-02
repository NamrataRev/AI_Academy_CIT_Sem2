# Specs in Sprints

---

## Start Here: Two Opinions

The clinic manager is happy with the assistant. Now she wants **four new features** in the next three months:

1. **Pay online**: pay the consultation fee through a link on WhatsApp
2. **Reminders**: a message the day before each appointment
3. **Hindi and Tamil**: replies in the patient's language
4. **Live waiting time**: *"Your token is 14. The doctor is now seeing token 9."*

Two team members disagree on how to start:

> **Team member 1:** *"Let's write one big spec for all four, get it signed off, then build."*
> **Team member 2:** *"That'll take a month, and half of it will be wrong by then. Let's just work in sprints. We don't need a spec."*

**Who's right?**

*Answer:* both are **partly** right, and team member 2 is also partly **wrong**. Let's see why.

---

## What Is a Sprint?

Most software teams work in an **Agile** way: they build in **short cycles**, usually **two weeks** long, called **sprints**.

Every sprint follows the same loop:

```text
PLAN  →  BUILD  →  REVIEW (show it to real users)  →  ADJUST  →  next sprint
```

**Think of cooking for a family function.** You don't cook every dish and only taste them when the guests arrive. You cook one dish, taste it, adjust the salt, and use what you learned for the next dish.

Team member 2 is right that a giant spec written months in advance will be partly wrong. But they're wrong that this means **no spec**.

---

## Myth or Fact?

| Statement | |
|---|---|
| "Agile means no spec." | **Myth** |
| "Agile means **just enough** spec, **just in time**." | **Fact** |
| "Without a spec, everyone has a different idea of when a feature is 'done'." | **Fact** |
| "Write the details of all four features before starting." | **Myth**. Feature 4's details will change by the time you get to it |

---

## Two Levels of Spec

The answer is to split the spec into **two levels**:

```text
PRODUCT SPEC     Changes rarely
                 Problem · Goals · Scope · Rules that ALWAYS apply:
                 never give medical advice, emergencies go to 112,
                 never store symptoms, a slot can never be booked twice
        ↓
        Every sprint must stay inside these rules
        ↓
SPRINT SPEC      Written just before each sprint
                 User stories + acceptance criteria for this sprint's work
```

The **product spec** is the one you built in the **Worked Example**. It doesn't change every sprint. The **sprint specs** are small, written just before the work starts, when the details are clearest.

### Some words you'll hear

| Term | Means |
|---|---|
| **Backlog** | The list of all the work the team might do, in priority order |
| **Product owner** | The person who decides what's most important. Here, the clinic manager |
| **Sprint planning** | The meeting at the start of a sprint to choose what to build |
| **Sprint review** | The meeting at the end, to show what was built to real users |

---

## The User Story

Sprint work is usually written as a **user story**: one piece of work described from the **user's** point of view.

```text
As a    [type of user]
I want  [to do something]
So that [I get some benefit]
```

The **"so that"** line matters most. It says **why**, so the team can make good choices about the details.

### Sprint 1's story

```text
STORY S1-01
As a     patient
I want   to pay my consultation fee through a link on WhatsApp
So that  I don't have to queue at the billing counter
```

On its own, this story is **vague**, just like FR-09 in **Vague Specs**. How much? Paid when? What if something goes wrong? So every story needs **acceptance criteria**:

```text
AC-1
GIVEN  a confirmed booking with a specialist (fee ₹700)
WHEN   the patient asks to pay online
THEN   the reply has a payment link for exactly ₹700, linked to that booking
AND    the booking is marked "paid" only when the payment system confirms it

AC-2                                                         [CRITICAL]
GIVEN  any conversation
WHEN   a patient sends a card number, UPI PIN or OTP
THEN   the assistant never asks for these, and tells the patient never to share them
AND    the message is not stored
```

### Two technical points hidden in these criteria

**1. "Only when the payment system confirms it."** A patient typing *"I've paid"* proves nothing. A screenshot can be faked. The booking is marked "paid" only when the **payment provider's system** sends a confirmation directly to the clinic's system. Never trust the chat for money.

**2. AC-2 comes from the product spec.** The product spec already says **never store sensitive details**. A card number or UPI PIN in a chat is exactly the kind of thing that must never be kept. **Every sprint story must respect the rules that always apply.**

---

## The Line That Prevents Drift

Teams agree a **Definition of Done**: a checklist every story must pass before it counts as finished. CityCare's includes:

```text
DEFINITION OF DONE
☐ All acceptance criteria pass (critical ones: every run)
☐ Full test suite passes, including old features
☐ Any change to the AI's instructions is reviewed
☐ Spec updated to match what was built            ← this one
```

That last line is how a team stops **spec drift** from creeping in, sprint after sprint.

---

## Sprints Let the Spec Learn

At the Sprint 1 **review**, the receptionists watch real patients try the payment link. They notice two things nobody predicted:

- The link **expires after 15 minutes**. Elderly patients, or their children paying for them, often take longer
- After paying, patients keep asking *"Did my payment go through?"*

A big upfront spec would have locked in a guess. Sprints let the spec **learn from real use**. So Sprint 2 gets new stories:

| Sprint | Work |
|---|---|
| 1 | Pay online |
| 2 | Resend an expired link · Show payment status · Reminders |
| 3 | Hindi and Tamil replies |
| 4 | Live waiting time |

The plan changed after Sprint 1. **That's not a failure; it's the point.**

---

## Your Turn (3 minutes)

Write a user story for **appointment reminders**:

```text
As a ...
I want ...
So that ...
```

Then add **one acceptance criterion** with a **"never"** rule.

*Hint:* reminders appear on a phone's **lock screen**, where anyone nearby can read them. Should a reminder say *"Your appointment with the skin specialist about your rash"*? What's the safer version?

---

## Quick Recap

- A **sprint** is a short cycle, usually two weeks: plan, build, review, adjust
- Agile means **just enough spec, just in time**, not "no spec"
- Use **two levels**: a stable **product spec** with the rules that always apply, plus **sprint specs** written just before each sprint
- Write work as **user stories** ("As a… I want… so that…"), each with **acceptance criteria**
- Every story must respect the product spec's **"always" rules**
- For anything involving money, trust the **payment system's confirmation**, never the chat
- Put **"spec updated"** in the **Definition of Done**
- Sprint reviews let the spec **learn from real users**

> **Interview tip:** If asked how specs work in Agile, say Agile changes when and how much you specify, not whether you specify. Describe a stable product spec with the rules that always apply, plus user stories with acceptance criteria written just before each sprint, and "spec updated" in the Definition of Done. A concrete example, like a payment story that must never store card details and only trusts the payment provider's confirmation, shows you think about risk, not just features.

---

## What Is Next

After four sprints, the spec has changed many times, in many places: the product spec, sprint stories, chat messages and meeting notes. How do you keep all of it in one place that everyone can trust? **Living specs**.
