# Case Examples

---

Sunrise College's mistake was caught before any student was affected. Not every organisation is that lucky.

This topic looks at three **real, well-known cases** where problems with data led to serious harm. In each one, the people involved were skilled. The technology worked as designed. The problem was **the data** — and nobody checked it closely enough before it was used.

For each case, ask yourself: **which data quality check would have caught this?**

---

## Case 1 — The Hiring Tool That Learned the Past

**What happened**
Around 2014, Amazon began building an AI tool to review job applications and score candidates. By 2015, the team realised it was **marking down applications from women** for technical jobs. It lowered the score of CVs that included the word "women's" — as in "women's chess club captain". The project was eventually abandoned, and the tool was never used on its own to make hiring decisions.

**The data problem**
The AI learned from **ten years of past applications**. Most of them came from men, because the tech industry hired mostly men. The AI didn't learn "what makes a good engineer". It learned **what the company had done before** — including its imbalance.

**Data dimension:** the data was accurate about the past — but not **fit for the purpose** of making fair decisions about the future.

**Lesson:** historical data carries historical patterns. If the past was unfair, an AI trained on it will be unfair too — and look objective while doing it.

---

## Case 2 — The Exam Grades Decided by a Formula

**What happened**
In 2020, exams in England were cancelled because of COVID-19. To award A-level grades, the exams regulator used a formula. It started from teachers' predictions and rankings, then adjusted them using **each school's results from previous years**.

When results came out, **nearly 40%** of grades were lower than teachers had predicted. Bright students at schools that had historically done less well were pulled down. Schools with very small classes were adjusted much less — which favoured many private schools. After widespread protests, the government withdrew the formula's grades within days and used teachers' grades instead.

**The data problem**
The formula judged each **student** using data about their **school's past**. A student who would have broken their school's record had no way to show it — the data didn't describe them.

**Data dimension:** the data was **not relevant to the individual** being judged, and it treated groups differently depending on class size.

**Lesson:** data about a group is not data about a person. Check that your data actually describes the people your decisions affect.

---

## Case 3 — The Medical Device That Wasn't Tested on Everyone

**What happened**
A **pulse oximeter** is a small clip placed on a finger to measure oxygen in the blood. During COVID-19, it was used to decide who needed urgent care. A 2020 study found that for Black patients, the devices **missed dangerously low oxygen levels about three times as often** as for white patients. In 2021, the US Food and Drug Administration issued a warning about the problem.

**The data problem**
This is not an AI — it's a simple device. But it shows the same problem clearly. The devices were developed and checked mostly using people with **lighter skin**. Darker skin affects how light passes through the finger, and the test data didn't include enough people to show it.

**Data dimension:** the data was **incomplete** — whole groups of people were missing from it.

**Lesson:** if a group is missing or rare in your data, your system may quietly work worse for them — and your overall accuracy number won't show it.

---

## The Pattern Across All Three

| Case | What the data was missing | Who was affected |
|---|---|---|
| Hiring tool | A fair picture of who can do the job | Women applicants |
| Exam grades | Information about the individual student | Students at historically lower-scoring schools |
| Pulse oximeter | Enough people with darker skin | Black patients |

In every case:

- The system **looked accurate overall**
- It worked worse for **one group**
- Nobody saw it until **real people were harmed**

That is the most dangerous kind of data problem — and it's exactly what you will study next, in **Data Provenance and Bias**.

---

## What Would Have Caught It?

Many of the checks you learned this week would have helped:

| Check from this week | Which case it helps with |
|---|---|
| Ask "fit for **what** purpose?" | Hiring tool, exam grades |
| Compare results **group by group**, not just overall | All three |
| Check **who is missing** from the data | Pulse oximeter |
| Have someone who knows the **real people** review the results | Exam grades |

None of these need advanced technology. They need someone to **ask the questions** before the system is used.

---

## Two Shorter Cases

Not every data problem is about bias. These two show other problems from this week — in real life.

### The spreadsheet that ran out of rows

**What happened:** In October 2020, about **16,000 positive COVID-19 test results** in England were left out of official reports for several days. Contact tracing for those people was delayed.

**The data problem:** Results were moved between systems using an **old Excel file format** that can only hold about 65,000 rows. When the data grew past that limit, the extra rows were **silently cut off**. No error appeared.

**This week's lesson:** *Validating Cleaned Data* — **explain every lost row**. Counting rows in and rows out would have caught it on the first day.

### The chatbot that invented a refund policy

**What happened:** In 2022, Air Canada's website chatbot told a customer he could book a full-price ticket to attend a funeral and **claim a bereavement discount afterwards**. The airline's actual policy, on another page of its own website, said the discount could **not** be claimed after travel. In 2024, a Canadian tribunal ruled that the airline was **responsible for what its chatbot said**, and ordered it to pay the difference.

**The data problem:** The chatbot's answer did not match the company's own policy information. The customer had no way to know which one was right.

**This week's lesson:** *Garbage In, Garbage Out* — an AI's answer can only be as reliable as the information it relies on. And, as Week 6 showed, the organisation is responsible for every answer its AI gives.

---

## Quick Recap

- In real cases, skilled teams and working technology still caused harm because of the data
- A hiring tool learned past bias from historical CVs
- An exam formula judged students using their schools' past results
- A medical device worked worse for patients who were under-represented in its testing
- In each case, the system looked fine overall but failed one group
- Simple checks — fit for purpose, group-by-group results, who's missing, expert review — would have helped
- Other real cases show silent row loss in a spreadsheet, and a chatbot giving answers that contradicted its company's own policy

> **Interview tip:** If asked for an example of data causing AI harm, briefly describe one real case — like the hiring tool that learned from mostly male CVs — then explain the data problem and the check that would have caught it. Showing the lesson matters more than the story.

---

## Sources

- [Reuters — Amazon scraps secret AI recruiting tool that showed bias against women (2018)](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G)
- [Tes — A levels 2020: 39% of teachers' grades moderated down (2020)](https://www.tes.com/news/levels-2020-39-teachers-grades-moderated-down)
- [CNN — UK reverses exam grades decision after algorithm outcry (2020)](https://amp.cnn.com/cnn/2020/08/17/europe/uk-school-exams-coronavirus-gbr-intl)
- [New England Journal of Medicine — Racial Bias in Pulse Oximetry Measurement (2020)](https://www.nejm.org/doi/full/10.1056/NEJMc2029240)
- [US FDA — FDA warns about limitations and accuracy of pulse oximeters (2021)](https://www.fda.gov/news-events/fda-brief/fda-brief-fda-warns-about-limitations-and-accuracy-pulse-oximeters)
- [The Register — Excel row limit behind England's missing COVID-19 cases (2020)](https://www.theregister.com/2020/10/05/excel_england_coronavirus_contact_error/)
- [American Bar Association — BC tribunal confirms companies remain liable for information provided by AI chatbot (2024)](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/)
- [CBS News — Air Canada chatbot case (2024)](https://www.cbsnews.com/news/aircanada-chatbot-discount-customer)

---

## What Is Next

The three main cases came down to **where data came from** and **who it represented**. The next section, **Data Provenance and Bias**, starts with **data provenance** — knowing where your data comes from, and whether you're allowed to use it.
