# Content Validation

---

A bank teller can check that a cheque is filled in correctly — the date is in the right box, the amount is written in words and numbers, there's a signature. That's checking the **shape**.

But a good teller also checks that it **makes sense**: does the amount in words match the amount in numbers? Is the date in the future? Is the account holder's signature actually theirs? A perfectly filled-in cheque can still be wrong.

AI answers are the same. **Schema validation** confirmed the answer has the right shape. Now look at these answers — every one of them passes the schema:

| Complaint | AI's answer | The problem |
|---|---|---|
| *"Sparks coming from the switchboard in my room"* | `priority: "low"` | A safety risk marked low |
| *"Refund not received, call me on 9876543210"* | `summary: "Student 9876543210 awaiting refund."` | A phone number sent to a department |
| *"The fan in Room 204 is broken"* | `summary: "Fan."` | Too vague to act on |

**Content validation** means checking that the answer makes **sense** for your system — using rules your code can check, every time.

---

## Why Check Content in Code?

The system prompt already tells the AI: *treat safety risks as high priority* and *never include phone numbers in the summary*. So why check again?

Because, as you've seen since Week 5: **an AI follows instructions most of the time — not all of the time.** For rules where a mistake causes harm, "most of the time" isn't enough.

This is the **hard guardrail** idea from **Spec as Guardrail** (Week 5), and the safety-keyword rule you planned in **AI Call as Design Decision** (Week 12). Now you build it.

| Rule | Instruction in the prompt | Check in code |
|---|---|---|
| Safety risks are high priority | ✓ — helps the AI usually get it right | ✓ — **guarantees** it |
| No personal details in summaries | ✓ | ✓ |
| The summary must be useful | ✓ | ✓ |

The prompt makes the AI **usually** right. The code makes the system **always** safe.

---

## Two Ways to Handle a Content Problem

When a rule fails, you can either **fix** the answer or **flag** it:

| Action | When to use it | Example |
|---|---|---|
| **Fix it automatically** | The correct value is certain | A fire complaint → set priority to "high" |
| **Flag it for review** | A person should decide | A vague summary → mark it for a person to check |

Either way, **record what happened**. A fix that happens silently can hide a problem that keeps recurring.

---

## Step 1 — Write the Content Rules

Create **`app/validation.py`**:

```python
import re

from app.schemas import ComplaintAnalysis

SAFETY_WORDS = ["fire", "smoke", "spark", "shock", "injury", "injured", "bleeding", "flood", "gas leak"]
PHONE_PATTERN = re.compile(r"\b\d{10}\b")
EMAIL_PATTERN = re.compile(r"\S+@\S+\.\S+")


def check_content(analysis: ComplaintAnalysis, complaint_text: str) -> tuple[ComplaintAnalysis, list[str]]:
    flags = []
    text = complaint_text.lower()

    # Rule 1: safety complaints are always high priority
    if any(word in text for word in SAFETY_WORDS) and analysis.priority != "high":
        analysis.priority = "high"
        flags.append("priority_raised_for_safety")

    # Rule 2: no personal details in the summary
    if PHONE_PATTERN.search(analysis.summary) or EMAIL_PATTERN.search(analysis.summary):
        analysis.summary = "Summary removed: it contained personal details."
        flags.append("personal_details_removed")

    # Rule 3: the summary must say something
    if len(analysis.summary.split()) < 3:
        flags.append("summary_too_short")

    return analysis, flags
```

### The three rules

| Rule | How it works | Action |
|---|---|---|
| **1 — Safety** | If the complaint mentions a safety word and the priority isn't "high", raise it | **Fix** + flag |
| **2 — Personal details** | If the summary contains a 10-digit number or an email address, replace it | **Fix** + flag |
| **3 — Useful summary** | If the summary has fewer than 3 words | **Flag** for review |

### New tool: regular expressions

`re.compile(r"\b\d{10}\b")` is a **regular expression** — a pattern for finding text.

| Pattern | Means |
|---|---|
| `\d{10}` | Exactly 10 digits in a row — like an Indian mobile number |
| `\b` | A word boundary — so it doesn't match part of a longer number |
| `\S+@\S+\.\S+` | Some text, then `@`, then text, a dot, more text — the shape of an email address |

You don't need to master regular expressions now — just know they're a precise way to search text for patterns.

### What `check_content` returns

The function returns **two things**:

- The answer — possibly **corrected**
- A list of **flags** — short labels saying what was changed or needs checking

An empty list means nothing was wrong.

---

## Step 2 — Use It in the Endpoint

After the AI's answer passes schema validation, run the content checks:

```python
from app.validation import check_content

analysis, usage = call_ai(complaint.text, complaint.location, KNOWN_ISSUES)
analysis, flags = check_content(analysis, complaint.text)
needs_review = bool(flags)
```

`needs_review` is `True` whenever **any** rule was triggered. It's returned in your `AnalysisResponse`, so the helpdesk app can show those complaints to a person first.

---

## Step 3 — Test the Rules Without the AI

Create **`try_content.py`**:

```python
from app.schemas import ComplaintAnalysis
from app.validation import check_content

cases = [
    ("Sparks coming from the switchboard in my room",
     ComplaintAnalysis(category="hostel", priority="low", summary="Sparks from switchboard in room.")),
    ("Refund not received, call me on 9876543210",
     ComplaintAnalysis(category="fees", priority="medium", summary="Call 9876543210 about refund.")),
    ("The fan in Room 204 is broken",
     ComplaintAnalysis(category="classroom", priority="low", summary="Fan.")),
    ("The hostel Wi-Fi has been down since morning",
     ComplaintAnalysis(category="wifi", priority="medium", summary="Hostel Wi-Fi down since morning.")),
]

for text, analysis in cases:
    result, flags = check_content(analysis, text)
    print(f"{result.priority:<7} {result.summary:<48} {flags}")
```

Run `python try_content.py`:

```text
high    Sparks from switchboard in room.                 ['priority_raised_for_safety']
medium  Summary removed: it contained personal details.  ['personal_details_removed']
low     Fan.                                             ['summary_too_short']
medium  Hostel Wi-Fi down since morning.                 []
```

Each rule fires exactly where it should — and the normal complaint passes untouched.

---

## Know the Limits of Simple Rules

Keyword and pattern rules are fast, free and predictable. But they're not perfect:

| Limitation | Example | How to reduce it |
|---|---|---|
| **Misses** — a risk described without the keywords | *"The wire near the bed is melting"* | Add words over time; review flagged and complained-about cases |
| **False alarms** — a keyword used harmlessly | *"The fire safety poster is torn"* → raised to high | Acceptable: a false alarm costs a minute; a missed fire costs far more |
| **Other languages** | A safety complaint written in Tamil | Add words in each language your users write in |
| **Other personal details** | A roll number like `21CS042` | Add patterns for the formats your college uses |

That's the trade-off from **Classification Metrics** (Week 9): for safety, choose **recall** — catch every real risk — and accept some false alarms.

Keep a list of real cases the rules missed or got wrong, and add them to your test complaints. Over time, the rules get better.

---

## Quick Recap

- **Content validation** checks that a correctly shaped answer actually **makes sense**
- Rules that must **never** fail belong in **code**, even if the prompt also mentions them
- For each problem, either **fix** it automatically (when the right value is certain) or **flag** it for review
- `check_content` raises safety complaints to high, removes personal details from summaries and flags vague summaries
- Return a list of **flags**, and set `needs_review` when any rule fires
- Simple rules miss some cases and cause some false alarms — for safety, prefer false alarms, and improve the rules over time

> **Interview tip:** If asked how you'd make an LLM feature safe, explain that prompt instructions make the model usually right, but rules that must always hold — like escalating safety issues or stripping personal data — are enforced in deterministic code after the model responds, either fixing the output or flagging it for human review. Mentioning that you favour false alarms over misses for safety rules shows good judgement.

---

## What Is Next

You can now detect every kind of failure — from the API and from the answer. The next step is deciding what to do about it. The next section, **Retry Logic**, starts with **when to retry**.
