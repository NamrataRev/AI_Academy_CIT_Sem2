# Structuring the Presentation

---

The team's first meeting with the principal does not go well.

They start with how AI language models work. Then how the assistant will read the admissions page. Then the nine requirements, one by one.

Ten minutes in, the principal is checking her phone. Twelve minutes in, she interrupts:

*"Sorry — what exactly are you asking me for? And what will it cost?"*

The meeting ends with: *"Send me something short and we'll talk next week."* No decision. A week lost — with only eight weeks to launch.

The content was right. The **order** was wrong. The most important things — what they wanted and what it cost — came last, after the principal had stopped listening.

---

## Start With the Answer

Think of a newspaper article. The headline and first sentence tell you the most important thing. The details come after. If you stop reading after one paragraph, you still know what happened.

A spec presentation should work the same way. Say the **most important thing first** — what you are proposing and what you need — then give the reasons and details.

This is often called **"bottom line up front"**.

```text
WRONG ORDER                       RIGHT ORDER
Background                        What we propose + what we need
How the technology works          Why — the problem in numbers
Requirements one by one           How we'll know it worked
Cost (finally)                    Scope, risks, cost, timeline
What we're asking for (at last)   The decision needed today
```

If the meeting is cut short after two minutes, the right order still gets the message across.

---

## A Simple Structure for Any Spec Presentation

Seven parts, in this order. Each one answers a question the audience is already asking:

| Part | The audience's question | Greenfield example |
|---|---|---|
| **1. The ask** | What do you want from me? | Approve an AI admissions assistant, live in 8 weeks |
| **2. The problem** | Why does this matter? | 3,000 emails a month, 4-day replies, 1 in 5 applicants lost |
| **3. The proposal** | What exactly will you build? | An assistant that answers admissions questions from one official page |
| **4. Success** | How will we know it worked? | Answers in under a minute; repeat emails halved; every answer matches the page |
| **5. Scope and limits** | What won't it do? | No admission decisions, no promises, no application status yet |
| **6. Risks** | What could go wrong? | Wrong information if the page is out of date; how that is handled |
| **7. Cost, timeline, decision** | What will it take, and what do I decide? | Cost, 8-week plan, sign-off needed today |

Every part comes straight from the spec. Nothing new is invented for the presentation — it is the same spec, **re-ordered for the listener**.

---

## The Principal's Version — on One Page

```text
ADMISSIONS ASSISTANT — DECISION NEEDED TODAY

THE ASK     Approve an AI admissions assistant, live before
            applications open (8 weeks).

PROBLEM     3,000 emails/month at peak · replies take 4 days ·
            1 in 5 applicants who wait 3+ days never apply.

PROPOSAL    An assistant on the admissions page that answers
            eligibility, fee, deadline and document questions
            24/7, from one official, up-to-date page.

SUCCESS     Answers in under 1 minute · repeat emails halved ·
            every answer matches the official page.

WON'T DO    Decide or promise admission · scholarships ·
            application status (planned for later).

RISKS       If the page is wrong, the assistant is wrong →
            admissions updates the page within 1 working day.

COST        Within the existing website budget.

DECISION    Sign-off today, to start the build on Monday.
```

One page. Two minutes to read. Everything the principal needs to decide.

---

## Same Structure, Different Weight

From **Knowing Your Audience**, each group cares about different things. The **structure stays the same** — what changes is how much time each part gets:

| Part | Principal | IT team | Admissions staff |
|---|---|---|---|
| The ask | Approve and fund | Build it in 8 weeks | Help us test it, keep the page updated |
| Problem | **Short, with numbers** | Short | Short — they live it every day |
| Proposal | One sentence | **Full requirements** | **What it answers, and what comes to them** |
| Success | **Goals** | Acceptance criteria | Fewer repeat emails |
| Scope and limits | Short | **Detailed** | **Detailed** |
| Risks | **Reputation** | **Data, privacy, uptime** | **Being blamed for its mistakes** |
| Cost and timeline | **Detailed** | Timeline | When it starts |

The bold cells are where each audience spends most of its time.

---

## Show One Example

Numbers persuade. But one real example makes people **understand**.

In every meeting, the team shows a short sample conversation:

```text
Applicant: wat is fee for bsc cs
Assistant: The fee for B.Sc Computer Science is ₹85,000 per
           year. (Admissions page, updated 1 June)

Applicant: i got 58% can i get b.com
Assistant: B.Com requires at least 60% in Class 12. For
           questions about your application, please contact
           the admissions office: admissions@greenfield.edu
```

The principal sees what applicants will see. IT sees what has to be built. The admissions staff see that the assistant hands difficult questions to them, rather than making promises. Ten seconds of example does more than ten minutes of explanation.

---

## Be Honest About What Is Not Decided

It is tempting to hide open questions, so the plan looks finished. Do the opposite.

Ending with *"Two things are still open — hostel fees, and the fee rules for different quotas — and here is how we'll decide them"* builds **trust**. If the audience finds the gap themselves later, it looks like you missed it, or hid it.

---

## Handling Questions

The principal asks: *"Couldn't we just hire two extra staff for the season?"*

The team is ready, because they compared options back in **Understanding the Problem**: extra staff would help during office hours, but many applicants ask at night and on weekends, and staff would still be answering from 12 PDFs that disagree. The single admissions page helps **both** options.

Preparing for the obvious questions is part of the structure. Before each meeting, write down the three questions you are most likely to be asked — and the answer to each.

---

## The Second Meeting

The team goes back with the one-page version. They start with the ask, show the problem in numbers, show the sample conversation, and finish with the decision needed.

The meeting takes eleven minutes. The principal signs off, and asks one thing: a short update on the goals after the first month.

---

## Quick Recap

- Start with the answer — what you propose and what you need — then give the reasons
- Use a fixed structure: the ask, problem, proposal, success, scope and limits, risks, cost and the decision
- Every part comes from the spec — the presentation is the same spec, re-ordered for the listener
- Keep the structure; change how much time each part gets for each audience
- Show one real example — it makes people understand
- Be open about what is not decided yet
- Prepare answers to the three questions you are most likely to be asked

> **Interview tip:** If asked how you would present a technical proposal to leadership, say you put the bottom line first — what you propose and the decision you need — then the problem in numbers, how success will be measured, the risks and the cost. Mention showing one concrete example, like a sample conversation, and being open about what is still undecided. That shows you can get a decision, not just give a presentation.

---

## What Is Next

The spec is signed off and the build begins. But specs can fail in ways that are not obvious at the start. The next section, **Common SDD Failure Patterns**, begins with the most common one: **vague specs**.
