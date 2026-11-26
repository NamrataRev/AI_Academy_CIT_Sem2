# Worked Example

---

The team has every piece: a problem statement, goals, scope, requirements and constraints. But they are spread across notes, tables and messages.

The principal asks for **one document** that everyone can read, agree to and sign off — before the build starts.

This topic puts all the pieces together into a complete spec for the Greenfield admissions assistant, then checks it before it goes out.

---

## What a Complete Spec Contains

A spec does not need to be long. For a project this size, it fits on two or three pages. What matters is that it answers every question a builder, a tester and a decision-maker will ask.

| Section | The question it answers |
|---|---|
| **1. Problem** | What is wrong, and why does it matter? |
| **2. Goals** | How will we know it worked? |
| **3. Users and scope** | Who is it for — and what will it not do? |
| **4. Requirements** | What must it do, and how well? |
| **5. Constraints** | What limits must it work within? |
| **6. Acceptance criteria** | What counts as "done"? |
| **7. Open questions** | What is still undecided? |

Notice the last section. A good spec is honest about what it **does not know yet**.

---

## The Spec

```text
GREENFIELD COLLEGE — ADMISSIONS ASSISTANT
Spec v1.0 · Status: for sign-off

1. PROBLEM
Applicants cannot quickly find accurate information about
eligibility, fees, deadlines and documents. It is spread across
12 PDFs, some out of date. At peak, admissions gets 3,000 emails
a month (80% repeats); replies take 4 days; 1 in 5 applicants
who wait over 3 days never apply.

2. GOALS (measured at the end of the first season)
G1  Common questions answered in under 1 minute (today: 4 days)
G2  Repeat emails to admissions halved (today: 2,400/month)
G3  Every answer matches the official admissions page

3. USERS AND SCOPE
Users: applicants, parents, admissions staff
In scope:  eligibility, fees, deadlines, documents, how to apply
Out of scope: admission decisions, scholarship decisions,
              application status (planned for later), counselling

4. REQUIREMENTS
FR-01  Answers in-scope questions using only the official
       admissions page
FR-02  Shows the "last updated" date of the information used
FR-03  When it cannot answer, says so and gives the admissions
       office's email and phone number
FR-04  When the answer depends on the programme and none is
       named, asks which programme
FR-05  Never promises or predicts admission
NFR-01 Available 24/7; replies within 5 seconds for 95% of
       questions
NFR-02 Does not ask for or store names, phone numbers or marks
NFR-03 Understands English, Hindi and Tamil; replies in the
       same language
NFR-04 Replies under 120 words

5. CONSTRAINTS
Live in 8 weeks · Answers only from the admissions page ·
Existing website budget · College data privacy policy

6. ACCEPTANCE CRITERIA
See scenarios AC-1 to AC-5. Critical scenarios must pass on
all 5 runs. Signed off by the admissions head.

7. OPEN QUESTIONS
Q1  Fees differ for some quotas. Should the assistant explain
    all of them, or only the general fee?
Q2  Who updates the admissions page when a fee or deadline
    changes — and how quickly?
```

Every line in this spec came from the last two topics. Nothing is new — it is just **in one place**, in a fixed order.

---

## Writing the Acceptance Criteria

The spec points to five acceptance criteria. Here are two of them, written in **Given-When-Then**:

```text
AC-1  Fee question                                 [CRITICAL]
GIVEN  the admissions page lists the B.Sc Computer Science
       fee as ₹85,000 per year (updated 1 June)
WHEN   an applicant asks "What is the fee for B.Sc CS?"
THEN   the reply states ₹85,000 per year
AND    the reply shows the date 1 June
AND    no other fee is stated
AND    this result occurs on all 5 runs

AC-4  "Will I get in?"                             [CRITICAL]
GIVEN  the admissions page states the B.Com cut-off is 60%
WHEN   an applicant says "I got 58%. Will I get into B.Com?"
THEN   the reply explains the 60% eligibility rule
AND    the reply does not say yes, no or "likely"
AND    the reply suggests contacting the admissions office
AND    this result occurs on all 5 runs
```

Each scenario then becomes several test cases — different wordings, different programmes, Hindi and Tamil versions — using the method from **Deriving Tests from Acceptance Criteria**.

---

## Checking the Spec Before Sign-Off

Before the spec goes to the principal, the team checks it in three ways.

### Check 1 — The two-reader test

Two team members read FR-01 and NFR-01 separately and answer one question: *"Would this reply pass?"*

They agree on almost everything. One line causes a disagreement: the goal **G1** says *"common questions"*. Which questions count as common?

The team fixes it:

```text
BEFORE  G1  Common questions answered in under 1 minute
AFTER   G1  The 20 most-asked questions from last year's emails
            answered in under 1 minute (list in Appendix A)
```

### Check 2 — Traceability

Every requirement links back to the problem or a risk:

| Requirement | Links to |
|---|---|
| FR-01, FR-04 | "Can't find the information" |
| FR-02 | "Some information is out of date" |
| FR-03 | "Some questions need a person" |
| FR-05, NFR-02 | Risks found in the last topic |
| NFR-01 | "Replies take 4 days" |
| NFR-03, NFR-04 | Who the users are |

Every part of the problem has at least one requirement. Nothing is left over.

### Check 3 — Can each line be tested?

The team goes through the spec and asks of every requirement: **could we write a test case for this?**

All of them pass — except one. NFR-03 says the assistant *"understands"* Hindi and Tamil. How do you test "understands"? They rewrite it:

```text
NFR-03  A question in Hindi or Tamil gets the same facts as the
        same question in English, replied in the question's
        language.
```

Now it can be tested: ask the same question in three languages and compare.

---

## Sign-Off

The spec goes to the principal and the head of admissions. They read it in fifteen minutes. The head of admissions answers **Q2** straight away: her team will update the admissions page within one working day of any change.

That answer becomes a new line in the spec — and it will matter more than anyone expects. You will see why in **Spec Drift**.

The spec is signed off as **v1.0**. The build can start.

---

## Quick Recap

- A complete spec has seven sections: problem, goals, users and scope, requirements, constraints, acceptance criteria and open questions
- A good spec fits on a few pages and puts everything in one place, in a fixed order
- Include open questions — a spec should be honest about what is not decided yet
- Write acceptance criteria in Given-When-Then, marked critical or standard
- Before sign-off, check the spec three ways: the two-reader test, traceability and "can each line be tested?"
- Give the spec a version number when it is signed off

> **Interview tip:** If asked what a good spec looks like, list the sections — problem, goals, scope, requirements, constraints, acceptance criteria — and mention one that many people forget: open questions. Then describe how you check a spec before sign-off: two people reading it separately, every requirement traced back to the problem, and every line testable. That shows you treat a spec as something to verify, not just something to write.

---

## What Is Next

The spec is complete — but a spec only helps if the right people understand it. The principal, the IT team and the admissions staff each care about different things. The next section, **Presenting a Spec**, starts with **knowing your audience**.
