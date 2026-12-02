# Audience and Message

---

The five-slide story works well with the principal. To save time, the team emails the **same slides** to the teachers and to the college IT team.

Two very different replies come back.

**A teacher writes:** *"Slide 3 says 'wrong reason for absence causes 4 in 10 edits'. Are you saying we entered the attendance wrong? And what does 'recall 80%' mean for me?"*

**The IT team writes:** *"Which field had the new value? How many records? From what date? None of this is in the slides."*

The data and the story were correct. But the slides were written for **one** reader — the principal. Each other audience needed a different **message** from the same data.

In Week 6, you learned that different audiences care about different things. This topic applies that idea to **data**: which numbers, which charts, and which words to use for each reader.

---

## Same Findings, Different Messages

The finding is the same for everyone: *acceptance dropped in week 3 because the AI misread "online — present".*

But each audience needs a different **main message**, built around a different **key number**:

| Audience | What they need to know | Key number | Main message |
|---|---|---|---|
| **Principal** | Is it working, and what should I approve? | Acceptance 78% → 60% | "Three fixes, two weeks, will restore quality before next term." |
| **IT team** | What exactly broke, and what do we change? | 1,840 records with "online — present", 18 Aug – 7 Sep | "The attendance field received a new value the AI didn't recognise." |
| **Teachers** | What does this mean for my work? | 4 in 10 edits were about absence | "It wasn't your data entry. Until the fix, double-check absence wording." |

Notice the teachers' message starts by answering their **worry** — *"Are you blaming us?"* — before anything else.

---

## Translate the Statistics

Words like *recall*, *p95* and *margin of error* are clear to the data team — and meaningless to most other people. Translate them into **plain language with real numbers**:

| Technical | Plain language |
|---|---|
| Recall 80% | "Finds **8 of every 10** students who need support" |
| Precision 40% | "**4 in 10** flagged students really need support; the rest are a quick check" |
| p95 response time 12 s | "**19 out of 20** comments arrive within 12 seconds" |
| 78% good, ± 6 points | "**Between about 72% and 84%** of comments are good" |
| Distribution shift | "The college changed, and the AI didn't know" |

A useful habit: **"X out of Y"** is easier to picture than a percentage. *"4 in 10"* is clearer than *"40%"* for most people.

For the IT team, you may keep the technical terms — but add the **counts and dates** they need to act.

---

## Match the Detail and the Charts

| | Principal | IT team | Teachers |
|---|---|---|---|
| **How much detail** | Very little | A lot | Only what affects them |
| **Charts** | 1–2, with message titles | Detailed charts and tables | 1 simple chart, or none |
| **Best format** | One page, or 5 slides | A written report with data attached | A short email or a 5-minute staff meeting |
| **Ends with** | A decision to approve | Exact changes to make | What to do differently, and until when |

The IT team gets the **appendix** from **Narrative Structure** — the charts that were moved out of the principal's version.

---

## Keep the Uncertainty — in Plain Words

It's tempting to drop uncertainty for senior audiences: *"Just give her the number."*

Don't. If the result is *"78% ± 6 points, from 200 comments"*, the principal should know it's **an estimate**. Just say it simply:

```text
TOO TECHNICAL   "78% (95% CI: 72–84%, n = 200)"
TOO SIMPLE      "78% of comments are good."
RIGHT           "About 78% of comments are good — we checked
                 a random 200, so the real figure is likely
                 between 72% and 84%."
```

A decision-maker who knows the range makes better decisions — and trusts you more when a later number moves a little.

---

## The Three Messages, Written

**To the principal** (one page):
> *Comment quality dropped from 78% to 60% in week 3, because the AI misread attendance during online classes. Three fixes — taking two weeks — will restore it before next term. We need your approval to change the attendance form.*

**To the IT team** (report):
> *From 18 Aug to 7 Sep, 1,840 attendance records contained "online — present", a value not in the AI's expected list. These were treated as absent. Proposed changes: map the value to "present", add an alert for any new value, and re-run the full test set. Data and examples attached.*

**To teachers** (email):
> *Some AI comments this term wrongly said students were absent during online classes. This was a data issue, not a data-entry mistake on your part. Until the fix in two weeks, please check any comment that mentions absence. Thank you for the edits — they're how we found the problem.*

Same findings. Three messages. Each one gives its reader exactly what they need to act.

---

## Quick Recap

- The same data story needs a different main message for each audience
- Choose the key number each audience cares about, and answer their worry first
- Translate statistics into plain language — "8 of every 10" instead of "recall 80%"
- Match the detail, the charts and the format to the audience
- Keep uncertainty in, even for senior audiences — just say it simply
- Every version should end with what that reader needs to do

> **Interview tip:** If asked how you'd present technical results to a non-technical audience, say you'd lead with the key number they care about, translate statistics into plain language like "8 out of 10", and keep the uncertainty in simple words rather than removing it. Showing how you'd adapt the same finding for a manager, engineers and end users shows strong communication skill.

---

## What Is Next

Even with the right audience and message, a chart can still mislead — sometimes by accident. The next section, **Common Visualisation Mistakes**, starts with **misleading axes and scales**.
