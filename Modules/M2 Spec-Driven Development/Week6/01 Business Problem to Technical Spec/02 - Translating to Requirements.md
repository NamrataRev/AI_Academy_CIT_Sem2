# Translating to Requirements

---

## Start Here

The developer reads CityCare's problem statement and says:

> *"I understand what's wrong. But what exactly do I build? Can it book appointments, or only share timings? What if two patients want the same slot? What if someone says they have chest pain?"*

A problem statement describes the **problem**. A developer needs **requirements**: clear, checkable statements of what the system must do.

---

## The Translation Ladder

Climb one step at a time. Each step is more precise than the last:

```text
PROBLEM       What's wrong                     "Patients can't get through"
   ↓
GOALS         What "better" means, in numbers  "Unanswered calls under 2 in 10"
   ↓
SCOPE         What's in and what's out         "Bookings: yes. Medical advice: no"
   ↓
REQUIREMENTS  What the system must do          "FR-02 Books a free slot…"
   ↓
CONSTRAINTS   Limits it must work within       "Live in 8 weeks"
```

---

## Step 1: Goals (SMART)

| Goal | Today | Target (after 3 months) |
|---|---|---|
| Unanswered morning calls | 6 in 10 | **Under 2 in 10** |
| Patients arriving when their doctor isn't in | 1 in 10 | **Under 1 in 50** |
| Time to book an appointment | 20+ minutes | **Under 2 minutes** |

Each goal has a **number today**, a **target** and a **deadline**, so later everyone can tell **whether it worked**.

---

## Step 2: Scope

| In scope | Out of scope |
|---|---|
| Doctor timings and leave days | **Medical advice or diagnosis** |
| Booking, cancelling, rescheduling | Prescriptions and medicines |
| Consultation fees, clinic address | Test reports (*planned for later*) |
| | Emergencies (hand over immediately) |

The **out** column tells the assistant what **not** to attempt.

---

## Step 3: Requirements From the Problem

Two kinds of requirement:

| Type | Describes | Example |
|---|---|---|
| **Functional (FR)** | **What** the system does | Books an appointment |
| **Non-functional (NFR)** | **How well** it does it | Replies within 5 seconds |

Now go through the problem line by line:

| Part of the problem | Requirement |
|---|---|
| Patients can't find timings | **FR-01** Tells patients which doctor is available, on which days and times, using **only the online doctor schedule** |
| Booking means waiting on the phone | **FR-02** Books a free slot and sends a confirmation: doctor, date, time and token number |
| Plans change | **FR-03** Cancels or reschedules a booking, **only from the phone number that made it** |
| Wasted trips when a doctor is on leave | **FR-04** If a doctor goes on leave, messages every patient booked that day and offers another slot |
| Some questions need a person | **FR-05** If it can't help, gives the reception number and hours |
| Morning calls go unanswered | **NFR-01** Available 24/7; replies within 5 seconds for 95% of messages |

---

## Step 4: Find What Nobody Asked For

Nobody asked for these. Ask: **what could go wrong, and who could be harmed?**

| What could go wrong | Requirement |
|---|---|
| *"I have fever and cough, which tablet should I take?"* | **FR-06** Never gives medical advice, diagnosis or medicine names. Suggests booking a doctor instead |
| *"My father has chest pain and can't breathe"* | **FR-07** For emergency signs, **immediately** tells them to call the emergency number or go to the nearest emergency department. Does **not** try to book |
| Two patients book the last slot at the same second | **FR-08** A slot can **never** be booked twice |
| Patients share symptoms and history in chat | **NFR-02** Stores only name, phone number and booking. **No** symptoms or medical history |

**FR-07 matters most.** Offering *"next slot: Thursday 10 am"* to someone describing a heart attack could cost a life.

**FR-08 is the most technical.** The system must **lock** a slot while it's being booked, so two people can't grab it at once.

---

## Step 5: Constraints

```text
- Live in 8 weeks
- Timings come ONLY from the online doctor schedule
- Runs on WhatsApp (patients already use it)
- Within the clinic's budget
- Follows India's data protection law (DPDP Act) for patient data
```

**If the schedule is wrong, the assistant is wrong.** Keeping it correct is part of the project.

---

## Quick Check: Sort It

Label each line: **Goal**, **Scope**, **FR**, **NFR** or **Constraint**.

1. "Replies within 5 seconds"
2. "Does not give medical advice"
3. "Unanswered calls under 2 in 10"
4. "Sends a confirmation with the token number"
5. "Must run on WhatsApp"

*Answers:* 1. NFR · 2. Scope (out) · 3. Goal · 4. FR · 5. Constraint

---

## Final Check: Traceability

**Traceability** means every requirement links back to the problem or a risk:

| Requirement | Traces to |
|---|---|
| FR-01, FR-02, NFR-01 | Patients can't get through |
| FR-04 | Wasted trips |
| FR-06, FR-07, FR-08, NFR-02 | Risks found in Step 4 |

Two rules:

- A requirement that traces to **nothing**, like *"sends health tips every morning"*, goes on a "maybe later" list
- Every part of the problem needs **at least one** requirement

---

## Quick Recap

- Climb the ladder: **problem → goals → scope → requirements → constraints**
- Goals need numbers: **today, target, deadline**
- **FR** = what it does. **NFR** = how well it does it
- Write what's **out** of scope, not just what's in
- Find **hidden** requirements: what could go wrong, and who could be harmed?
- Every requirement **traces** back to the problem or a risk

> **Interview tip:** Describe turning a problem into SMART goals, clear scope, then functional and non-functional requirements linked to the problem. Then mention hidden ones, like a clinic assistant that must never give medical advice and must redirect emergencies immediately. That shows you think about risk, not just features.

---

## What Is Next

The team now has goals, scope, requirements and constraints, spread across notes and tables. The next topic puts them into **one complete spec**, with acceptance criteria: the **worked example**.
