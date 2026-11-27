# Requesting JSON Output

---

Right now, the AI answers like this:

```text
Category: wifi
Priority: high
Summary: Hostel Wi-Fi down since morning, affecting an online exam.
```

A person can read that easily. But your backend needs to **use** it — to save the priority, route the complaint to the right department, and sort the queue. To get the priority, your code would have to search the text for "Priority:", then read what comes after it.

That works — until the AI writes `**Priority:** High`, or `Priority – high`, or adds a friendly *"Here's my analysis:"* line at the top. Then your code breaks.

Programs need data in a fixed, **structured** format — and as you learned in **JSON and APIs**, that format is **JSON**:

```json
{
  "category": "wifi",
  "priority": "high",
  "summary": "Hostel Wi-Fi down since morning, affecting an online exam."
}
```

This topic shows two ways to get JSON from an AI — and why one is much more reliable.

---

## Way 1 — Just Ask for JSON in the Prompt

The simplest approach: add a line to the instructions.

```text
Reply ONLY with JSON in this format:
{"category": "...", "priority": "...", "summary": "..."}
```

Then read it with `json.loads()`. This **usually** works. But "usually" causes real problems:

| What the AI sometimes does | What happens in your code |
|---|---|
| Adds a sentence before the JSON — *"Sure! Here's the analysis:"* | `json.loads()` fails |
| Wraps the JSON in a code block with ` ```json ` | `json.loads()` fails |
| Uses a different key — `"urgency"` instead of `"priority"` | Your code can't find the priority |
| Invents a category — `"internet"` instead of `"wifi"` | The complaint goes to no department |
| Writes `"High"` instead of `"high"` | Your comparisons fail |

Each of these might happen once in 50 or 100 calls. At 1,000 complaints a day, that's **10 to 20 broken requests every day**.

---

## Way 2 — Structured Outputs

Modern AI APIs offer a better option: you give the API a **JSON schema** — a precise description of the JSON you want — and the API **makes sure** the answer follows it.

Anthropic calls this **structured outputs**. The model's answer is restricted while it's being written, so it can only produce JSON that fits your schema: the right keys, the right types, and only the values you allow.

Think of the difference between asking someone to *"write your date of birth"* on blank paper — and giving them a form with three boxes: **DD / MM / YYYY**. The form makes the wrong format almost impossible.

### What a JSON schema looks like

```python
ANALYSIS_SCHEMA = {
    "type": "object",
    "properties": {
        "category": {"type": "string", "enum": ["wifi", "fees", "hostel", "classroom", "other"]},
        "priority": {"type": "string", "enum": ["high", "medium", "low"]},
        "summary": {"type": "string"},
    },
    "required": ["category", "priority", "summary"],
    "additionalProperties": False,
}
```

| Part | Meaning |
|---|---|
| `"type": "object"` | The answer is a JSON object `{ }` |
| `"properties"` | The keys it can have, and the type of each |
| `"enum": [...]` | The value **must** be one of these — no invented categories |
| `"required"` | These keys must always be present |
| `"additionalProperties": False` | No extra keys allowed — required by Anthropic's structured outputs |

### Sending the schema

The schema goes in `output_config`, alongside the `effort` setting you already use:

```python
import json

from app.ai_client import client
from app.config import AI_MODEL
from app.prompts import SYSTEM_PROMPT, build_user_message

response = client.messages.create(
    model=AI_MODEL,
    max_tokens=1024,
    system=SYSTEM_PROMPT,
    messages=[{
        "role": "user",
        "content": build_user_message(complaint.text, complaint.location, KNOWN_ISSUES),
    }],
    output_config={
        "effort": "low",
        "format": {"type": "json_schema", "schema": ANALYSIS_SCHEMA},
    },
)

text = "".join(block.text for block in response.content if block.type == "text")
result = json.loads(text)

print(result["priority"])   # high
```

| Line | What it does |
|---|---|
| `"format": {"type": "json_schema", "schema": ...}` | Tells the API: the answer must match this schema |
| `text = "".join(...)` | Collects the text blocks — the JSON arrives as text |
| `json.loads(text)` | Turns the JSON text into a Python dictionary |
| `result["priority"]` | Use the value directly — no searching through text |

You don't need to put "reply in JSON" in the prompt any more — the schema does that job.

---

## Prompt-Only vs Structured Outputs

| | Asking in the prompt | Structured outputs |
|---|---|---|
| **Valid JSON** | Usually | Yes, in normal cases |
| **Right keys** | Usually | Yes — enforced by the schema |
| **Only allowed values** | Usually | Yes — `enum` restricts them |
| **Extra text around the JSON** | Sometimes | No |
| **Works with any model** | Yes | Supported on current Claude models |

**Rule:** whenever your code needs to **use** the AI's answer — not just show it to a person — use structured outputs.

---

## "In Normal Cases" — What Can Still Go Wrong?

Structured outputs remove most problems, but Anthropic's documentation is clear that a few situations can still produce an answer that doesn't match:

| Situation | What happens |
|---|---|
| **The model refuses** — e.g. for safety reasons | `stop_reason` is `"refusal"`; the answer may not match the schema |
| **The answer is cut off** by `max_tokens` | `stop_reason` is `"max_tokens"`; the JSON may be incomplete |
| **Capital letters in enum values** | The model may occasionally return `"High"` instead of `"high"` |

Your code must handle these — you'll do that in **Schema Validation**. The golden rule from **JSON and APIs** still applies: **never trust data from outside your code without checking it** — and that includes the AI.

---

## Quick Recap

- Your code needs **structured** answers — JSON with fixed keys and allowed values — not free text
- Asking for JSON in the prompt **usually** works, but fails often enough to break real systems
- **Structured outputs** give the API a **JSON schema**, and the answer is restricted to fit it
- A schema defines the type, the keys, allowed values (`enum`), required keys, and — for Anthropic — `additionalProperties: false`
- Send it in `output_config` as `"format": {"type": "json_schema", "schema": ...}`
- Read the JSON from the text blocks with `json.loads()`
- Refusals, cut-off answers and capital letters can still cause problems — always validate

> **Interview tip:** If asked how you'd get reliable JSON from an LLM, say prompt instructions alone aren't enough at scale, so you'd use the provider's structured outputs feature with a JSON schema — including enums for fixed choices — and still validate the result in code, because refusals and truncated responses can produce output that doesn't match.

---

## Sources

- [Anthropic — Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

---

## What Is Next

Writing a JSON schema by hand is slow and easy to get wrong — and you'd have to keep it in sync with your Python code. The next topic shows how to generate it from a **Pydantic schema** instead.
