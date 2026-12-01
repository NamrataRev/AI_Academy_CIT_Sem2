# Fallback Behaviour

---

When the power goes off at home, the lights don't just stay off. An **inverter** takes over. It can't run everything — maybe not the AC or the geyser — but the fans and lights keep working until the power comes back.

That's a **fallback**: a simpler backup that takes over when the main system fails, so people still get **something useful** instead of nothing.

Right now, when the AI fails — even after retries — your endpoint returns a **503** and the student sees:

> *"The analysis service is temporarily unavailable. Please try again."*

Their complaint isn't saved, isn't sorted and isn't sent anywhere. If the AI service is down for half an hour, **every** complaint in that half hour is lost — including any about a fire or a flood.

This topic adds a fallback, so a complaint is **always** handled — by the AI when it's available, and by simple rules when it isn't.

---

## What Makes a Good Fallback?

| Quality | Meaning |
|---|---|
| **Doesn't depend on the thing that failed** | If the AI is down, the fallback can't use the AI |
| **Simple and reliable** | Plain code that almost can't fail |
| **Safe** | Never makes a dangerous mistake — especially on safety |
| **Honest** | It's clearly marked as a fallback, so people know to check it |
| **Good enough** | Not as good as the AI — but far better than nothing |

---

## Kinds of Fallback

| Fallback | How it works | Good for |
|---|---|---|
| **Rules-based** | Simple keyword rules produce a basic answer | Sorting and routing — like this project |
| **Saved answer** | Reuse a previous answer for the same question | Repeated questions |
| **Simpler model or another provider** | Try a different AI | When a different model is likely to be working |
| **Human queue** | Send the request to a person | When there's no safe automatic answer |
| **Clear message** | Tell the user honestly, and what to do next | When nothing else is possible |

For the Complaint Analyser, a **rules-based** fallback fits well: the job is to sort a complaint into one of five categories — something simple keywords can do reasonably well — plus a **human review** flag, so a person checks every fallback result.

---

## Step 1 — Write the Fallback

Create **`app/fallback.py`**:

```python
from app.schemas import ComplaintAnalysis
from app.validation import SAFETY_WORDS

CATEGORY_KEYWORDS = {
    "wifi": ["wifi", "wi-fi", "internet", "network"],
    "fees": ["fee", "payment", "refund", "receipt", "portal"],
    "classroom": ["classroom", "projector", "fan", "lab", "bench", "light"],
    "hostel": ["hostel", "warden", "water", "mess", "bathroom"],
}


def fallback_analysis(complaint_text: str) -> ComplaintAnalysis:
    text = complaint_text.lower()

    category = "other"
    for name, words in CATEGORY_KEYWORDS.items():
        if any(word in text for word in words):
            category = name
            break

    priority = "high" if any(word in text for word in SAFETY_WORDS) else "medium"
    summary = complaint_text[:100] + ("..." if len(complaint_text) > 100 else "")

    return ComplaintAnalysis(category=category, priority=priority, summary=summary)
```

### How it works

| Part | What it does |
|---|---|
| `CATEGORY_KEYWORDS` | A list of words for each category |
| The `for` loop | Takes the **first** category with a matching word; if none match, `"other"` |
| `priority = ...` | **High** if a safety word appears — reusing the **same** `SAFETY_WORDS` as **Content Validation** — otherwise **medium** |
| `summary = ...` | The first 100 characters of the complaint, with `...` if it was longer |
| `return ComplaintAnalysis(...)` | The **same type** as the AI's answer — so the rest of your code works unchanged |

### Design choices worth noticing

**The order of categories matters.** `"classroom"` is checked before `"hostel"`, so *"Projector in Room 101"* becomes `classroom`. Order is a simple way to settle words that could fit more than one category.

**Never "low" priority.** The fallback can't judge urgency well, so it defaults to **medium** — and **high** for anything that might be a safety risk. It's safer to over-prioritise than to bury something urgent.

**The same safety words.** If you add a safety word to `validation.py`, the fallback uses it too. One list, no drift.

**The same output type.** Because the fallback returns a `ComplaintAnalysis`, content checks, logging and the response all work on it without any changes.

---

## Step 2 — Use the Fallback in the Endpoint

Update the endpoint in **`app/main.py`**:

```python
import anthropic
from fastapi import FastAPI

from app.analyser import AIOutputError, analyse_with_retry
from app.fallback import fallback_analysis
from app.schemas import AnalysisResponse, ComplaintIn
from app.validation import check_content

app = FastAPI(title="Complaint Analyser API")
KNOWN_ISSUES = ["Planned Wi-Fi maintenance in Block A, 2 pm to 4 pm"]


@app.post("/analyse", response_model=AnalysisResponse)
def analyse_complaint(complaint: ComplaintIn):
    try:
        analysis, usage, attempts = analyse_with_retry(complaint.text, complaint.location, KNOWN_ISSUES)
        source = "ai"
    except (anthropic.APIError, AIOutputError) as error:
        print("AI unavailable, using fallback:", type(error).__name__, error)
        analysis = fallback_analysis(complaint.text)
        source = "fallback"

    analysis, flags = check_content(analysis, complaint.text)
    needs_review = source == "fallback" or bool(flags)

    return AnalysisResponse(**analysis.model_dump(), source=source, needs_review=needs_review)
```

### What changed

| Before | Now |
|---|---|
| AI fails → **503 error** | AI fails → **fallback answer**, status **200** |
| The student must try again | The complaint is handled straight away |
| Nobody knows how often it happens | The log line records the error type |

And two important details:

- **`source = "fallback"`** tells the app — and later your logs — where the answer came from
- **`needs_review = True`** for every fallback answer, so a person checks it

Content checks still run on fallback answers. A phone number in the complaint would appear in the fallback's summary — and `check_content` removes it, just as it does for AI answers.

---

## Step 3 — Test the Fallback

### Test the rules on their own

Create **`try_fallback.py`**:

```python
from app.fallback import fallback_analysis

for text in [
    "Projector in Room 101 is not working",
    "No water in hostel Block B",
    "Fee portal shows payment failed",
    "Library books are torn",
    "Smoke coming from the lab",
]:
    result = fallback_analysis(text)
    print(f"{result.category:<10} {result.priority:<7} {text}")
```

Run `python try_fallback.py`:

```text
classroom  medium  Projector in Room 101 is not working
hostel     medium  No water in hostel Block B
fees       medium  Fee portal shows payment failed
other      medium  Library books are torn
classroom  high    Smoke coming from the lab
```

### Test the fallback in the API

1. Stop the server. In `.env`, change one character of your API key
2. Start the server and send a complaint in Swagger
3. You should get **200**, with `"source": "fallback"` and `"needs_review": true`
4. **Change the key back**

---

## The Fallback Is Not the Plan

A fallback keeps things working — but it's **less accurate** than the AI. It can't read meaning, handle spelling mistakes or understand other languages.

So:

- **Every fallback answer is marked for review** — a person checks it
- **Count how often fallbacks happen** — you'll log this in **SQLite Logging**. A sudden rise means the AI is having trouble
- **Test the fallback regularly** — a backup that's never used often turns out not to work when it's needed

Think of the inverter again: it's useful **because** it's ready when the power cuts. If its battery has quietly died, it's no help at all.

---

## Quick Recap

- A **fallback** is a simpler backup that takes over when the main system fails
- A good fallback doesn't depend on what failed, is simple, safe, honest and good enough
- For sorting complaints, a **rules-based** fallback with **human review** fits well
- Return the **same type** as the AI's answer, so the rest of the code works unchanged
- Default to **medium**, and **high** for safety words — never bury something urgent
- Mark fallback answers with `source="fallback"` and `needs_review=True`
- Count fallbacks and test them regularly

> **Interview tip:** If asked how you'd handle an LLM being unavailable, describe a fallback that doesn't depend on the model — for example, keyword rules returning the same output type — clearly marked as a fallback and sent for human review, with conservative defaults for safety. Mention tracking the fallback rate as an early warning signal.

---

## What Is Next

A fallback handles **one request** when the AI fails. But what about the **whole system** — when the AI is down for an hour, or another part, like logging, breaks? The next topic covers **graceful degradation**.
