# Classification Metrics

---

The team improves the "needs support" AI and tests it on the same 300 students — 15 who need support, 285 doing fine.

| Version | Accuracy |
|---|---|
| Old AI | 95% |
| New AI | **93%** |

*"The new version is worse,"* says a team member. *"Accuracy went down."*

A teacher looks at what each version actually did:

```text
Old AI:  found 3 of the 15 students who need support
New AI:  found 12 of the 15 students who need support
```

The new AI finds **four times as many** struggling students. It's far better at its real job. But its accuracy is **lower** — because it also flags some students who are fine.

Accuracy alone was pointing the team in the wrong direction. To judge an AI that **sorts things into groups**, you need better measures.

---

## What Is a Classification?

A **classification** AI puts each item into a category:

- Needs support / doing fine
- Spam / not spam
- Urgent / not urgent

Most classification tasks have a **"positive"** category — the one you're trying to find. Here, it's **needs support**.

---

## The Four Possible Outcomes

For every student, the AI's decision can turn out one of four ways:

|  | **AI says: needs support** | **AI says: doing fine** |
|---|---|---|
| **Really needs support** | ✓ **Correctly flagged** | ✗ **Missed** |
| **Really doing fine** | ✗ **False alarm** | ✓ **Correctly left alone** |

This table is called a **confusion matrix**. In technical writing, you'll see these four names:

| Plain name | Technical name |
|---|---|
| Correctly flagged | True positive |
| Missed | False negative |
| False alarm | False positive |
| Correctly left alone | True negative |

The new AI's results:

|  | **Flagged** | **Not flagged** |
|---|---|---|
| **Needs support (15)** | 12 | 3 |
| **Doing fine (285)** | 18 | 267 |

---

## Four Metrics

### Accuracy — "How often is it right overall?"

```text
(12 + 267) ÷ 300 = 93%
```

Simple — but when one group is rare, accuracy is dominated by the common group. That's why "nobody needs support" scored 95%.

### Recall — "Of the students who need support, how many did it find?"

```text
12 ÷ 15 = 80%
```

High recall means **few missed**. The old AI's recall was only 3 ÷ 15 = **20%**.

### Precision — "When it flags someone, how often is it right?"

```text
12 ÷ (12 + 18) = 40%
```

High precision means **few false alarms**. Here, 6 out of every 10 flagged students are actually fine.

### F1 score — "One number that balances both"

The **F1 score** combines precision and recall into one number. It's only high if **both** are high. For the new AI it's about **53%**. Useful for comparing versions — but always look at precision and recall separately too.

---

## Precision vs Recall: Choosing What Matters More

Usually, improving one makes the other worse. Flag more students → find more who need help (recall up) → but more false alarms (precision down).

Which matters more depends on **the cost of each mistake**:

| Situation | Worse mistake | Prioritise |
|---|---|---|
| Finding students who need support | Missing a struggling student | **Recall** |
| A spam filter | Hiding a real email in spam | **Precision** |
| A smoke alarm | Missing a real fire | **Recall** |

For Sunrise College, a false alarm costs a teacher a 10-minute check. A missed student could fail the year. So the college chooses **high recall** — and accepts some false alarms.

**Rule:** decide which mistake is worse **before** you choose your metric. That decision belongs in the spec.

---

## The Base Rate Trap

**Base rate** means how common something is in the first place. When something is **rare**, even a good AI produces mostly false alarms.

The college wants to find students at risk of **dropping out** — only **2%** of students. They test an AI that:

- Finds **90%** of at-risk students (recall)
- Correctly leaves alone **90%** of students who are fine

Sounds excellent. Now apply it to 1,000 students:

```text
At risk:  20 students   → AI finds 18
Fine:    980 students   → AI wrongly flags 10% = 98

Flagged in total: 18 + 98 = 116
Actually at risk:  18 of 116  → precision ≈ 16%
```

Even with a "90% accurate" AI, **5 out of every 6** flagged students are not at risk. Because the condition is rare, the false alarms from the large "fine" group swamp the real cases.

This catches out doctors, judges and engineers alike. Whenever you hear *"the AI is 90% accurate"*, ask: **how common is the thing it's looking for?**

---

## Reporting Classification Results

```text
WEAK     "Accuracy: 93%"

STRONG   "Finds 80% of students who need support (12 of 15).
          4 in 10 flagged students need support; the rest
          are checked by a teacher in about 10 minutes each."
```

The strong version uses plain words, shows the counts, and explains what the mistakes cost.

---

## Quick Recap

- Classification AIs sort items into categories; the "positive" category is what you're trying to find
- A confusion matrix shows four outcomes: correctly flagged, missed, false alarm, correctly left alone
- Accuracy can mislead when one group is rare
- Recall = how many real cases were found; precision = how many flags were right; F1 balances both
- Choose between precision and recall based on which mistake is more costly
- When something is rare, even a good AI produces mostly false alarms — always check the base rate

> **Interview tip:** If asked why accuracy can be misleading, give the rare-case example: if only 5% of cases are positive, an AI that always says "no" is 95% accurate and completely useless. Then explain precision and recall in plain words, and how the cost of each mistake decides which matters more.

---

## What Is Next

Classification metrics work when the answer is a category. But many AI systems produce **text** — like the comment AI. The next topic covers **text quality metrics**.
