# What a Distribution Is

---

The principal of Sunrise College compares the final exam results of two sections:

| Section | Average mark |
|---|---|
| A | 62 |
| B | 62 |

*"Same average,"* she says. *"So both sections are doing equally well. They need the same support."*

Then a teacher shows her the actual marks:

```text
Section A                         Section B
Most students scored 50–70        Half scored 80 or above
Very few above 80 or below 40     Half scored below 50
```

Same average — completely different classes.

Section A is a fairly even class that needs steady teaching. Section B is **two groups** inside one class: students who are doing very well, and students who are **struggling badly**. Treating both sections the same would leave half of Section B without the help they need.

One number hid the whole story. To see it, you need to look at the **distribution**.

---

## What Is a Distribution?

A **distribution** shows **how values are spread out** — which values are common, which are rare, and where most of them sit.

Think of where students sit in a cinema. You could say "the average row is row 10". But that doesn't tell you whether everyone is in the middle rows, or whether half are in the front and half are at the back. The **distribution** tells you that.

---

## Seeing a Distribution

The simplest way to see a distribution is to **count how many values fall into each range**.

Here is Section A, counted in ranges of 10 marks:

| Marks | Students | |
|---|---|---|
| 30–39 | 2 | ■■ |
| 40–49 | 5 | ■■■■■ |
| 50–59 | 14 | ■■■■■■■■■■■■■■ |
| 60–69 | 16 | ■■■■■■■■■■■■■■■■ |
| 70–79 | 8 | ■■■■■■■■ |
| 80–89 | 3 | ■■■ |

And Section B:

| Marks | Students | |
|---|---|---|
| 20–29 | 4 | ■■■■ |
| 30–39 | 18 | ■■■■■■■■■■■■■■■■■■ |
| 40–49 | 2 | ■■ |
| 50–79 | 0 | |
| 80–89 | 8 | ■■■■■■■■ |
| 90–99 | 16 | ■■■■■■■■■■■■■■■■ |

A table like this is called a **frequency table**. Drawn as bars, it's called a **histogram** — the most common chart for showing a distribution. The two sections look completely different, even though their averages match.

---

## Four Things to Look For

Whenever you look at a distribution, ask four questions:

| Question | What it means | Section A | Section B |
|---|---|---|---|
| **Centre** | Where do most values sit? | Around 60 | No single centre |
| **Spread** | How far apart are the values? | Fairly close together | Very far apart |
| **Shape** | What does the pattern look like? | One hump in the middle | Two separate humps |
| **Unusual values** | Anything far from the rest? | No | No — but the gap in the middle is unusual |

The average answers only the first question — and for Section B, it gives a misleading answer. The average mark of 62 sits right in the gap, where **no student scored at all**.

---

## Why Distributions Matter for AI

Distributions are not just about exam marks. Almost everything you measure about an AI system has a distribution:

| What you measure | Why the distribution matters |
|---|---|
| **Response time** | An average of 2 seconds might hide some replies taking 30 seconds |
| **Scores on a test set** | An average of 80% might hide one type of question scoring 20% |
| **Real users' questions** | The questions in your test may be spread differently from real ones |

You've already seen this idea. In Week 4, the FAQ assistant's response time requirement was **"95% of answers within 5 seconds"** — not "an average of 5 seconds". That was a requirement about the **distribution**, because an average would have hidden the slow answers.

And in **Detecting and Mitigating Bias**, an overall result looked fine while one group's results were very different. Looking group by group is looking at the distribution.

---

## Quick Recap

- A distribution shows how values are spread out — which are common, which are rare, and where most sit
- An average alone can hide very different distributions
- A frequency table counts how many values fall into each range; a histogram shows it as bars
- Look at four things: centre, spread, shape and unusual values
- Response times, test scores and real users' questions all have distributions — and averages can hide problems in all of them

> **Interview tip:** If asked why averages can be misleading, give a simple example of two groups with the same average but very different distributions — like a class where half are excelling and half are failing. Then link it to AI: an average response time or accuracy score can hide a group of very bad results.

---

## What Is Next

Some distributions have a very common shape — a single hump in the middle, like Section A. The next topic covers this shape: the **normal distribution**.
