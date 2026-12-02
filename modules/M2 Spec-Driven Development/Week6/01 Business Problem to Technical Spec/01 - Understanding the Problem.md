# Understanding the Problem

---

## Start Here: The Request

**CityCare Clinic** is a busy neighbourhood clinic with four doctors. One morning, the clinic manager sends the team a message:

> *"Every hospital has an app now. We need an AI app too. Can you build it in two months?"*

**Quick question:** what would you do first?

- **A.** Choose an AI model and start building
- **B.** Design the app's screens
- **C.** Find out what problem the app should solve

*Answer:* **C.** A spec written from this message would just say *"Build an AI app."* That tells nobody what it should do, who it's for, or how we'll know it worked.

---

## People Ask for Solutions, Not Problems

Most requests arrive as a **solution**: *"build an app"*, *"add a chatbot"*, *"use AI"*. The real **problem** is hidden behind it.

It's like a patient walking in and saying *"Give me antibiotics."* A good doctor first asks about the **symptoms**. The patient might need something completely different.

The team should act like that doctor.

---

## Play Detective: The 5 Whys

Keep asking **"Why?"** until you reach the real cause:

```text
"We need an AI app."
  WHY? → The reception desk is overloaded.
  WHY? → The phone rings about 400 times a day.
  WHY? → Patients call to ask which doctor is in, what time,
         and to book or cancel appointments.
  WHY? → They can't find this anywhere else.
  WHY? → Doctor timings live only in a paper register at the
         front desk, and they change often.
```

**The real problem:** patients can't easily find **correct doctor timings** or **book an appointment** without getting through on a busy phone line.

That changes everything. A general "AI app" won't fix it. CityCare needs patients to get **correct timings and bookings, quickly**.

---

## Check It With Facts

Each "why" could be a guess. So the team checks:

| Check | What they found |
|---|---|
| **Data**: the phone log | About 400 calls a day; **6 in 10** calls between 9 and 11 am go **unanswered**; **7 in 10** calls ask the same few things |
| **People**: receptionists and patients | *"I called five times and gave up. I just came and waited two hours."* |
| **Try it yourself**: call to book an appointment | 20 minutes of trying, then a **busy tone** |

And one surprise: about **1 in 10** patients arrive on a day **their doctor isn't in**. A wasted trip, often for someone who is unwell.

---

## Write a Problem Statement

A **problem statement** describes the problem only. No solution.

| Ask | CityCare's answer |
|---|---|
| **Who** has the problem? | Patients, and the receptionists answering them |
| **What** is it? | Patients can't easily get correct timings or book an appointment |
| **Why** does it matter? | Most morning calls go unanswered; 1 in 10 patients make a wasted trip |
| **How** will we know it's better? | Fewer unanswered calls, fewer wasted trips, quicker bookings |

Notice: the word **"app"** isn't there.

---

## Now Compare Solutions

With the problem clear, the team lists options:

- **A second receptionist** for the morning rush
- **One up-to-date doctor schedule**, online, instead of the paper register
- An **AI assistant on WhatsApp** that tells patients the timings and books or cancels appointments, any time

They choose the **WhatsApp assistant plus the online schedule**. The schedule is a quick win on its own, and it gives the assistant **one trusted source**. Without it, the assistant would just be guessing from an old register.

And WhatsApp, not a new app? Most patients **already use it**. Asking an unwell, elderly patient to download a new app is another problem.

---

## Your Turn (3 minutes)

The college librarian says: *"We need an app for the library."*

Write down **three "Why?" questions** you'd ask, and **one fact** you'd want to check.

*Example:* "Why? What's difficult for students today?" → maybe they can't tell if a book is available. Check: how many students ask at the desk each day?

---

## Quick Recap

- Requests arrive as **solutions**. Find the **problem** first
- Ask **"Why?"** until you reach the real cause, then **check it with facts**
- A problem statement has **no solution** in it
- Only then compare solutions, and think about **who** will use it

> **Interview tip:** If a stakeholder asks for a specific feature, say you'd first find the problem behind it by asking "why?" and checking with data and the people affected. For example, an "AI app" request that turned out to be patients unable to get through on the phone or find correct doctor timings.

---

## What Is Next

The team now knows the real problem. But a developer can't build from a problem statement alone. The next topic turns it into clear, checkable requirements: **translating to requirements**.
