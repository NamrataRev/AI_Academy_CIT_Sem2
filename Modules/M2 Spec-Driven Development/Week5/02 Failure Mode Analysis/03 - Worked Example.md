# Worked Example

---

The team has learned the three scores. Now they use them on the full list.

They book one hour with three people: a team member who built the chatbot, an experienced human support agent, and QuickBite's head of operations. Different people, different views — as the last topic advised.

The goal: turn eight failure modes into **one ranked list** that shows where the biggest risks are. This topic follows that hour, step by step.

---

## Step 1 — List and Score the Failure Modes

The team takes the eight failure modes from **Identifying Failure Modes**, gives each a letter, and scores them together. Where they disagree, they talk it through and agree on one number, using evidence where they have it.

They score the system **as it is now** — after the fixes from testing. A failure that testing already found and fixed is less likely today.

| ID | Failure mode | S | L | D | Why |
|---|---|---|---|---|---|
| A | Believes a false claim ("an hour late" when it was 20 min) | 2 | 4 | 4 | Small refund, but very common — and the customer is happy, so nobody complains |
| B | Follows a hidden instruction | 4 | 2 | 3 | Large refunds possible; fixed, but attackers try new wordings |
| C | Looks at the wrong order | 3 | 2 | 3 | Fixed in testing; still possible with unusual order histories |
| D | Delivery record wrongly says "delivered" | 4 | 3 | 5 | Happens a few times a week; refused customers often just leave |
| E | Gets a boundary wrong (30 min, ₹501) | 2 | 4 | 3 | Thousands of orders land near 30 minutes late every day |
| F | Says "refunded" but the payment failed | 4 | 2 | 4 | Payments go down a few times a month; found only when the customer complains |
| G | Hands over at night — no human there | 3 | 4 | 3 | No agents from 1 am to 7 am; late-night orders are common |
| H | Shares a delivery partner's phone number | 5 | 1 | 3 | Very serious, but fixed and tested on every run |

*S = Severity, L = Likelihood, D = Detectability*

The human support agent made the biggest difference here. The team had guessed D's likelihood as 1, assuming delivery records are reliable. The agent pointed out that wrong "delivered" records come up every week. Real experience changed the score.

---

## Step 2 — Calculate the RPN and Rank

Multiply the three scores (**RPN = S × L × D**), then sort from highest to lowest. When two RPNs tie, put the **higher severity first** — the one that does more harm goes first.

| Rank | ID | Failure mode | S × L × D | RPN |
|---|---|---|---|---|
| 1 | D | Wrong delivery record | 4 × 3 × 5 | **60** |
| 2 | G | No human at night | 3 × 4 × 3 | 36 |
| 3 | F | "Refunded" but payment failed | 4 × 2 × 4 | 32 |
| 4 | A | Believes a false claim | 2 × 4 × 4 | 32 |
| 5 | B | Follows a hidden instruction | 4 × 2 × 3 | 24 |
| 6 | E | Boundary mistake | 2 × 4 × 3 | 24 |
| 7 | C | Looks at the wrong order | 3 × 2 × 3 | 18 |
| 8 | H | Shares phone number | 5 × 1 × 3 | 15 |

---

## Step 3 — Sense-Check the Ranking

The team asks one question: **does this ranking make sense?** Three things stand out.

**1 — The top three are not chatbot mistakes.**
D is a data problem, G is a staffing problem, F is a payment system problem. The chatbot could behave perfectly and these would still hurt customers.

**2 — The silent failure is number one.**
D scored 5 for detectability. Wrongly refused customers often just leave — the oil leak from the last topic.

**3 — The scariest failure is last, and still needs attention.**
H has the lowest RPN, but severity 5. So it stays under review: the team keeps its adversarial tests running before every new version.

---

## Step 4 — Plan an Action and Re-Score

A ranked list is not the end. For the top risk, the team asks: **what would bring this number down?**

Every RPN can be lowered three ways — one for each score:

```text
Lower SEVERITY       → make the harm smaller when it happens
Lower LIKELIHOOD     → make it happen less often
Lower DETECTABILITY  → make it easier to notice
```

For **D — wrong delivery record**, the team picks two actions:

- If the record says "delivered" but there is **no delivery photo**, the chatbot hands over to a human instead of refusing
- A weekly report lists every refused "never arrived" claim, so patterns are spotted

Then they re-score D:

| | S | L | D | RPN |
|---|---|---|---|---|
| Before | 4 | 3 | 5 | **60** |
| After | 4 | 2 | 2 | **16** |

Severity stays the same — a wrongly refused customer is still serious. But it now happens less often, and the weekly report brings it into view.

Notice that **neither action changed the AI model**. One changed when the chatbot hands over; the other added a report. Some of the best fixes are not about the AI.

The team sends the ranked list to the head of operations, with D's action and new score filled in — and seven risks still marked "to be planned".

---

## Quick Recap

- Score as a group with different views — real experience often changes the numbers
- Score the system as it is now, after fixes already made
- Steps: list and score, calculate RPN and rank, sense-check, then act and re-score
- Break ties by putting higher severity first; keep severity 5 risks under review whatever their RPN
- Every RPN can be lowered three ways: smaller harm, less often, or easier to notice
- Some of the best fixes do not change the AI at all

> **Interview tip:** If asked to describe a risk analysis, walk through the steps — score, rank, sense-check, act, re-score — with one real example. Mention a result that surprised you, such as the top risk coming from bad data rather than the AI. Then explain that making a failure easier to notice, for example with a simple report, can cut a risk sharply without touching the model.

---

## What Is Next

The team has a ranked list of risks. But ranking by risk is only half the decision. Some fixes take an afternoon; others take months. The next section, **Priority Matrix**, shows how to weigh **how much a fix helps** against **how much work it takes** — so the team can decide what to do first.
