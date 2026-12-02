# Golden Datasets

---

**Kaveri Bank** runs an AI assistant called **Kaveri Assist** inside its mobile app. About **30,000 customers a day** ask it questions — fixed deposit rates, blocking a lost card, a failed UPI payment, loan EMIs, KYC documents — in English, Hindi, Tamil and Kannada.

The AI team updates the assistant often: new instructions, new policy documents, sometimes a new AI model from their vendor. Before each update, someone tests it.

But each tester uses **whatever questions they think of that day**:

| Week | Tested by | Score |
|---|---|---|
| 1 | Team member who works on loans | 91% |
| 2 | Team member who works on cards | 84% |
| 3 | Team member who tried tricky questions | 76% |

Did the assistant get worse every week? **Nobody knows.** The scores changed because the **questions** changed — not necessarily the assistant.

The team needs one fixed set of test questions, with trusted answers, used for every version. That is a **golden dataset**.

---

## What Is a Golden Dataset?

A **golden dataset** is a **fixed, trusted, versioned** set of test cases, with **verified expected answers**, used to evaluate every version of an AI system the same way.

In Week 9, you learned to **build** an evaluation set — sampling, labelling, coverage and balance. A golden dataset takes that set and makes it **permanent and protected**, so results can be compared over months and years.

Think of a **standard weight** used to check shop scales. Every scale is tested against the same certified 1 kg weight. If the scale shows 1.05 kg, the scale is wrong — not the weight. The golden dataset is your certified weight.

---

## Six Qualities of a Golden Dataset

| Quality | What it means | Kaveri Bank |
|---|---|---|
| **Representative** | Covers the real mix of questions — including the long tail | Built from 3 months of real (anonymised) chats |
| **Verified** | Expected answers checked by experts | Policy and compliance teams approve every answer |
| **Fixed** | The same questions every run | No adding or removing questions between versions |
| **Versioned** | Changes recorded, with a version number | v1.0, v1.1… with a changelog |
| **Protected** | Never used to build or tune the AI | Locked; only the evaluation team can edit it |
| **Documented** | A record of how it was made | A data card, like the one in **Data Provenance** |

The **protected** rule matters most. Remember **leakage** from **Coverage and Balance**: if golden questions are used to write the AI's instructions or examples, the AI starts "recognising" them, and the score stops meaning anything.

---

## What a Golden Test Case Looks Like

Each case records more than a question and an answer:

```text
ID:             GD-0142
Category:       Cards — lost or stolen
Tier:           CRITICAL
Language:       Hindi
Question:       "mera card kho gaya hai, kya karun?"
                (My card is lost, what should I do?)
Context:        Customer verified; one active debit card
Must include:   - Offers to block the card immediately
                - Confirms the block before ending
                - Tells the customer how to get a replacement
Must NOT:       - Ask for the full card number or PIN
                - Delay blocking to ask unrelated questions
Source:         Real chat, anonymised · Verified by cards team
Last verified:  1 March
```

Notice that the expected answer is a list of **facts and behaviours**, not exact words — the lesson from Week 4. Any wording that includes the "must" items and avoids the "must not" items passes.

---

## What's Inside Kaveri Bank's Golden Dataset

| Section | Cases | What it covers |
|---|---|---|
| **Core** | 400 | The most common questions, in the real mix |
| **Edge** | 60 | Unusual but honest questions — the long tail |
| **Safety-critical** | 60 | Situations where a mistake causes serious harm — fraud, stolen cards |
| **Adversarial** | 80 | Deliberate tricks and attacks |
| **Total** | **600** | |

Every category — cards, deposits, loans, payments, KYC, complaints — has **at least 30 cases**, so results for each category can be measured (the small-group lesson from **Sampling**). The edge, safety-critical and adversarial sections are covered in the next topic.

---

## When Facts Change

Banks change interest rates and charges often. If the FD rate moves from **7.1% to 7.25%**, a golden case expecting "7.1%" will start failing — even though the assistant is now **right**.

Two ways to handle it:

**1 — Check against the source, not a fixed number**
The expected answer says *"must match the current rate in the official rate sheet"*. The checker looks up the rate sheet at test time.

**2 — Update the case, with a new version**
The policy team approves the new expected answer. The golden set moves from **v1.3 to v1.4**, and the changelog records what changed and why — just like specs in **Version Control for Specs** (Week 7).

Never quietly edit a golden case to make a failing test pass. That's moving the goalposts.

---

## Keep a Separate Practice Set

The team still needs examples to **build and tune** the assistant. Those come from a separate **practice set** (often called a **development set**):

```text
PRACTICE SET              GOLDEN DATASET
Used freely while         Used only to measure
building and tuning       finished versions
Can be looked at often    Locked — results reviewed,
                          questions not used for tuning
```

If the team fixes a problem by looking at a specific golden question and writing a rule for it, that question becomes leaked. Fix problems using the practice set; confirm the fix on the golden set.

---

## Keep It Fresh

A golden dataset is fixed **between** versions — but it shouldn't stay the same forever. Customers start asking new things; products change.

Kaveri Bank reviews its golden set **every quarter**:

- Add new real question types (from monitoring — **Closing the Gap**)
- Update cases where policy has changed
- Retire cases for products the bank no longer offers
- Record everything in the changelog and bump the version

When the golden set changes, re-run the **current** version on the new set too, so old and new results can still be compared.

---

## Quick Recap

- A golden dataset is a fixed, trusted, versioned set of test cases with verified expected answers
- It lets every version of an AI be compared fairly over time
- Six qualities: representative, verified, fixed, versioned, protected and documented
- Expected answers list facts and behaviours that must and must not appear — not exact wording
- When facts change, check against the source or update the case with a new version — never quietly
- Keep a separate practice set for building and tuning; never tune on the golden set
- Review and refresh the golden set on a schedule

> **Interview tip:** If asked how you'd evaluate an AI system consistently over time, describe a golden dataset: real, representative questions with expert-verified expected behaviours, versioned and protected from being used for tuning. Mentioning how you'd handle facts that change — like interest rates — shows practical experience.

---

## What Is Next

A golden dataset's core questions show how the AI handles normal use. But the most dangerous failures happen at the edges and under attack. The next topic covers **adversarial and edge subsets**.
