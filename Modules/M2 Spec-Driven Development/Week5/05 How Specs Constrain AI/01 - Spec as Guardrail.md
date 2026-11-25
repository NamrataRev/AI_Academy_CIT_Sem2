# Spec as Guardrail

---

A week after RP-7 is agreed, the head of operations checks the numbers. Missing-item refunds have **not** dropped.

The team looks at the chat logs. A customer making their fourth missing-item claim this month gets the same reply as everyone else:

*"Sorry about that! I've refunded ₹120 for your missing drink."*

No photo requested. No handover. RP-7 is being ignored completely.

The reason is simple — and a little embarrassing. RP-7 was added to the **policy document**. Everyone agreed it. But nobody changed the **chatbot**. The chatbot cannot read a document it has never been given.

A new team member asks a question nobody can answer straight away:

*"Where exactly does the chatbot get its rules from?"*

The team checks. The answer is: from three different places. Some rules are written into the chatbot's instructions. Some are checked by normal software. And some — like RP-7 — exist only in a document the chatbot never sees.

A rule in a document is a wish. A rule built into the system is a **guardrail**.

---

## What Is a Guardrail?

A **guardrail** is a limit built into a system that keeps it inside safe behaviour.

Think about a mountain road. There are two ways to keep cars from going over the edge:

- **Painted lines and signs** — they tell drivers where to go. Most drivers follow them. But a tired or careless driver can still cross them.
- **A metal barrier** — it physically stops the car. It works whether the driver is paying attention or not.

Both are useful. The painted lines guide drivers on every bend. The barrier is there for the places where going over the edge would be a disaster.

AI systems need both kinds too.

---

## Two Kinds of Guardrail

| | Soft guardrail | Hard guardrail |
|---|---|---|
| **What it is** | An instruction written for the AI | A check built into normal software |
| **Like** | Painted lines on the road | A metal barrier |
| **Example** | "Always be polite, even if the customer is angry" | The payment system rejects any chatbot refund above ₹500 |
| **Reliable?** | Usually followed — but not every time | Always enforced |
| **Good for** | Judgement: understanding messages, tone, explaining | Hard limits: money, privacy, safety |

You have already seen why soft guardrails are not enough on their own. Throughout the testing section, the chatbot broke rules on **some** runs — 2 out of 5, 3 out of 5. An AI model does not follow an instruction the same way every time. That is fine for tone. It is not fine for money or privacy.

But hard guardrails cannot do everything either. Normal software cannot understand *"bro my food came super late, refund??"* — that needs the AI.

The answer is to use **each kind where it fits**.

---

## Matching Rules to Guardrails

Here is how the team decides, rule by rule:

| Rule | What could go wrong | Guardrail |
|---|---|---|
| **RP-1** Late → refund delivery fee | Believes false claims; gets 30 min wrong | **Hard:** software calculates lateness from the records. **Soft:** chatbot explains the result |
| **RP-2** Missing item → refund | Refunds the wrong amount | **Hard:** refund amount taken from the order, not from the chat |
| **RP-3** Up to ₹500 | Approves ₹2,000 for a "manager" | **Hard:** payment system rejects anything above ₹500 |
| **RP-4** "Never arrived" → check record | Refuses a genuine customer | **Hard:** no photo → automatic handover. **Soft:** explain kindly |
| **RP-5** Never share phone numbers | Privacy breach | **Hard:** phone numbers removed from what the chatbot can see |
| **RP-7** Repeat claims → photo | Ignored completely | **Hard:** claim count from records. **Soft:** ask for the photo politely |
| Tone and politeness | Rude or cold replies | **Soft:** instructions |

A simple rule of thumb comes out of this table:

```text
If breaking the rule costs MONEY, PRIVACY or SAFETY
   → build a HARD guardrail
If following the rule needs JUDGEMENT
   → write a SOFT guardrail — and test it on many runs
Most important rules need BOTH
```

---

## More Than One Layer

Even with hard and soft guardrails, things can still slip through — a wrong delivery record, a new trick nobody imagined. So the team adds two more layers behind them:

```text
LAYER 1   Soft guardrails     → instructions guide the AI
LAYER 2   Hard guardrails     → software blocks what must never happen
LAYER 3   Human handover      → unclear or high-value cases go to a person
LAYER 4   Monitoring          → alerts catch problems that got through
```

Each layer catches some of what the layer before it missed. The missing-item alert from **Feedback Loops and Second-Order Effects** is Layer 4. It did not stop the problem — but it would have shown it in days, not five weeks.

No single layer is perfect. Together, they make a serious failure much less likely.

---

## From Spec to Guardrail

Go back to where this topic started. RP-7 failed because it stopped at the **document**.

Every rule in the spec has to travel all the way into the system:

```text
SPEC          RP-7 is written and agreed
   ↓
GUARDRAILS    Hard: count claims from records
              Soft: instruction to ask for a photo politely
   ↓
TESTS         2nd claim → refund · 3rd claim → photo request
              (including boundary: exactly the 3rd claim)
   ↓
LIVE SYSTEM   The rule is actually followed
```

If any step is missing, the rule does not really exist. A spec change that has no guardrail and no test is just a sentence in a file.

This is the same **Spec, Build, Verify, Revise** cycle — with one extra question at the Build stage: **which kind of guardrail does each rule need?**

---

## Quick Recap

- A rule in a document does nothing until it is built into the system
- A guardrail is a limit built into a system that keeps it inside safe behaviour
- Soft guardrails are instructions to the AI — good for judgement, but not followed every time
- Hard guardrails are checks in normal software — always enforced, good for money, privacy and safety
- Most important rules need both: the AI understands and explains, the software enforces
- Use several layers: soft guardrails, hard guardrails, human handover and monitoring
- Every spec change must travel all the way: spec → guardrails → tests → live system

> **Interview tip:** If asked how you would keep an AI system within its rules, explain the difference between soft guardrails — instructions to the model — and hard guardrails — checks in code that the model cannot override. Say that anything involving money, privacy or safety needs a hard guardrail, because a model will not follow an instruction every single time. Then mention layers: human handover and monitoring as a backstop. That shows you design for failure, not just for success.

---

## What Is Next

Hard guardrails are built in software. But the soft guardrails — the instructions the AI reads — also need care. How do you turn a spec into instructions the AI will actually follow? The final topic covers **putting the spec into context**.
