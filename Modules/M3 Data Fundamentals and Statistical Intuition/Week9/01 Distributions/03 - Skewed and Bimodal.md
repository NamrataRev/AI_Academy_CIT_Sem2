# Skewed and Bimodal

---

Sunrise College starts using a second AI tool: one that **drafts report-card comments** for teachers. A teacher selects a student, and the AI writes a short comment that the teacher can edit.

After the first week, the team reports: *"Average response time: 5 seconds."*

Teachers are confused. *"It usually comes back in 2 or 3 seconds. Where does 5 come from?"*

The team looks at all 2,000 responses:

| Response time | Responses | |
|---|---|---|
| 0–2 s | 580 | ■■■■■■■■■■■■ |
| 2–4 s | 880 | ■■■■■■■■■■■■■■■■■■ |
| 4–6 s | 250 | ■■■■■ |
| 6–10 s | 120 | ■■ |
| 10–20 s | 90 | ■■ |
| 20–60 s | 80 | ■ |

Most responses **are** fast. But 80 took between 20 seconds and a full minute — and those few slow ones **pulled the average up** to a number that almost nobody actually experienced.

This isn't a bell curve. It's **lopsided** — and that changes how you should read it.

---

## Skewed Distributions

A **skewed** distribution leans to one side: most values bunch together, and a **tail** stretches out in one direction.

### Right-skewed — a long tail to the right

Most values are **low**, with a few **very high** ones.

**Examples:**
- AI response times — most fast, a few very slow
- Students' travel time to college — most 10–20 minutes, a few 90 minutes
- Family income — most moderate, a few very high

### Left-skewed — a long tail to the left

Most values are **high**, with a few **very low** ones.

**Examples:**
- Marks on an easy quiz — most students score 9 or 10 out of 10, a few score 3
- AI accuracy on simple questions — mostly correct, a few badly wrong

```text
RIGHT-SKEWED                    LEFT-SKEWED
█                                            █
██                                          ██
████                                      ████
██████▄▄▂▂▁▁▁                   ▁▁▁▂▂▄▄██████
low ──────────► high            low ──────────► high
     tail →                          ← tail
```

### What skew does to the average

The tail **pulls the average towards it**:

- Right skew → the average is **higher** than most values
- Left skew → the average is **lower** than most values

That's why the comment AI's "5 seconds" felt wrong — it's dragged up by a few slow responses.

For skewed data, a better "typical value" is the **median** — the middle value when everything is sorted. The comment AI's median is about **3 seconds**, which matches what teachers actually experience. You'll learn more in **Mean, Median and When Each Lies**.

---

## Bimodal Distributions

A **bimodal** distribution has **two peaks** — two separate humps.

You've already seen one: **Section B**, from **What a Distribution Is**. Half the class scored around 30–40, half around 85–95, and almost nobody in between.

Here's another, from the attendance data:

| Attendance | Students | |
|---|---|---|
| 50–59% | 40 | ■■■■ |
| 60–69% | 150 | ■■■■■■■■■■■■■■■ |
| 70–79% | 90 | ■■■■■■■■■ |
| 80–89% | 260 | ■■■■■■■■■■■■■■■■■■■■■■■■■■ |
| 90–100% | 618 | ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■ |

Notice the small second hump around 60–69%. That looks strange — until you remember the **late bus** from **Sources of Bias**. The second hump is the bus students, marked absent every first period.

### Two peaks usually mean two groups

A bimodal distribution is a **signal**: the data probably contains **two different groups mixed together**.

```text
Two peaks  →  Ask: "What are the two groups?"
           →  Split the data and look at each group separately
```

Split by travel type, each group has its own single hump. Looking at the combined data — or its average — would have hidden the bus problem completely.

---

## Shapes at a Glance

| Shape | What it looks like | Common in | What to do |
|---|---|---|---|
| **Normal** | One symmetric hump | Test marks, heights | Average and standard deviation work well |
| **Right-skewed** | Bunch on the left, long tail right | Response times, travel times, income | Use the median; look at the slow tail |
| **Left-skewed** | Bunch on the right, long tail left | Easy quizzes, accuracy | Use the median; look at the bad tail |
| **Bimodal** | Two humps | Two groups mixed together | Find the groups and split them |

---

## Why the Tail Matters for AI

For AI systems, the **tail is often where the problems are**.

- The 80 very slow responses are the ones that frustrate teachers most
- The few badly wrong answers on an easy test are the ones that damage trust
- A small second hump may be a group the AI treats unfairly

An average hides all three. **Always look at the shape — and then look closely at the tail.**

---

## Quick Recap

- Skewed distributions lean to one side, with a long tail
- Right-skewed: most values low, a few very high — like AI response times
- Left-skewed: most values high, a few very low — like scores on an easy quiz
- The tail pulls the average towards it; the median is a better typical value for skewed data
- Bimodal distributions have two peaks — usually two groups mixed together, which you should split
- For AI, the tail is often where the real problems are

> **Interview tip:** If asked how you'd report AI response times, say you wouldn't use the average alone, because response times are usually right-skewed — a few slow responses pull the average up. Report the median, plus a high percentile like the 95th to show the slow tail.

---

## What Is Next

Some distributions have tails so long that rare events happen far more often than you'd expect. The next topic covers **long-tail distributions** — and why they matter so much for AI.
