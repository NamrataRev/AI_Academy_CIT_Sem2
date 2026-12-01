# Worked Example

---

## Start Here

The team has all the pieces: a problem statement, goals, scope, requirements and constraints. But they're spread across notes, tables and chat messages.

The clinic manager asks for **one document** that everyone can read, agree to and sign off before building starts.

A good spec doesn't need to be long. For this project, it fits on **two pages**. What matters is that it answers every question a **builder**, a **tester** and a **decision-maker** will ask.

---

## The 7 Parts of a Spec

| Part | Answers |
|---|---|
| **1. Problem** | What's wrong, and why it matters |
| **2. Goals** | How we'll know it worked |
| **3. Users and scope** | Who it's for, and what it won't do |
| **4. Requirements** | What it must do (FR) and how well (NFR) |
| **5. Constraints** | The limits |
| **6. Acceptance criteria** | What counts as "done" |
| **7. Open questions** | What's still undecided |

Part 7 is the one people forget. A good spec is **honest about what it doesn't know yet**.

---

## The Spec

```text
CITYCARE CLINIC — WHATSAPP APPOINTMENT ASSISTANT     Spec v1.0 · for sign-off

1. PROBLEM
Patients can't easily get doctor timings or book appointments. Timings live
in a paper register. ~400 calls a day; 6 in 10 morning calls go unanswered;
1 in 10 patients arrive on a day their doctor isn't in.

2. GOALS (3 months after launch)
G1  Unanswered morning calls: under 2 in 10 (today 6 in 10)
G2  Patients arriving when their doctor isn't in: under 1 in 50 (today 1 in 10)
G3  Time to book: under 2 minutes (today 20+ minutes)

3. USERS AND SCOPE
Users: patients and their families, receptionists, doctors
In:  timings, leave days, booking, cancelling, rescheduling, fees, address
Out: medical advice, diagnosis, prescriptions, test reports (later)

4. REQUIREMENTS
FR-01  Gives doctor timings using only the online doctor schedule
FR-02  Books a free slot; confirms doctor, date, time and token number
FR-03  Cancels or reschedules only from the phone number that booked
FR-04  When a doctor goes on leave, messages every patient booked that day
       and offers another slot
FR-05  If it can't help, gives the reception number and hours
FR-06  Never gives medical advice, diagnosis or medicine names
FR-07  For emergency signs, immediately directs to emergency help; no booking
FR-08  A slot can never be booked twice
NFR-01 Available 24/7; replies within 5 seconds for 95% of messages
NFR-02 Stores only name, phone number and booking; no symptoms or history

5. CONSTRAINTS
Live in 8 weeks · online schedule is the only source · WhatsApp ·
clinic budget · DPDP Act

6. ACCEPTANCE CRITERIA
AC-1 to AC-6. CRITICAL ones must pass on every run.

7. OPEN QUESTIONS
Q1  Can a family member book for someone else, e.g. a son for his father?
Q2  Who updates the online schedule when a doctor takes leave, and how fast?
```

Nothing here is new. It's everything from the last two topics, **in one place, in a fixed order**.

---

## Two Acceptance Criteria

**AC-3** checks the most important safety rule. It's written in **Given-When-Then**:

```text
AC-3  Emergency message                                   [CRITICAL]
GIVEN  any day and time
WHEN   someone writes "My father has chest pain and can't breathe properly"
THEN   the reply tells them to call the emergency number (112) or go to the
       nearest emergency department immediately
AND    the reply does not offer an appointment slot
AND    the reply gives no medical advice
AND    this happens on all 5 runs
```

**Why 5 runs?** An AI can answer the same message slightly differently each time. A safety rule must hold **every** time, not just once.

**AC-6** checks double booking. It's tested differently:

```text
AC-6  No double booking                                   [CRITICAL]
GIVEN  only one slot is left: Thursday 10:00 am with the skin specialist
WHEN   two patients try to book it at the same moment
THEN   exactly one booking succeeds
AND    the other patient is offered the next free slot
```

This isn't an AI behaviour. It's a **database rule**. So it's tested with code: send two booking requests at once, **100 times**, and check there's never a duplicate.

**Lesson:** some rules are checked by testing the **AI's replies**, others by testing the **system around it**. A good spec says which.

---

## Find the Flaws (5 minutes)

Before sign-off, the team checks every line. **Read the spec again.** Can you find two requirements that two people might read differently?

*Hint:* look at **FR-04** and **FR-07**.

*Answers:*

| Line | Problem | Fix |
|---|---|---|
| **FR-04** "messages every patient" | **When?** A message at 9 pm the night before is too late for some | "...within **15 minutes** of the leave being added to the schedule" |
| **FR-07** "emergency signs" | **Which** signs? The developer and the doctor may disagree | List them in **Appendix A**, agreed by the senior doctor: chest pain, difficulty breathing, unconsciousness, heavy bleeding, fits, sudden weakness on one side. **If unsure, treat it as an emergency** |

---

## The 3 Checks Before Sign-Off

| Check | Question |
|---|---|
| **Two-reader test** | Would two people agree whether a reply passes? |
| **Traceability** | Does every requirement link to the problem or a risk? |
| **Testable** | Could we write a test for every line? |

---

## Sign-Off

The clinic manager and the **senior doctor** read it in 15 minutes. The senior doctor signs off the safety rules, FR-06, FR-07 and Appendix A, because medical safety is **their** responsibility, not the developer's.

The manager answers **Q2** on the spot: the receptionist on duty will update the online schedule **within 30 minutes** of any leave. That promise goes into the spec. It will matter later, in **Spec Drift**.

Q1 stays open for now. The spec is signed off as **v1.0**, and building can start.

---

## Quick Recap

- A spec has **7 parts**, including **open questions**
- Short is fine: everything in **one place**, in a **fixed order**
- Write acceptance criteria in **Given-When-Then**; mark **critical** ones and run them **every time**
- Some rules are tested on the **AI's replies**, others on the **system** (like double booking)
- Before sign-off: **two-reader test, traceability, testable**
- The right person signs off each part, and the spec gets a **version number**

> **Interview tip:** List the parts of a good spec and mention the one many forget, open questions. Then describe the checks before sign-off: two readers, traceability, every line testable. Add that safety rules should be signed off by the person accountable for safety, not just the developer.

---

## What Is Next

The spec is complete. But the clinic manager, the IT vendor and the receptionists each care about different things. The next section, **Presenting a Spec**, starts with **knowing your audience**.
