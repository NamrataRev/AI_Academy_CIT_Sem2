# Translating to Requirements

---

The problem statement is agreed. The principal is happy. The team shares it with the developer who will build the admissions assistant.

The developer reads it twice and asks:

*"This tells me what's wrong. It doesn't tell me what to build. Which questions should it answer? What happens when it doesn't know? How fast is fast enough? And how will we know it worked?"*

All fair questions. A problem statement describes the **problem**. A developer needs **requirements** — clear, checkable statements of what the system must do.

This topic is about the step in between: **translating a business problem into requirements**.

---

## The Translation Ladder

Going from problem to requirements is easier in small steps. Each step makes things a little more precise:

```text
PROBLEM      What is wrong, and why it matters
   ↓
GOALS        What "better" looks like, in numbers
   ↓
SCOPE        Who it is for — what is in, what is out
   ↓
REQUIREMENTS What the system must do, and how well
   ↓
CONSTRAINTS  The limits the solution must work within
```

Think of planning a college trip. "The students need a break" is the problem. "A one-day trip, under ₹800 per student, back by 7 pm" are the goals and constraints. "Bus at 8 am, lunch included, a teacher for every 20 students" are the requirements. Each step turns a feeling into something you can actually organise.

---

## Step 1 — Turn "Better" Into Goals

The problem statement ended with: *"We want applicants to get accurate answers faster."*

That is still vague. So the team turns it into **goals** — using **SMART**, so each one can be measured:

| Goal | Today | Target |
|---|---|---|
| Time for an applicant to get an answer | 4 days | Under 1 minute, for common questions |
| Repeat emails to the admissions office | 2,400 a month at peak | Halved by the end of the first season |
| Accuracy of answers | Some PDFs out of date | Every answer matches the current admissions page |

These goals do two jobs. They tell the team what to aim for. And at the end of the season, they tell everyone whether the project **worked**.

---

## Step 2 — Decide the Scope

Next, the team decides **who** the assistant is for, and **what it will and will not do**.

**Who will use it:**
- Applicants — mostly 17–18 years old, often on a phone
- Parents — who ask many of the fee questions
- Admissions staff — who receive the questions the assistant cannot answer

**In and out of scope:**

| In scope | Out of scope |
|---|---|
| Eligibility for each programme | Deciding whether someone is admitted |
| Fees and payment dates | Scholarships decisions |
| Deadlines | Checking an individual application's status |
| Documents needed and how to apply | Career or course counselling |

Writing the **out of scope** column is as important as the in-scope one. It stops the project quietly growing — and it tells the assistant what to hand over instead of guessing.

Application status is a good example. Applicants will want it. But it needs a connection to the admissions system, which will take longer. So it goes on the list for **later**, not into the first version.

---

## Step 3 — Turn Each Part of the Problem Into Requirements

Now the team goes back to the problem statement, line by line, and asks: **what must the system do about this?**

| Part of the problem | Requirement |
|---|---|
| Applicants can't find the information | **FR-01** Answers questions about eligibility, fees, deadlines and documents, using only the official admissions page |
| Some information is out of date | **FR-02** Shows the "last updated" date of the information it used |
| Replies take 4 days | **NFR-01** Available 24 hours a day; replies within 5 seconds |
| Some questions need a person | **FR-03** When it cannot answer, it says so and gives the admissions office's email and phone number |
| Different programmes have different rules | **FR-04** When the answer depends on the programme and none is named, it asks which programme |

Each requirement links back to a part of the problem. That link is useful: if anyone later asks *"Why does it show a 'last updated' date?"*, the answer is right there.

---

## Step 4 — Find the Requirements Nobody Mentioned

Some of the most important requirements are things **nobody asked for**, because nobody thought of them. The team finds them by asking: **what could go wrong, and who else is affected?**

| Hidden need | Requirement |
|---|---|
| Applicants may type their marks and ask "Will I get in?" | **FR-05** Never promises or predicts admission; explains the eligibility rule and suggests contacting admissions |
| Applicants may share personal details | **NFR-02** Does not ask for or store names, phone numbers or marks |
| Many parents prefer their own language | **NFR-03** Understands questions in English, Hindi and Tamil; replies in the same language |
| Applicants are mostly on phones | **NFR-04** Short replies — under 120 words — that read easily on a small screen |

FR-05 matters most. A confident "Yes, you'll get in!" from an official college assistant is the kind of answer that ends in an angry phone call — or worse.

---

## Step 5 — Write Down the Constraints

**Constraints** are the limits the solution must work within. They are not features — but they shape every decision.

```text
CONSTRAINTS
- Must be live before applications open — 8 weeks from now
- Answers come only from the official admissions page
  (the single page agreed in the last topic)
- Runs within the college's existing website budget
- Follows the college's data privacy policy
```

The second constraint is the most important one for an AI system. It means that if the admissions page is wrong, the assistant will be wrong too. Keeping the page correct becomes part of the project.

---

## A Final Check: Can Every Line Be Traced?

Before sharing, the team checks two things:

**1 — Does every requirement trace back to the problem or a real risk?**
A requirement with no link — like *"tells jokes to keep applicants engaged"* — is a nice idea that does not solve the problem. It goes on a "maybe later" list.

**2 — Does every part of the problem have at least one requirement?**
If "applicants give up after waiting" had no requirement linked to it, that part of the problem would not be solved.

This is the same idea as the traceability matrix from **Deriving Tests from Acceptance Criteria** — just pointing backwards, from requirements to the problem.

---

## Quick Recap

- A problem statement says what is wrong; requirements say what to build
- Climb the translation ladder: problem → goals → scope → requirements → constraints
- Turn "better" into SMART goals, with today's number and a target
- Write what is out of scope as clearly as what is in scope
- Turn each part of the problem into at least one requirement
- Look for hidden requirements by asking what could go wrong and who else is affected
- Check that every requirement traces back to the problem — and every part of the problem has a requirement

> **Interview tip:** If asked how you turn a business problem into requirements, describe the steps: measurable goals first, then clear scope — including what is out of scope — then requirements linked to each part of the problem. Mention finding hidden requirements, such as an admissions assistant that must never promise a place. That shows you think about risk, not just features.

---

## What Is Next

The team now has goals, scope, requirements and constraints. The next topic puts them together into **one complete spec** for the admissions assistant — with acceptance criteria and tests — as a full worked example.
