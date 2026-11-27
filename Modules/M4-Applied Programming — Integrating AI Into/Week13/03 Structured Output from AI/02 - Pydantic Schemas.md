# Pydantic Schemas

---

In the last topic, you wrote a JSON schema by hand. It works — but now the same information lives in **two places**:

- The **JSON schema**, sent to the AI
- Your **Python code**, which reads `result["priority"]` and expects it to be `"high"`, `"medium"` or `"low"`

If someone adds a new category — say `"library"` — to one place and forgets the other, the two drift apart. The AI returns `"library"`, and your code doesn't know what to do with it.

You already know a tool that describes data precisely: **Pydantic**. In **Routing and Pydantic Models**, you used it to describe what users **send in**. This topic uses it to describe what the AI must **send back** — and generates the JSON schema from it automatically. **One definition, used everywhere.**

---

## Three Models, Three Jobs

By the end of this topic, your project will have three Pydantic models. Each has a different job:

| Model | Describes | Used for |
|---|---|---|
| `ComplaintIn` | What the **student** sends in | Checking requests (Week 12) |
| `ComplaintAnalysis` | What the **AI** must return | The schema sent to the AI, and checking its answer |
| `AnalysisResponse` | What **your API** sends back | The response to the app |

```text
Student ──ComplaintIn──► Backend ──schema──► AI
                            ◄──ComplaintAnalysis──
        ◄──AnalysisResponse──
```

Keeping them separate means each one can change without breaking the others.

---

## Step 1 — Create a Schemas File

Move your models into their own file. Create **`app/schemas.py`**:

```python
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, field_validator

from app.config import MAX_COMPLAINT_LENGTH


class ComplaintIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    text: str = Field(min_length=10, max_length=MAX_COMPLAINT_LENGTH)
    location: str | None = Field(default=None, max_length=100)


class ComplaintAnalysis(BaseModel):
    category: Literal["wifi", "fees", "hostel", "classroom", "other"]
    priority: Literal["high", "medium", "low"]
    summary: str = Field(max_length=150, description="One short sentence for the department")

    @field_validator("category", "priority", mode="before")
    @classmethod
    def make_lowercase(cls, value):
        return value.strip().lower() if isinstance(value, str) else value


class AnalysisResponse(BaseModel):
    category: str
    priority: str
    summary: str
    source: Literal["ai", "fallback"]
    needs_review: bool
```

Delete the old `ComplaintIn` from `app/main.py`, and import it from here instead.

### The AI's model, line by line

| Line | Meaning |
|---|---|
| `Literal["wifi", "fees", ...]` | The value **must** be one of these — Pydantic's version of `enum` |
| `Field(max_length=150, ...)` | The summary must be at most 150 characters |
| `description="..."` | A hint for the AI, included in the schema |
| `@field_validator(..., mode="before")` | Runs **before** checking — here, converts `"High"` to `"high"` |

The validator handles the capital-letters problem from **Requesting JSON Output**. Anthropic's documentation notes that enum values may occasionally come back with different capitalisation — so the code quietly fixes it instead of rejecting a correct answer.

### The response model

`AnalysisResponse` adds two fields the AI doesn't produce:

| Field | Meaning |
|---|---|
| `source` | `"ai"` or `"fallback"` — where the answer came from (**Fallback Behaviour**) |
| `needs_review` | `true` if a person should check it |

The app needs these; the AI should never decide them. That's why the AI's model and the API's response model are kept separate.

---

## Step 2 — Generate the JSON Schema

Pydantic can describe any model as a JSON schema. The Anthropic SDK provides a helper, `transform_schema`, that turns a Pydantic model into a schema that **structured outputs accepts**:

```python
from anthropic import transform_schema

from app.schemas import ComplaintAnalysis

ANALYSIS_SCHEMA = transform_schema(ComplaintAnalysis)
```

Print it to see what the AI receives:

```python
import json
print(json.dumps(ANALYSIS_SCHEMA, indent=2))
```

```json
{
  "type": "object",
  "title": "ComplaintAnalysis",
  "properties": {
    "category": {"enum": ["wifi", "fees", "hostel", "classroom", "other"], "title": "Category"},
    "priority": {"enum": ["high", "medium", "low"], "title": "Priority"},
    "summary": {
      "type": "string",
      "description": "One short sentence for the department\n\n{maxLength: 150}",
      "title": "Summary"
    }
  },
  "additionalProperties": false,
  "required": ["category", "priority", "summary"]
}
```

*(The exact layout may differ slightly.)*

### Notice what happened to `max_length`

Look at the `summary` description. Anthropic's structured outputs **don't support** length limits like `maxLength` in schemas. So `transform_schema` **moves the limit into the description** — as a hint for the AI — instead of sending an unsupported rule that would cause an error.

That means the API **won't enforce** the 150-character limit. The AI will usually respect the hint, but your code must still **check** it. You'll do that in **Schema Validation** — and Pydantic will do the check for you.

**Lesson:** a schema sent to an AI is a **strong request**, not a full guarantee. Your Pydantic model is the final check.

---

## Step 3 — Use It in the AI Call

Create **`app/analyser.py`** — a file that holds everything about talking to the AI:

```python
from anthropic import transform_schema

from app.ai_client import client
from app.config import AI_MODEL
from app.prompts import SYSTEM_PROMPT, build_user_message
from app.schemas import ComplaintAnalysis

ANALYSIS_SCHEMA = transform_schema(ComplaintAnalysis)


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

    text = "".join(block.text for block in response.content if block.type == "text")
    analysis = ComplaintAnalysis.model_validate_json(text)
    return analysis, response.usage
```

| Line | What it does |
|---|---|
| `ANALYSIS_SCHEMA = transform_schema(...)` | Generated **once**, when the app starts |
| `"schema": ANALYSIS_SCHEMA` | The same Pydantic model drives what the AI must return |
| `ComplaintAnalysis.model_validate_json(text)` | Reads the JSON **and** checks it against the model in one step |
| `return analysis, response.usage` | A checked `ComplaintAnalysis` object, plus token counts |

Now your code uses `analysis.priority` — with your editor's autocomplete — instead of `result["priority"]`.

### A shortcut you may see

The SDK also has a shortcut, `client.messages.parse(..., output_format=ComplaintAnalysis)`, which does the schema and the parsing for you and returns `response.parsed_output`.

This course uses the longer form on purpose: it lets you **see and control every step** — which you'll need in the next topic, when things go wrong.

---

## Adding a Category Later

Suppose the college wants a new category, `"library"`. With one shared model, the change is:

```text
1. Add "library" to the Literal in ComplaintAnalysis
2. Add a definition of "library" to SYSTEM_PROMPT
3. Bump PROMPT_VERSION
4. Test with your fixed set of complaints
```

The schema sent to the AI updates **automatically**. There's no second copy to forget.

---

## Quick Recap

- Use one Pydantic model to define what the AI must return — and generate the JSON schema from it
- Keep three separate models: what users send in, what the AI returns, and what your API returns
- `Literal[...]` restricts a field to fixed values; a `mode="before"` validator can tidy values, like lowercasing
- `transform_schema()` turns a Pydantic model into a schema that structured outputs accepts
- Unsupported rules, like `max_length`, are moved into descriptions — the API won't enforce them, so your code must check
- `model_validate_json()` reads and checks the AI's JSON in one step
- One definition means adding a category is a small, safe change

> **Interview tip:** If asked how you define the expected output of an LLM, describe a Pydantic model as the single source of truth — used to generate the JSON schema for structured outputs and to validate the response — with separate models for input, model output and API response. Mentioning that some schema constraints aren't enforced by the API, so you still validate locally, shows real experience.

---

## Sources

- [Anthropic — Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

---

## What Is Next

`model_validate_json()` will raise an error if the AI's answer doesn't fit. Right now, nothing catches it. The next section, **Output Validation**, starts with **schema validation** — checking every answer and handling every way it can go wrong.
