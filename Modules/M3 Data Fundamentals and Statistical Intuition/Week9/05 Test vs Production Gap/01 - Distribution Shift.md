# Distribution Shift

---

In the first term, the comment AI was tested carefully: 78% of comments rated good, the AI judge checked against teachers, and the long tail covered.

In the second term, nothing about the AI changes. But teachers start editing far more comments. The share they accept without changes falls from **78% to 60%**.

The team investigates and finds that the **college** changed, not the AI:

- For three weeks, classes moved **online** during a flood. Attendance was recorded as *"online — present"* — a value the AI had never seen. It treated those students as **absent**.
- The college switched from **marks out of 100** to **grades A to F**. The AI kept writing *"scored well above 60"* for students with a B.
- 120 new **Data Science** students joined — a group barely in the test set.
- Six new teachers began writing their notes in **Tamil**, which was rare before.

The AI was tested on what the college looked like **last term**. Real use had moved on.

This is called **distribution shift**.

---

## What Is Distribution Shift?

**Distribution shift** means the data an AI meets in real use becomes **different** from the data it was built and tested on.

You learned in **What a Distribution Is** that every kind of data has a distribution — a pattern of what's common and what's rare. Distribution shift is when that pattern **changes over time**.

Think of a weather forecaster who learned everything in Chennai and then moves to Shimla. They're just as skilled — but their experience no longer matches the place. Their forecasts get worse, even though they haven't changed at all.

---

## Three Kinds of Shift

### 1 — The inputs change

The kind of data coming **in** looks different.

| Change | Sunrise College example |
|---|---|
| A new value appears | *"Online — present"* in the attendance column |
| A format changes | Marks replaced by grades A–F |
| The mix of groups changes | Many more Data Science students |
| A new language appears more often | Notes written in Tamil |

Technical writing often calls this **data drift** or **covariate shift**.

### 2 — The meaning of "right" changes

The inputs look the same, but the **correct answer** is different.

**Sunrise example:** the college changes its policy. Students now get support if attendance is below **75%** — not 65% as before. A student with 70% attendance used to be "doing fine". Now they "need support". Same data, different right answer.

This is often called **concept drift**.

### 3 — The way people use the AI changes

Teachers start using the comment AI for something it wasn't built or tested for — like drafting **emails to parents**.

---

## A Real Example

In early 2020, the COVID-19 pandemic changed people's behaviour almost overnight. People suddenly bought huge amounts of toilet paper, hand sanitiser and flour, and stopped buying many other things.

AI systems that companies used to **forecast demand, manage stock and spot fraud** had all learned from years of "normal" shopping. As *MIT Technology Review* reported at the time, many of them started making poor predictions, and teams had to step in by hand to correct them.

The models hadn't broken. The world they had learned from had **shifted**.

---

## Why Distribution Shift Is Dangerous

**1 — Nothing breaks visibly**
No error appears. The AI keeps working, keeps sounding confident — and quietly gets worse.

**2 — Your test results stop being true**
The 78% score was correct **for last term's data**. It says nothing about this term. A test result has an **expiry date**.

**3 — It's guaranteed to happen**
Rules change, new groups join, people find new uses. Every AI system will meet shift eventually. The question is how soon you notice.

---

## How to Spot It

Compare **what the AI sees now** with **what it was tested on**:

| Check | What to look for | Sunrise example |
|---|---|---|
| **New or unknown values** | Values that never appeared before | "Online — present" |
| **Changed distributions** | Histograms that look different from last term | Many more Data Science students |
| **Changed formats** | Columns whose type or format has changed | Marks → grades |
| **Changed mix** | Groups growing or shrinking | Six times more Tamil notes |
| **Quality signals** | Users correcting the AI more often | Teacher edits up from 22% to 40% |

The last row is often the **first** sign. Users notice problems before the data team does. When people start correcting the AI more, something has shifted.

---

## Quick Recap

- Distribution shift means real-world data becomes different from the data the AI was built and tested on
- Inputs can change (new values, formats, groups or languages), the meaning of "right" can change, or the way people use the AI can change
- Shift doesn't cause errors — the AI keeps working and quietly gets worse
- Every test result has an expiry date
- Spot shift by checking for new values, changed distributions, changed formats, a changed mix of groups — and users correcting the AI more often

> **Interview tip:** If asked why an AI that performed well in testing gets worse after launch, explain distribution shift — real data drifting away from the test data — and give a concrete example, like a new value or format the AI never saw. Mention that a rise in users correcting the AI is often the first warning sign.

---

## Sources

- [MIT Technology Review — Our weird behavior during the pandemic is messing with AI models (2020)](https://www.technologyreview.com/2020/05/11/1001563/covid-pandemic-broken-ai-machine-learning-amazon-retail-fraud-humans-in-the-loop/)

---

## What Is Next

Distribution shift is guaranteed to happen. So the real question is: **how do you notice it quickly, and keep the AI working well after launch?** The next topic covers **closing the gap**.
