# Normal Distribution

---

All 1,200 Sunrise College students take a common mid-term test. When the team draws a histogram of the marks, it looks like this:

| Marks | Students | |
|---|---|---|
| 20–29 | 2 | ▏ |
| 30–39 | 25 | ■ |
| 40–49 | 160 | ■■■■■■ |
| 50–59 | 410 | ■■■■■■■■■■■■■■■■ |
| 60–69 | 410 | ■■■■■■■■■■■■■■■■ |
| 70–79 | 160 | ■■■■■■ |
| 80–89 | 30 | ■ |
| 90–99 | 3 | ▏ |

Most students scored around **60**. Fewer scored a little higher or lower. Very few scored very high or very low. And both sides look roughly the same.

The principal wants a simple, fair rule for the AI: *"Which marks are unusually low — low enough to need support?"*

Because the marks have this particular shape, there's a quick way to answer. This shape is called the **normal distribution**.

---

## What Is the Normal Distribution?

The **normal distribution** is a distribution shaped like a **bell** — high in the middle, falling away evenly on both sides. It's often called the **bell curve**.

It appears whenever many small, independent things add up. A test mark depends on hundreds of small things — sleep, revision, the questions asked, luck. Added together, they usually make a bell shape.

Other everyday examples:

- The heights of adult students in a college
- The amount of tea a vending machine pours into each cup
- Small errors when measuring the same thing many times

---

## Three Features of the Bell Curve

**1 — It has one peak, in the middle**
Most values sit close to the centre.

**2 — It's symmetric**
The left side is a mirror of the right. There are about as many students 10 marks below the average as 10 marks above it.

**3 — Extreme values are rare**
The further you go from the middle, the fewer values there are.

---

## Measuring the Spread: Standard Deviation

To use the bell curve, you need one more number: how **wide** the bell is.

That number is the **standard deviation**. Think of it as **the typical distance of a value from the average**.

- **Small standard deviation** → most marks close to the average → a narrow bell
- **Large standard deviation** → marks spread widely → a wide bell

For the mid-term test:

```text
Average            = 60 marks
Standard deviation = 10 marks
```

You'll learn how standard deviation is calculated in **Variance and Percentiles**. For now, just remember: **it tells you how spread out the values are.**

---

## The 68–95–99.7 Rule

For a normal distribution, a simple rule tells you how many values fall near the average:

| Range | Share of values | Mid-term marks |
|---|---|---|
| Within **1** standard deviation of the average | About **68%** — two out of three | 50 to 70 |
| Within **2** standard deviations | About **95%** | 40 to 80 |
| Within **3** standard deviations | About **99.7%** — almost all | 30 to 90 |

This works for **any** normal distribution — heights, tea cups or test marks.

---

## Using It: A Fair Rule for "Unusually Low"

95% of students scored between 40 and 80. That leaves 5% outside that range — split evenly:

```text
About 2.5% scored above 80
About 2.5% scored below 40   ← unusually low
```

2.5% of 1,200 is about **30 students**. That gives the principal a clear rule:

> *A mark more than 2 standard deviations below the average (below 40) is unusually low.*

This turns "far from most values" — from **Outliers and Encoding Errors** — into a precise number. And because it's based on the spread of the data, it adjusts automatically if next year's test is harder or easier.

---

## Don't Assume Everything Is Normal

The bell curve is useful — but **only when the data actually looks like one**.

Remember Section B from the last topic: two humps, with a gap in the middle. If you used the 68–95–99.7 rule there, you'd get nonsense — it would expect most students near 62, where **nobody** scored.

Many things you'll measure about AI systems are **not** normal:

| What you measure | Usually normal? |
|---|---|
| Test marks for a large group | Often roughly normal |
| AI response times | **No** — most are fast, a few are very slow |
| Number of questions each user asks | **No** — most ask a few, a few ask hundreds |

You'll meet these other shapes in the next two topics.

**Rule:** always **draw a histogram first**. Only use bell-curve rules if the data really has a bell shape.

---

## Quick Recap

- The normal distribution is a bell-shaped curve: one peak in the middle, symmetric, with extreme values rare
- It appears when many small, independent things add up — like test marks or heights
- Standard deviation measures how spread out values are — the typical distance from the average
- The 68–95–99.7 rule: about 68% of values lie within 1 standard deviation, 95% within 2, 99.7% within 3
- Values more than 2 standard deviations from the average are unusual — about 5% of all values
- Never assume data is normal — draw a histogram first

> **Interview tip:** If asked about the normal distribution, describe the bell shape and the 68–95–99.7 rule, then add the warning: many real measurements — like AI response times — aren't normal, so you always check the shape before using bell-curve rules.

---

## What Is Next

Not every distribution is a neat bell. Some lean to one side, and some have two peaks. The next topic covers **skewed and bimodal distributions**.
