# Mean, Median and When Each Lies

---

Sunrise College's new brochure has a big headline:

> **"Average placement package: ₹8 lakh per year!"**

It's true. But here's what the 100 placed students actually earned:

| Package | Students |
|---|---|
| ₹1 crore | 3 |
| ₹15 lakh | 7 |
| ₹3–6 lakh | 90 |

Three students got exceptional offers from one international company. Those three offers pulled the average up to ₹8 lakh.

But **90 out of 100 students** earned between ₹3 and ₹6 lakh. A typical student earned about **₹4 lakh** — half of what the brochure suggests.

A family choosing a college based on "₹8 lakh average" would be badly misled — by a number that is completely correct.

The problem isn't the maths. It's choosing **which** "typical value" to report.

---

## Three Ways to Describe the "Typical" Value

| Measure | How to find it | Placement example |
|---|---|---|
| **Mean** (average) | Add all values, divide by how many | ₹800 lakh ÷ 100 = **₹8 lakh** |
| **Median** | Sort the values; take the middle one | 50th and 51st students both earn about **₹4 lakh** |
| **Mode** | The most common value | Most common package: **₹4 lakh** |

All three are "typical values". They answer slightly different questions — and give very different answers here.

---

## When the Mean Lies

The **mean** uses every value — so a few extreme values can drag it a long way.

```text
90 students around ₹4 lakh  +  3 students at ₹1 crore
                ↓
Mean = ₹8 lakh  ← higher than what 90% of students earned
```

The mean misleads when:

- **The data is skewed** — like packages, salaries, or AI response times (you saw the comment AI's "5 seconds" when most replies took 3)
- **There are outliers** — a few extreme values, real or wrong

**Rule:** if a few values are very different from the rest, the mean won't describe a "typical" one.

---

## When the Median Lies

The **median** ignores how big the extreme values are — it only cares about the middle. That makes it robust. But it can mislead too.

**1 — When you need a total**
The college pays for an AI tool by the second. If you plan the budget using the **median** response time (3 seconds), you'll underestimate the bill — the slow responses cost money too. For totals, you need the **mean**: total = mean × number of uses.

**2 — When the extremes are what matter**
The median response time can be 3 seconds while 80 teachers wait a full minute. The median says nothing about them.

**3 — When there are two groups**
Section B, with half the class around 35 and half around 90: the median lands near the gap, describing nobody — just like the mean.

---

## When to Use the Mode

The **mode** is most useful for **categories** — things you can't average.

| Question | Mode |
|---|---|
| What's the most common reason teachers edit an AI comment? | "Wrong reason for absence" |
| Which subject has the most students needing support? | Mathematics |

You can't calculate the "average reason". But you can find the most common one.

---

## Which One to Use

| Situation | Use | Why |
|---|---|---|
| Data is roughly normal | **Mean** (or median — they'll be close) | Both describe the centre well |
| Data is skewed or has outliers | **Median** | Not dragged by extreme values |
| You need a total or a cost | **Mean** | Total = mean × count |
| Data is categories | **Mode** | You can't average categories |
| Data has two peaks | **Neither alone** | Split into groups first |

A quick check: **calculate both the mean and the median.** If they're close, the data is probably balanced. If they're far apart, the data is skewed — and you should look at the distribution before reporting either one.

```text
Placement:   mean ₹8 lakh   vs   median ₹4 lakh   → very skewed
Mid-term:    mean 60        vs   median 60        → balanced
```

---

## Reporting AI Results Honestly

For AI systems, one number is rarely enough. Report the typical value **and** something about the tail:

```text
WEAK      "Average response time: 5 seconds"

STRONG    "Median: 3 seconds. 95% of responses within 12 seconds.
           Slowest: 58 seconds."
```

The strong version tells teachers what usually happens **and** what the worst cases look like. You'll learn how to find numbers like "95% within 12 seconds" in the next topic.

---

## Quick Recap

- Mean = add up and divide; median = middle value when sorted; mode = most common value
- The mean is dragged by skew and outliers — it can describe almost nobody
- The median resists extremes, but hides them, can't give totals, and fails with two groups
- The mode is for categories
- Calculate both mean and median — a big gap means skewed data
- For AI results, report a typical value plus something about the tail

> **Interview tip:** If asked "mean or median?", don't pick one. Say it depends on the shape: median for skewed data like response times or salaries, mean when you need totals like cost, and always compare the two as a quick check for skew. A real example — like a placement "average" pulled up by three huge offers — makes the point memorable.

---

## What Is Next

A typical value tells you where the centre is. But you also need to know **how spread out** the values are, and where the **slow or bad** ones begin. The next topic covers **variance and percentiles**.
