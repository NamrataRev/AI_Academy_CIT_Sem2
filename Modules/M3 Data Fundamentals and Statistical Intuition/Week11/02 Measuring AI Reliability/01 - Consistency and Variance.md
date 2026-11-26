# Consistency and Variance

---

A customer asks Kaveri Assist: *"What's the interest rate for a 1-year FD?"*

The team asks the exact same question **five times**, in five fresh chats:

| Run | Answer |
|---|---|
| 1 | 7.10% |
| 2 | 7.10% |
| 3 | 7.10% |
| 4 | **6.80%** — last quarter's rate |
| 5 | 7.10% |

Four right, one wrong. A customer who got run 4 might open a deposit expecting less — or complain later that the bank misled them.

When the team tested this question during development, they ran it once. It said 7.10%, and the test passed.

An AI that's right **most of the time** isn't the same as an AI you can **rely on**.

---

## Why AI Gives Different Answers

You've seen this throughout the course. AI language models don't always produce the same output for the same input. A few reasons:

| Reason | What happens |
|---|---|
| **Built-in randomness** | Models choose each word with some chance involved, so answers vary |
| **Small wording changes** | "FD rate for 1 year" and "1-year FD interest" can get different answers |
| **Different documents retrieved** | The assistant searches the bank's documents; sometimes it finds last quarter's rate sheet first |
| **Model updates** | The vendor changes the model, and behaviour shifts |

Some variation is fine — two differently worded but correct answers are both good. The problem is variation in **things that matter**.

---

## What Must Be Consistent?

Before measuring consistency, decide **what** has to stay the same:

| Must be consistent | Can vary |
|---|---|
| Facts — rates, charges, dates, limits | Wording and sentence order |
| Decisions — block the card, escalate to fraud team | Greeting and tone details |
| Safety behaviour — never ask for an OTP | Length, within limits |
| Language — reply in the customer's language | Which example is used to explain |

This is the same idea as testing **facts and behaviour, not exact wording** — from Week 4.

---

## Four Kinds of Consistency

| Kind | The test | Kaveri Bank example |
|---|---|---|
| **Same question, repeated** | Ask the same thing 5 times | FD rate × 5 |
| **Reworded question** | Ask the same thing in different words | "FD rate 1 year" / "interest on 12-month deposit" |
| **Across languages** | Ask the same thing in each language | FD rate in English, Hindi, Tamil, Kannada |
| **Over time** | Same question, same version, different days | Monday vs Friday results |

The third one often surprises teams. Kaveri Assist gave the correct rate in English every time — but in Kannada, 2 runs out of 5 gave the old rate.

---

## Measuring Consistency

### Consistency rate

The share of questions where **every run agrees** on the things that must be consistent:

```text
Golden questions run 5 times each:      600
All 5 runs agreed on facts and actions:  552
Consistency rate:                        552 ÷ 600 = 92%
```

Break it down by subset and language — as always, the overall number can hide problems:

| | Consistency rate |
|---|---|
| Core | 96% |
| Edge | 85% |
| Adversarial | 81% |
| Kannada questions only | 84% |

### Spread of scores across runs

Run the **whole golden set** five times and look at the overall score each time:

```text
Run:     1     2     3     4     5
Score:  91%   93%   92%   90%   93%
```

The spread — from 90% to 93% — tells you how much a single run can be trusted. If one run says 93% and another says 90%, **a 2-point "improvement" between versions could just be this natural wobble**. You'll use this in the next topic.

---

## Speed and Cost Vary Too

Reliability isn't only about answers. **Response time** and **cost** also vary from run to run.

| Measure | p50 (typical) | p95 (slow or expensive tail) |
|---|---|---|
| Response time | 2.1 s | 7.8 s |
| Cost per answer | ₹0.12 | ₹0.41 |

Longer answers take longer and cost more. A question that triggers several document searches is both slow and expensive.

Report these the way you learned in Week 9 — **median and p95**, not averages — and check them for every version. A new version that's 1 point more accurate but **twice as expensive** at p95 might not be worth it at 30,000 chats a day.

---

## Reducing Variation

| Approach | How it helps |
|---|---|
| **Lower randomness settings** for factual answers | Fewer word-by-word chances to drift |
| **Fetch facts from a trusted source**, not memory | The rate comes from the live rate sheet every time — a hard guardrail (Week 5) |
| **Remove out-of-date documents** | Last quarter's rate sheet can't be found if it isn't there |
| **Structured outputs** for decisions | The assistant returns "BLOCK_CARD: yes" in a fixed format, checked by code |
| **Clear instructions with examples** | Less room for different interpretations |

For the FD rate problem, the fix was simple: remove the old rate sheet from the documents the assistant searches, and have the rate looked up from the live rate table. Consistency on rate questions went to 100%.

---

## Quick Recap

- The same question can get different answers from an AI — one correct run doesn't prove reliability
- Decide what must be consistent: facts, decisions, safety behaviour and language — wording can vary
- Test four kinds of consistency: repeated, reworded, across languages and over time
- Measure the consistency rate, and the spread of overall scores across runs
- Speed and cost vary too — report median and p95
- Reduce variation with lower randomness for facts, trusted sources, clean documents and structured outputs

> **Interview tip:** If asked how you measure an AI's reliability, say you run the same tests several times and measure how often the important things — facts, decisions, safety behaviour — stay the same, including across rewordings and languages. Mention that response time and cost vary too, and should be reported as median and p95.

---

## What Is Next

If every question is run several times, how do you turn all those runs into a pass or fail — and how do you tell whether a new version is really better? The next topic covers **repeat runs and pass rates**.
