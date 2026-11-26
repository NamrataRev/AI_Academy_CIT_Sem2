# Understanding the Problem

---

**Greenfield College** is a mid-sized college that admits around 1,200 new students every year. Two months before application season opens, the principal sends the team a short message:

*"Every university website has an AI chatbot now. We need one too. Can you build it before admissions open?"*

It would be easy to start straight away — pick a model, write some instructions, put a chat box on the admissions page.

But a spec written from this message would say: *"Build a chatbot."* That tells nobody what the chatbot should do, who it is for, or how anyone will know it worked.

So before writing anything, the team asks one question:

**"What problem is the chatbot supposed to solve?"**

---

## People Ask for Solutions, Not Problems

Most requests arrive as a **solution** — "build a chatbot", "add a dashboard", "use AI". The **problem** behind it is often hidden, even from the person asking.

Think of a patient who walks into a clinic and says: *"Give me antibiotics."*

A good doctor does not just write the prescription. They ask: *"What are your symptoms? How long have you had them?"* The patient may need antibiotics — or something completely different.

The team's job is the same. The principal asked for a chatbot. The team needs to find out what is actually wrong.

---

## Ask "Why?" Until You Reach the Real Problem

A simple technique is to keep asking **"why?"** — usually about five times. This is often called the **5 Whys**.

```text
"We need a chatbot."
   WHY?  → "The admissions office can't keep up with enquiries."
   WHY?  → "In application season, they get 3,000 emails a month."
   WHY?  → "8 in 10 emails ask the same things — eligibility,
            fees, deadlines, documents."
   WHY?  → "Applicants can't find the answers on the website."
   WHY?  → "The information is spread across 12 PDFs, and some
            of them are out of date."
```

The principal asked for a chatbot. The real problem is: **applicants cannot quickly find accurate admissions information — so they email, wait, and some give up.**

That changes what needs to be built. A chatbot that chats about anything would not fix this. What Greenfield needs is a way for applicants to get **correct, up-to-date admissions answers, fast**.

---

## Check the Problem With Facts

A "why" chain is a good start, but each answer could be a guess. The team checks them with three kinds of evidence:

| Source | What the team does | What they find |
|---|---|---|
| **Data** | Reads last year's admissions emails and reply times | 3,000 emails a month at peak; 80% are repeat questions; average reply takes **4 days** |
| **People** | Talks to admissions staff and five first-year students who applied last year | "I emailed about the fee and heard back after a week. I'd already applied somewhere else." |
| **Process** | Tries to find the fee for B.Sc Computer Science on the website | Takes 11 minutes across 3 PDFs — and two PDFs show **different** fees |

The data also shows something the principal had not mentioned: of the applicants who waited more than 3 days for a reply, **1 in 5 never applied**.

Now the problem is not just a story — it has numbers behind it. And the team has found a second problem hiding inside the first: some of the information itself is wrong.

---

## Write a Problem Statement

The team sums up what they learned in a **problem statement** — a short description of the problem, with no solution in it.

A good problem statement answers four questions:

| Question | Greenfield answer |
|---|---|
| **Who** has the problem? | Students applying to Greenfield College, and the admissions staff answering them |
| **What** is the problem? | Applicants can't quickly find accurate admissions information, so they email and wait |
| **Why** does it matter? | Replies take 4 days; 1 in 5 applicants who wait more than 3 days never apply |
| **How** will we know it is better? | Applicants get answers faster, fewer repeat emails, fewer applicants lost |

Put together:

```text
PROBLEM STATEMENT
Students applying to Greenfield College cannot quickly find
accurate information about eligibility, fees, deadlines and
documents. The information is spread across 12 PDFs, some out
of date. In peak season the admissions office receives 3,000
emails a month, 80% of them repeat questions, and replies take
4 days. 1 in 5 applicants who wait more than 3 days never apply.
We want applicants to get accurate answers faster.
```

Notice what is **not** in it: the word "chatbot". A problem statement describes the problem only. Choosing the solution comes next.

---

## Keep the Problem and the Solution Apart

Once the problem is clear, the team can look at more than one solution:

- **One clear admissions page** with all the information in one place, kept up to date
- **Extra temporary staff** during application season
- An **AI admissions assistant** that answers applicants' questions from the official information, any time of day

The principal's chatbot idea is still on the list — but now as **one option for a known problem**, not as the starting point.

The team and the principal agree on the AI admissions assistant — **plus** the single admissions page. The page is a quick win on its own, and it also becomes the one trusted source the assistant answers from. Without it, the assistant would be answering from 12 PDFs that disagree with each other.

If the team had built the general chatbot they were first asked for, it would have spent a season repeating out-of-date fees — confidently.

---

## Common Slips

**Building exactly what was asked**
The request is a starting point, not the spec.

**Jumping to technology**
"Which AI model should we use?" is a question for later. First: what is the problem?

**No numbers**
"Too many emails" cannot be measured. "3,000 a month, 80% repeats, 4-day replies" can.

**Only talking to the person who asked**
The admissions staff and last year's applicants knew things the principal did not.

---

## Quick Recap

- Requests usually arrive as solutions; find the problem behind them first
- Ask "why?" repeatedly — the 5 Whys — until you reach the real cause
- Check the answers with data, people and the actual process
- Write a problem statement: who, what, why it matters, and how you'll know it's better — with no solution in it
- Keep the problem and the solution apart, so you can compare more than one solution

> **Interview tip:** If asked what you do when a stakeholder asks for a specific feature, say you start by finding the problem behind the request. Describe asking "why?" until you reach the root cause, then checking it with data and the people affected. A short example — a "chatbot" request that turned out to be applicants unable to find accurate information — shows you solve the right problem, not just the one you were handed.

---

## What Is Next

The team now knows the real problem. Next, they need to turn it into something a developer can build and a tester can check. The next topic covers **translating the problem into requirements**.
