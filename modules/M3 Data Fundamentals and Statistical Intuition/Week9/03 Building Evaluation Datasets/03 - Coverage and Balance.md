# Coverage and Balance

---

The team builds an evaluation set for the **"needs support" AI**: 300 students, each labelled by teachers as **needs support** or **doing fine**.

They run the AI. Result: **95% correct.**

Then a teacher asks three questions:

*"How many of the 300 actually need support?"*
Only **15**. The other 285 are doing fine. An AI that said *"nobody needs support"* — for every single student — would also score **95%**.

*"Are the Data Science students in there? The bus students? Students who joined mid-term?"*
Data Science: **none**. Joined mid-term: **none**.

*"Wait — didn't you use some of these students as examples when you wrote the AI's instructions?"*
Yes. **40 of the 300** were used as examples to show the AI what "needs support" looks like.

The 95% was real arithmetic. But the test set was **unbalanced**, had **gaps**, and had **leaked** into the AI. The score meant almost nothing.

This topic covers all three problems.

---

## Part 1 — Coverage: Is Every Kind of Case Included?

**Coverage** means your evaluation set includes **every kind of case** the AI will face — not just the common ones.

Think of a driving test. If you only ever practise on empty roads in daylight, you haven't covered rain, night driving or busy junctions — even if you've practised a hundred times.

### Make a coverage map

List the different **dimensions** that matter, then check that each one is in the test set:

| Dimension | Values that must be covered | In the test set? |
|---|---|---|
| **Programme** | Arts, Commerce, Science, Data Science | ✗ Data Science missing |
| **Travel** | Hostel, nearby, bus | ✓ |
| **Situation** | Normal, long absence, joined mid-term, changed schedule | ✗ Joined mid-term missing |
| **Comment language** | English, Hindi, Tamil | ✓ |
| **Outcome** | Needs support, doing fine | ✓ — but only 15 "needs support" |

Every ✗ is a part of the real world your score knows **nothing** about.

**Rule:** a test set can only tell you about the cases it contains.

---

## Part 2 — Balance: Are There Enough of Each?

**Balance** is about **how many** of each kind of case are included.

### Why balance matters

In the real college, about 5% of students need support. A random test set reflects that: 15 out of 300. But that means:

- The score is almost entirely about the **285 easy cases**
- The **15 cases that matter most** barely affect it
- An AI that ignores them completely still scores 95%

When one outcome is much rarer than the other, a single overall score can be badly misleading. You'll see exactly why, and how to fix the score itself, in **Classification Metrics**.

### Two ways to fix it

**1 — Add more of the rare cases**
Deliberately include more students who need support — for example, 100 out of 300 — so the AI's performance on them can actually be measured. This is called **oversampling**.

**2 — Report results separately for each group**

```text
Overall:                      95% correct
Students who need support:     3 of 15 found   (20%)   ✗
Students doing fine:         282 of 285 right  (99%)
```

Reported this way, the problem is obvious. The AI finds only **1 in 5** of the students it was built to find.

**Rule:** if you oversample rare cases, always report results **by group** — so the mix in your test set doesn't distort the overall number.

---

## Part 3 — Leakage: Has the Test Set Been Seen Before?

**Data leakage** happens when examples from your test set **get into the AI** — in its instructions, its examples or its training data. The AI then "recognises" those cases instead of genuinely working them out.

Think of an exam where some students have seen the question paper beforehand. Their marks go up — but not because they understand more.

### How it happens

| How | Sunrise College example |
|---|---|
| Test examples used as examples in the AI's instructions | 40 test students shown to the AI as "this is what needs support looks like" |
| Instructions improved again and again by looking at test results | "It got student 1056 wrong — let's add a rule for that" |
| Test data used to train the AI | The same records used for both learning and testing |

The second one is the sneakiest. Every time you tweak the AI to fix a **specific** test failure, you're teaching it the test — not the skill.

### What leakage does to the score

```text
With 40 leaked students:     95% correct
After removing them:         87% correct
```

The 8-point "improvement" was the AI recognising examples it had already seen.

### How to prevent it

```text
1. Split your data FIRST
   Examples for building the AI  |  Test set — locked away

2. Never use test examples in instructions or training

3. Use a separate "practice set" for tweaking
   Fix problems found there — not in the test set

4. Check for overlap before every test run
   Same student, same comment, or near-copies?
```

You'll learn how to keep a test set protected over time in **Golden Datasets** (Week 11).

---

## A Checklist for Any Evaluation Set

| Check | Question |
|---|---|
| **Sampling** | Chosen randomly or stratified — not by convenience? |
| **Size** | Big enough for the precision you need? |
| **Labels** | Clear guidelines, and good agreement? |
| **Coverage** | Every important type of case included? |
| **Balance** | Enough rare cases to measure — and results reported by group? |
| **Leakage** | Kept fully separate from anything used to build the AI? |

This brings together all three topics in this section.

---

## Quick Recap

- Coverage: every kind of case the AI will face should be in the test set — use a coverage map
- A test set can only tell you about the cases it contains
- Balance: when an outcome is rare, a single overall score can be badly misleading
- Fix imbalance by adding more rare cases, and always report results by group
- Leakage: test examples getting into the AI's instructions, tweaks or training — inflating the score
- Prevent leakage by splitting data first, using a separate practice set and checking for overlap

> **Interview tip:** If asked what makes a good evaluation set, mention three things: coverage of every important case type, enough rare cases to measure them with results reported by group, and strict separation from anything used to build the AI. An example like "95% accuracy when only 5% of cases are positive" shows you understand why an overall score can mislead.

---

## What Is Next

You've built a good evaluation set. Now: what exactly should you **measure** when you run the AI on it? The next section, **Measuring AI Output Quality**, starts with **classification metrics** — and explains properly why 95% accuracy can mean the AI is failing.
