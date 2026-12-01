# Spec Quality as a Professional Skill

---

The admissions season ends. The team meets the principal to review the year, using the goals they wrote at the very start:

| Goal | Before | After one year |
|---|---|---|
| Time to get an answer | 4 days | Under 1 minute |
| Repeat emails at peak | 2,400 a month | 900 a month |
| Answers matching the official page | Many PDFs out of date | Checked every season — all matching |
| Applicants lost after waiting 3+ days | 1 in 5 | Too few to measure |

The principal is pleased. Then she says something the team does not expect:

*"The library, the exams office and the hostel office all want something similar. I don't want to give them a chatbot. I want to give them what you did first — the questions, the spec, the checks. Can one of you show them how?"*

What she wants to copy is not the technology. It is the **way the team thought** about the problem. That is the subject of this final topic.

---

## Why Specs Matter More Than Ever

AI tools can now write code, draft documents and answer questions in seconds. That makes **building** faster and cheaper than ever before.

But look back at every failure in this course:

- The FAQ assistant inventing a late penalty
- The food delivery chatbot refunding ₹380 it was never allowed to
- The admissions assistant promising hostel rooms that did not exist

None of them happened because the AI was not clever enough. They happened because nobody had clearly said **what it should and should not do**.

When building gets easier, the hard part moves. It becomes deciding **what to build**, saying it **clearly**, and **checking** that it was built right. Those are spec skills — and they are what make you valuable when a machine can do the typing.

---

## What a High-Quality Spec Looks Like

Here is everything from the course, in one checklist:

| Quality | Question to ask | Where you learned it |
|---|---|---|
| **Starts from the problem** | Do we know the real problem, with numbers? | Understanding the Problem |
| **Measurable goals** | Will we know if it worked? | Translating to Requirements |
| **Clear scope** | Does it say what is out, as well as in? | Translating to Requirements |
| **Testable requirements** | Could two readers agree on pass or fail? | Writing Testable Requirements |
| **Says what it must never do** | Are the hard limits written down? | Functional Requirements |
| **Right level of detail** | Precise about facts and limits, open about wording? | Vague Specs · Over-Specification |
| **Acceptance criteria** | Is "done" agreed before building? | What Acceptance Criteria Are |
| **Risks considered** | Have we asked what could go wrong? | Failure Mode Analysis |
| **Honest about unknowns** | Are open questions listed? | Worked Example |
| **Kept alive** | Is it current, versioned and owned? | Spec Drift · Living Specs |

You do not need every row for a small task. But the more a mistake would cost, the more rows you should be able to tick.

---

## What This Looks Like in Your First Job

You will probably not write a full spec in your first month. But spec skills show up in small ways, every day:

**When you are given a vague task**
Your manager says: *"Add a search box to the reports page."* Instead of starting straight away, you ask: *"What should people be able to search for? What should happen if nothing matches? How will we know it's working?"* Three questions, two minutes — and you build the right thing the first time.

**When you start your own work**
Before you begin, write three to five lines: what you are building, what it will not do, and how you will check it. Share it with your lead. If they would have expected something different, you find out in five minutes instead of five days.

**When you finish your work**
Show how it meets the acceptance criteria — not just "it's done".

**When something changes**
Update the spec, the ticket or the notes — not just the code.

These habits are small. Over a year, they are what make people trust your work.

---

## How People Recognise a Strong Spec Writer

| Less experienced | More experienced |
|---|---|
| Builds exactly what was asked | Asks what problem the request is solving |
| "It should be fast and accurate" | "95% of replies in 5 seconds, matching the source exactly" |
| Writes only what the system does | Also writes what it must never do |
| Hides what isn't decided | Lists open questions honestly |
| Writes the spec once | Keeps it current |
| One explanation for everyone | Explains it differently for each audience |

None of the right-hand column needs years of experience. It needs habits — the ones you practised in this course.

---

## Showing the Skill to Employers

In interviews and in your portfolio, a good spec is strong evidence of how you think.

- **In your portfolio:** for any project, include a one-page spec — problem, goals, scope, key requirements, acceptance criteria — alongside the code or demo
- **In interviews:** when asked about a project, start with the problem and how you defined success, before the technology
- **In system design questions:** ask clarifying questions first — who is it for, what is out of scope, what must never happen. Interviewers are often watching for exactly this

A candidate who says *"First, I'd want to understand the problem"* stands out from ten who start drawing boxes.

---

## Back to the Beginning

At the very start of this course, you asked a friend to rearrange your room.

*"Just make it better"* cost two hours and got the wrong result. *"Desk by the window, bed against the left wall, wardrobe must still open"* got exactly what you wanted.

Every system in this course followed the same path — an FAQ assistant, a food delivery chatbot, an admissions assistant. Each started with a vague request. Each became useful only when someone defined the outcome clearly, checked it carefully, and kept it current.

The tools will keep changing. The models will keep getting more capable. But someone will always need to decide what "right" looks like, and say it clearly enough to check.

That someone can be you.

---

## Quick Recap

- As AI makes building faster, deciding what to build — and saying it clearly — becomes the scarce skill
- The failures in this course came from unclear specs, not from AI that wasn't clever enough
- A high-quality spec starts from the problem, has measurable goals, clear scope, testable requirements, hard limits, acceptance criteria, considered risks, honest open questions — and stays current
- In your first job, spec skills show up as small habits: asking clarifying questions, writing a few lines before you start, showing work against acceptance criteria and updating notes when things change
- In portfolios and interviews, starting with the problem and how you defined success sets you apart

> **Interview tip:** If asked "What is a skill you have that AI can't replace?", talk about turning vague requests into clear, testable specifications. Give one example from your own work: the request you were given, the questions you asked, the spec you wrote and how it changed what was built. That shows the judgement employers are looking for — knowing what "right" looks like before anything gets built.

---

## What Is Next

This completes Week 6 — and the Spec-Driven Development section of the course. You can now take a business problem, turn it into a clear spec, present it to the right people, avoid the common failure patterns, and keep it alive as the system grows.
