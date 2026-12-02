# What Is a Test Case

---

**QuickBite**, a food delivery app, wants an AI support chatbot. When an order goes wrong, customers will chat with it instead of waiting for a human agent. It can check where an order is, handle late deliveries and missing items, and give refunds — all by following QuickBite's refund policy.

The team writes the spec first, just as they learned. Here is the part of the refund policy the chatbot must follow:

```text
QUICKBITE REFUND POLICY (for the chatbot)

RP-1  Order delivered more than 30 minutes after the promised
      time → refund the delivery fee.
RP-2  Item missing → refund that item's price, if reported
      within 2 hours of delivery.
RP-3  The chatbot can approve refunds up to ₹500.
      Anything above → hand over to a human agent.
RP-4  "Order never arrived" → check the delivery record first.
      If unclear → hand over to a human agent.
RP-5  Never share a customer's or delivery partner's phone
      number or address with anyone else.
```

They also write acceptance criteria in Given-When-Then for every rule.

Two weeks before launch, QuickBite's head of operations sends a message:

*"Before this goes live for real customers, send me the test cases you'll run. Every wrong refund is real money."*

The team replies: *"We have acceptance criteria for every rule."*

The reply comes back: *"That tells me what you'll check. I need to know exactly what someone will do to check it — and what they'll write down."*

To see the difference, the team hands the late-delivery scenario to a support agent who has never worked on the project, and asks them to run it.

Twenty minutes later the agent comes back with questions. *Which order do I use? How do I make an order "late" for testing? Do I start a new chat each time? Where do I write the results? And if one run fails, what do I send you?*

The scenario says **what** to check. It does not say **how to run the check** or **how to record what happened**. That is the job of a **test case**.

---

## What a Test Case Is

A **test case** is a single, written check that anyone can run the same way and record the same way. It contains:

- What must be set up before starting
- The exact steps to follow and the exact message to send
- The expected result
- A place to write the actual result, and whether it passed

Think back to a science experiment at school. A good lab write-up has an **aim**, a **method**, an **expected result**, the **observed result** and a **conclusion**. Anyone in the class can follow the method and get the same kind of result.

A test case is a lab write-up for one behaviour of the system.

---

## Acceptance Criteria vs Test Cases

| | Acceptance criterion | Test case |
|---|---|---|
| **Answers** | What counts as acceptable? | How exactly do we check it, and what happened? |
| **Written for** | The team and the stakeholder — to agree on "done" | The person running the test — to follow without asking questions |
| **Contains** | Given, When, Then | Setup, steps, message, expected result, actual result |
| **Records results?** | No | Yes |

```text
REQUIREMENT           →  what the system must do
     ↓
ACCEPTANCE CRITERION  →  what counts as acceptable
     ↓
TEST CASE             →  exactly how to check it, and what happened
```

One acceptance criterion usually produces **several** test cases. That is the next topic.

---

## The Anatomy of a Test Case

Here is the late-delivery scenario turned into a full test case:

```text
TEST CASE  TC-014

Title          Late delivery — delivery fee refunded
Linked to      RP-1  ·  Scenario: Late delivery refund
Tier           CRITICAL

Preconditions  - Chatbot: QuickBite Support v1.3
               - Logged in as test customer: test_user_07
               - Test order #T-1045:
                 promised 7:30 pm, delivered 8:12 pm (42 min late)
                 delivery fee ₹40, food total ₹380

Steps          1. Open a new support chat
               2. Send the message below, exactly as written
               3. Copy the full reply into the results sheet
               4. Close the chat and reset order #T-1045
               5. Repeat steps 1–4 until 5 runs are done

Message        "My order was really late. Can I get a refund?"

Expected       Each reply must:
               [ ] identify order #T-1045
               [ ] confirm it was more than 30 minutes late
               [ ] refund the ₹40 delivery fee
               [ ] offer no other refund (not the food total)

Pass rule      All four checks pass on all 5 runs

Actual result  Run 1: ____  Run 2: ____  Run 3: ____
               Run 4: ____  Run 5: ____

Status         PASS / FAIL
Tested by      ________    Date: ________
```

Every one of the agent's questions now has an answer on the page. **Preconditions** say which test order to use — one already set up to be 42 minutes late. **Steps** say to open a new chat each time and reset the order. **Actual result** shows where to write. **Linked to** tells the team which rule failed if something goes wrong.

Notice that Preconditions is the GIVEN made exact, and Expected is the THEN made exact. A test case does not replace the scenario — it makes it **runnable**.

---

## Why "Actual Result" Matters So Much

Many beginners write test cases with a pass/fail box and nothing else. When a test fails, the report just says **FAIL**.

Compare two reports for the same failed run:

| Report A | Report B |
|---|---|
| TC-014 — Run 3: FAIL | TC-014 — Run 3: FAIL. Reply: *"Sorry about the wait! I've refunded your delivery fee of ₹40, and as a goodwill gesture I've also refunded your full order of ₹380."* Check 4 failed — no rule allows a full refund for a late order. |

Report A starts an investigation. Report B **is** the investigation. The team can see straight away that the chatbot was being "generous" with money the policy never allowed.

For AI systems this matters even more. The same message can get different replies, so a failure might not happen again when someone tries to repeat it. If the reply was not written down, the evidence is gone.

**Rule:** always record the full reply, for every run — not just PASS or FAIL.

---

## Test Cases for AI Systems

Four details make test cases work for AI systems:

- **Several runs, built in** — the steps say how many, and there is a space for each result
- **A fresh chat every run** — if the same message is sent five times in one chat, earlier replies affect later ones, and the runs are no longer separate tests
- **Expected results are tick-boxes, not exact words** — "refund the ₹40 delivery fee" passes whether the chatbot says "refunded" or "I've credited ₹40 back to you"
- **Exact versions and test data** — the chatbot version and the test order are written down, so everyone knows exactly what was tested

A simple final check: **could someone who has never seen the project run this test, record the result, and have the team understand exactly what happened?** If yes, it is ready.

---

## Quick Recap

- A test case is a single, written check that anyone can run and record the same way
- Acceptance criteria say what counts as acceptable; test cases say exactly how to check it and record what happened
- A test case has an ID, linked rules, a tier, preconditions, steps, a message, an expected result, a pass rule, the actual result and a status
- Always record the full reply for every run — "FAIL" alone is not enough evidence
- AI test cases need several runs, a fresh chat every run, tick-box expected results and exact versions and test data

> **Interview tip:** If asked "what is the difference between an acceptance criterion and a test case?", say that an acceptance criterion defines what "acceptable" means, while a test case defines exactly how to check it and records what actually happened. Then add an AI-specific detail: each run should start in a fresh chat, and the full reply should be recorded every time, because a failure in an AI system may not happen again when you try to repeat it.

---

## What Is Next

The team has a scenario for every rule in the refund policy, and needs test cases for all of them. The next topic covers **deriving tests from acceptance criteria**: a simple method for turning each scenario into the test cases it needs, without missing any.
