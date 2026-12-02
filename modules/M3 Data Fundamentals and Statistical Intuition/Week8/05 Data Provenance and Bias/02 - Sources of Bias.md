# Sources of Bias

---

The data is clean. The provenance is clear. Personal details are removed. The AI's "needs support" list looks sensible.

Then the class coordinator notices a pattern:

*"Almost half the students on this list travel to college by bus from nearby villages. But they're only a fifth of our students. Are they really struggling that much more?"*

The team looks closer. Many of the bus students are doing fine in their exams. But the AI keeps flagging them. Why?

They find the reason: the morning bus often arrives **15 minutes after first period starts**. Teachers mark those students **absent** for the first period — so their attendance looks much lower than it really is. And attendance is one of the biggest signals the AI uses.

The data wasn't wrong in the usual sense — no typos, no duplicates. The attendance numbers were exactly what was recorded. But the **way it was recorded** treated one group differently.

That is **bias** — and it can survive even the most careful cleaning.

---

## What Is Bias in Data?

**Bias in data** means the data treats some groups differently from others — in a way that doesn't reflect reality — so decisions based on it are unfair to those groups.

Bias is usually **not intentional**. Nobody at Sunrise College decided to treat bus students unfairly. It happened through a timetable and a register.

And as you saw in **Case Examples**, a biased system often **looks fine overall** — while working much worse for one group.

---

## Five Common Sources of Bias

### 1 — Historical bias

The data correctly records the past — but the past itself was unfair.

**Sunrise example:** The college wants to train the AI on which students teachers flagged in previous years. But in the past, teachers mostly noticed students who were loud or visibly upset. Quiet students who struggled were rarely flagged. An AI trained on that history learns to miss quiet students too.

**Real example:** Amazon's hiring tool, from **Case Examples**, learned from years of mostly male hires.

### 2 — Representation bias

Some groups are **missing** or **too few** in the data, so the AI learns little about them.

**Sunrise example:** The new Data Science programme has only 40 students — and just one semester of records. The AI has almost nothing to learn from, so its decisions about these students are close to guesses.

**Real example:** Pulse oximeters, tested mostly on people with lighter skin.

**Related terms you'll hear:**

- **Sampling bias** (or **selection bias**): the gap comes from **how the data was gathered**. *Example:* a survey about college life sent only through the online portal misses students who rarely use it, often the ones with the least internet access
- **Survivorship bias**: looking only at the cases that "made it through". *Example:* studying only students who finished the year, and missing everyone who dropped out, exactly the students the AI should help

### 3 — Measurement bias

The **way** data is collected works differently for different groups.

**Sunrise example:** The bus students marked absent because the bus arrives late. Their attendance is measured unfairly — not by mistake, but by how the register works.

### 4 — Label bias

The **answers** the AI learns from — the "labels" — reflect someone's judgement, and that judgement is uneven.

**Sunrise example:** Teacher comments are used as a signal. Some teachers write long, detailed comments; others write two words. And comments in Hindi were broken by encoding errors, as you saw in **Outliers and Encoding Errors**. Students of some teachers are described much more fully than others.

Strictly speaking, teacher comments are **features**: information the AI looks at (from **Garbage In, Garbage Out**). The **labels** are the answers it learns from, like *"needed support: yes"* for past students. The same problem hits labels hardest: if one teacher marks "needs support" far more readily than another, the AI learns two different standards as if they were one.

Adding labels to data is called **labelling** or **annotation**, and the people who do it are **labellers** or **annotators**. In Week 9 (**Labelling**), you'll learn how to write labelling guidelines and measure whether labellers agree.

### 5 — Proxy bias

The AI uses something that **stands in** for what you really care about — but the stand-in is linked to a group.

**Sunrise example:** Someone suggests using **"pays fees in instalments"** as a signal of stress. But paying in instalments mostly reflects **family income** — not how a student is doing academically. The AI would flag students for being less well-off.

A signal like this is called a **proxy variable**. Proxies are most harmful when they stand in for a **protected (or sensitive) attribute**: a characteristic people must not be treated unfairly for, like gender, caste, religion, disability or family income. Removing the protected attribute from the data doesn't help if a proxy still carries it.

**Real example:** In a well-known 2019 study published in *Science*, a US hospital algorithm used **past healthcare spending** as a stand-in for **how sick a patient was**. Because less money had historically been spent on Black patients with the same health needs, the algorithm judged them as healthier than they were — and they were offered extra care much less often.

---

## The Five Sources at a Glance

| Source | The question to ask | Sunrise example |
|---|---|---|
| **Historical** | Was the past we're learning from fair? | Quiet students rarely flagged before |
| **Representation** | Is every group in the data, in enough numbers? | Only 40 Data Science students |
| **Measurement** | Is the data collected the same way for everyone? | Late bus → marked absent |
| **Label** | Are the "answers" judged consistently? | Uneven teacher comments |
| **Proxy** | Does a signal really stand for something else? | Fee instalments → family income |

A sixth source builds up over time: **feedback bias**. If the AI flags bus students, they get more attention, more of their problems are recorded, and next year's data shows even more "problems" for bus students. You met this kind of loop in **Feedback Loops and Second-Order Effects** (Week 5).

---

## Why Cleaning Doesn't Remove Bias

Look back at the cleaning pipeline. It fixes typos, duplicates, wrong types and missing values. None of the five sources above is any of those.

The bus students' attendance was **valid, complete, consistent and unique**. It passed every quality check. It was still unfair.

That's why bias needs its own checks — the subject of the next topic.

When bias in data leads an AI to make unfair decisions, the result is often called **algorithmic bias** or **AI bias**.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Bias in data** | Data treating some groups differently from reality, so decisions based on it are unfair |
| **Historical / representation / measurement / label / proxy bias** | The five common sources: an unfair past, missing groups, uneven collection, uneven judgements, stand-in signals |
| **Sampling (selection) bias** | Bias from how the data was gathered |
| **Survivorship bias** | Looking only at the cases that made it through |
| **Labelling / annotation** | Adding the "answers" an AI learns from; done by labellers or annotators |
| **Proxy variable** | A signal that stands in for something else, often a protected attribute |
| **Protected (sensitive) attribute** | A characteristic people must not be treated unfairly for, like gender, caste or religion |
| **Feedback bias** | Bias that grows because the AI's decisions shape its future data |
| **Algorithmic (AI) bias** | Unfair decisions made by an AI, often because of biased data |

---

## Quick Recap

- Bias in data means some groups are treated differently in a way that doesn't reflect reality
- It's usually not intentional — it comes from history, timetables, forms and habits
- Five common sources: historical, representation, measurement, label and proxy bias. Watch for **sampling** and **survivorship** bias too
- **Labels** set by people (**annotation**) carry their judgements, uneven or not
- **Proxy variables** can carry a **protected attribute** even after it's removed
- Feedback bias can make it grow over time
- A biased dataset can pass every data quality check — cleaning alone doesn't remove bias

> **Interview tip:** If asked about bias in AI, go beyond "the data is biased". Name a specific source — like proxy bias — and give a real example, such as the hospital algorithm that used healthcare spending as a stand-in for illness. That shows you know where bias comes from, not just that it exists.

---

## Sources

- [PubMed — Dissecting racial bias in an algorithm used to manage the health of populations (Science, 2019)](https://pubmed.ncbi.nlm.nih.gov/31649194/)

---

## What Is Next

Knowing where bias comes from is the first step. The next topic shows how to **detect** it in your data and your AI's results — and what you can do to **reduce** it.
