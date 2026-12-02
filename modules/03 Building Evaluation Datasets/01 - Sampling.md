# Sampling

---

The report-comment AI has written **40,000 comments** this term. The principal wants to know: *"How many of its comments are actually good?"*

Nobody can read 40,000 comments. So a teacher reads **20** of them. 18 are good.

*"90% good!"* says the team.

A week later, a different teacher reads another 20. Only 15 are good — **75%**.

Which is right? Neither, really. Twenty comments is too few to say much. And when the team checks, the first teacher had picked 20 comments **from her own class** — all from one section, all for students with normal situations. None from the long tail.

To evaluate an AI, you almost always check a **sample** instead of everything. Done well, a sample tells you about the whole. Done badly, it tells you almost nothing — while looking confident.

---

## What Is Sampling?

**Sampling** means checking a small part of something to learn about the whole.

Think of tasting a big pot of curry. You don't eat the whole pot to check the salt — one spoonful is enough. But only if you **stir it first**. If you taste from the top without stirring, you might only taste the oil.

A good sample is a well-stirred spoonful: **it represents the whole pot.**

---

## How to Choose a Sample

### Random sampling — "stir the pot"

Pick items **completely at random**, so every item has the same chance of being chosen.

This avoids the first teacher's mistake. Choosing from your own class, or the first 20 on the list, or the ones that are easiest to check, all give a sample that doesn't represent the whole.

### Stratified sampling — "a spoonful from every part"

Sometimes you need to be sure **every group** is included — especially small groups and the long tail.

**Stratified sampling** means: split the items into groups first, then pick randomly **within each group**.

| Group | Share of all comments | Comments to check |
|---|---|---|
| Common situations | 65% | 130 |
| Long absence with a reason | 15% | 30 |
| Incomplete records | 12% | 24 |
| Changed schedule | 8% | 16 |
| **Total** | | **200** |

This makes sure the rare situations from **Long-Tail Distributions** are checked too — not left to chance.

### Avoid convenience sampling

Picking whatever is **easiest** — your own class, recent items, the ones that look interesting — is called **convenience sampling**. It's the most common mistake, and it's exactly what happened with the first 20 comments.

---

## How Many Is Enough?

The bigger the sample, the closer its result is likely to be to the truth. The difference between the sample's result and the real value is called the **margin of error**.

Here's a useful guide for a result like "X% of comments are good":

| Sample size | Margin of error (at most) |
|---|---|
| 20 | ± 22 percentage points |
| 50 | ± 14 points |
| 100 | ± 10 points |
| 200 | ± 7 points |
| 400 | ± 5 points |
| 1,000 | ± 3 points |

So "90% good, from 20 comments" really means: **somewhere between about 68% and 100%.** That's why two samples of 20 gave 90% and 75% — both fit inside that wide range.

With **200** comments, the range shrinks to about ±7 points — precise enough to make a decision.

Notice that going from 20 to 200 helps a lot. Going from 400 to 1,000 helps much less. **Most of the benefit comes from the first few hundred.**

---

## Report the Range, Not Just the Number

A result from a sample should always come with its range:

```text
WEAK      "90% of comments are good."

STRONG    "87% of comments are good (± 5 points),
           based on a random sample of 400."
```

The range shows how much to trust the number. In statistics, a range like this is called a **confidence interval** — "we're fairly confident the true value is between 82% and 92%."

---

## Is a Difference Real, or Just Luck?

This is where sample size matters most.

The team tests a new version of the comment AI:

```text
Old version:  80% good  (sample of 50)
New version:  82% good  (sample of 50)
```

Is the new version better? With 50 comments each, each result has a margin of about ±14 points. The two ranges **overlap almost completely**. The 2-point difference could easily be luck.

| Difference you want to detect | Rough sample needed for each version |
|---|---|
| 20 points (60% vs 80%) | about 100 |
| 10 points (80% vs 90%) | about 250 |
| 2 points (80% vs 82%) | several thousand |

**Rule:** the smaller the difference you care about, the bigger the sample you need. You'll go further with this in **Repeat Runs and Pass Rates** (Week 11).

---

## Watch Out for Small Groups

If you want results **for each group**, each group needs enough examples of its own.

The stratified sample above has only **16** "changed schedule" comments. That's enough to spot obvious problems — but a result like "75% good" for that group has a very wide range. If a group matters, sample **more** from it.

---

## Quick Recap

- Sampling means checking a part to learn about the whole — like tasting a stirred pot
- Random sampling gives every item an equal chance; stratified sampling makes sure every group is included
- Avoid convenience sampling — picking what's easiest
- Bigger samples have smaller margins of error; most of the benefit comes from the first few hundred
- Always report the range (confidence interval), not just the number
- Small differences need big samples to tell them apart from luck
- If a group's result matters, that group needs enough examples

> **Interview tip:** If asked how many examples you need to evaluate an AI, say it depends on how precise you need to be — 20 examples gives a margin of around ±20 points, while a few hundred brings it near ±5. Then add that a small difference between two versions, like 80% vs 82%, needs a much larger sample before you can call it real.

---

## What Is Next

You know how to choose which examples to check. Next: how to decide whether each one is **right or wrong** — consistently. The next topic covers **labelling**.
