# Schema Validation

---

At an airport, your bag goes through a scanner even though you packed it yourself and you know what's inside. The scanner doesn't assume — it **checks every bag**, every time, because the one time something's wrong is the time that matters.

Your backend needs the same habit with AI answers. Structured outputs make the AI's JSON **very likely** to be correct. But "very likely" isn't "always":

- The model might **refuse** to answer
- The answer might be **cut off** by `max_tokens`
- The summary might be **longer** than your limit, because the API doesn't enforce it (**Pydantic Schemas**)
- There might be **no text** at all

Any of these, unchecked, means your code tries to use data that isn't there — and the student gets a **500 Internal Server Error**.

**Schema validation** means checking that the AI's answer has the **right shape** before you use it — and handling it cleanly when it doesn't.

---

## Two Kinds of Output Check

| | Schema validation (this topic) | Content validation (next topic) |
|---|---|---|
| **Question** | Is the answer the right **shape**? | Does the answer make **sense**? |
| **Checks** | Finished normally? Valid JSON? Right keys, types, allowed values, lengths? | Safety rules, personal details, sensible summary |
| **Example failure** | `{"category": "wifi", "prio` — cut off | Priority "low" for "sparks from the switchboard" |

Shape first. There's no point checking whether the priority makes sense if there's no priority.

---

## The Three Checks

Every AI answer goes through three checks, in order:

```text
AI answer arrives
      ↓
Check 1: Did the model finish normally?    stop_reason = refusal / max_tokens? ✗
      ↓
Check 2: Is there any text?                empty? ✗
      ↓
Check 3: Does it match the schema?         Pydantic says no? ✗
      ↓
Use it ✓
```

### Check 1 — Did the model finish normally?

Every response has a `stop_reason`:

| `stop_reason` | Meaning | Usable? |
|---|---|---|
| `end_turn` | Finished normally | ✓ Continue checking |
| `max_tokens` | Cut off at the limit — JSON may be incomplete | ✗ |
| `refusal` | Declined to answer — output may not match the schema | ✗ |

### Check 2 — Is there any text?

If there are no text blocks at all, there's nothing to parse.

### Check 3 — Does it match the schema?

`ComplaintAnalysis.model_validate_json(text)` reads the JSON **and** checks every field: required keys, allowed values, and the summary's `max_length`. If anything is wrong, it raises a `ValidationError`.

---

## Step 1 — Add the Checks

Update **`app/analyser.py`**:

```python
from anthropic import transform_schema
from pydantic import ValidationError

from app.ai_client import client
from app.config import AI_MODEL
from app.prompts import SYSTEM_PROMPT, build_user_message
from app.schemas import ComplaintAnalysis

ANALYSIS_SCHEMA = transform_schema(ComplaintAnalysis)


class AIOutputError(Exception):
    """The AI replied, but the reply can't be used."""


def call_ai(complaint_text: str, location: str | None, known_issues: list[str]):
    response = client.messages.create(
        model=AI_MODEL,
        max_tokens=1024,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": build_user_message(complaint_text, location, known_issues)}],
        output_config={
            "effort": "low",
            "format": {"type": "json_schema", "schema": ANALYSIS_SCHEMA},
        },
    )

    # Check 1: did the model finish normally?
    if response.stop_reason == "refusal":
        raise AIOutputError("refusal")
    if response.stop_reason == "max_tokens":
        raise AIOutputError("max_tokens")

    # Check 2: is there any text?
    text = "".join(block.text for block in response.content if block.type == "text")
    if not text:
        raise AIOutputError("empty_response")

    # Check 3: does it match the schema?
    try:
        analysis = ComplaintAnalysis.model_validate_json(text)
    except ValidationError:
        raise AIOutputError("invalid_output")

    return analysis, response.usage
```

### What's new

| Part | Why |
|---|---|
| `class AIOutputError(Exception)` | **Your own error type**, meaning: *"the AI replied, but we can't use the reply"* |
| `raise AIOutputError("refusal")` | Stop immediately, with a short reason |
| `except ValidationError:` | Catch Pydantic's detailed error… |
| `raise AIOutputError("invalid_output")` | …and turn it into your own, simple one |

### Why your own error type?

There are now **two different kinds** of failure, and they need different handling:

| Error | Meaning | Example |
|---|---|---|
| `anthropic.APIError` | The **call** failed — no answer at all | Timeout, wrong key, rate limit |
| `AIOutputError` | The call worked, but the **answer** is unusable | Cut-off JSON, refusal |

Having a separate type lets the rest of your code tell them apart — which matters in **When to Retry**.

The short reason (`"refusal"`, `"max_tokens"`, `"invalid_output"`) will be saved in your logs in **SQLite Logging**, so you can count how often each problem happens.

---

## Step 2 — Handle It in the Endpoint

For now, handle both kinds of failure the same way — a clean **503**. (The next topics replace this with retries and a fallback.)

```python
from app.analyser import AIOutputError, call_ai


@app.post("/analyse")
def analyse_complaint(complaint: ComplaintIn):
    try:
        analysis, usage = call_ai(complaint.text, complaint.location, KNOWN_ISSUES)
    except (anthropic.APIError, AIOutputError) as error:
        print("Analysis failed:", type(error).__name__, error)
        raise HTTPException(
            status_code=503,
            detail="The analysis service is temporarily unavailable. Please try again.",
        )

    return analysis
```

Notice that the log line prints the **error type and reason** — never the student's text or the full AI output, which may contain personal details.

---

## Step 3 — Test the Checks Without Spending Money

You can test each check **without** calling the real AI. Create **`try_validation.py`**:

```python
from pydantic import ValidationError

from app.schemas import ComplaintAnalysis

samples = {
    "good": '{"category": "wifi", "priority": "high", "summary": "Hostel Wi-Fi down since morning."}',
    "capital letters": '{"category": "Wifi", "priority": "High", "summary": "Hostel Wi-Fi down."}',
    "cut off": '{"category": "wifi", "prio',
    "unknown category": '{"category": "internet", "priority": "high", "summary": "No internet."}',
    "missing key": '{"category": "wifi", "summary": "No internet."}',
    "summary too long": '{"category": "wifi", "priority": "low", "summary": "' + "x" * 200 + '"}',
}

for name, text in samples.items():
    try:
        result = ComplaintAnalysis.model_validate_json(text)
        print(f"PASS  {name:<17} → {result.category}, {result.priority}")
    except ValidationError as error:
        print(f"FAIL  {name:<17} → {error.errors()[0]['msg']}")
```

Run `python try_validation.py`:

```text
PASS  good              → wifi, high
PASS  capital letters   → wifi, high
FAIL  cut off           → Invalid JSON: EOF while parsing a string at line 1 column 26
FAIL  unknown category  → Input should be 'wifi', 'fees', 'hostel', 'classroom' or 'other'
FAIL  missing key       → Field required
FAIL  summary too long  → String should have at most 150 characters
```

*(Exact messages may vary slightly between Pydantic versions.)*

Notice row 2: `"Wifi"` and `"High"` **pass** — your lowercase validator fixed them, instead of rejecting a correct answer.

---

## Good Habits

| Habit | Why |
|---|---|
| **Check every answer, every time** | The rare failure is the one that breaks production |
| **Check `stop_reason` before parsing** | A cut-off answer explains a parsing failure |
| **Use your own error type** | The rest of the code can tell "no answer" from "bad answer" |
| **Log the reason, not the content** | Counts problems without storing personal details |
| **Never pass unchecked AI output to the client** | The client trusts your API — your API must check the AI |

---

## Quick Recap

- **Schema validation** checks that the AI's answer has the right shape before you use it
- Even with structured outputs, answers can be refused, cut off, empty or break limits the API doesn't enforce
- Three checks, in order: finished normally (`stop_reason`), has text, matches the Pydantic model
- `model_validate_json()` checks keys, types, allowed values and lengths in one step
- Use your own `AIOutputError` so "bad answer" is handled separately from "no answer"
- Test validation with sample JSON — no AI calls, no cost

> **Interview tip:** If asked how you validate LLM output, describe checking the stop reason first — refusals and truncation — then that text exists, then validating against a Pydantic model that enforces keys, enums and lengths, raising a dedicated error type so the caller can retry or fall back. Mention that you test these checks with sample JSON, without calling the model.

---

## Sources

- [Anthropic — Structured outputs: invalid outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

---

## What Is Next

An answer can have a perfect shape and still be **wrong** — "low" priority for a fire, or a phone number in the summary. The next topic covers **content validation**.
