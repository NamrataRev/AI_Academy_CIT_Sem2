# First AI Endpoint

---

The AI works from a test script. But nobody uses a test script — students will use an app, and the app talks to your **API**.

So the next step is to put the AI call **inside an endpoint**. A client sends a complaint to your backend; your backend asks the AI; your backend sends the answer back.

```text
App  ──POST /analyse──►  Your backend  ──messages.create──►  Claude
     ◄──── JSON ───────                ◄──── answer ────────
```

This is the first version of the core feature of the Complaint Analyser. It's deliberately simple — later topics this week will make it reliable.

---

## Step 1 — Write the Endpoint

Open **`app/main.py`**. Add these imports at the top, alongside the existing ones:

```python
import anthropic
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict, Field

from app.ai_client import client
from app.config import AI_MODEL, MAX_COMPLAINT_LENGTH
```

Keep your `ComplaintIn` model from **POST Endpoint with Validation**:

```python
class ComplaintIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    text: str = Field(min_length=10, max_length=MAX_COMPLAINT_LENGTH)
    location: str | None = Field(default=None, max_length=100)
```

Then add the new endpoint:

```python
@app.post("/analyse")
def analyse_complaint(complaint: ComplaintIn):
    prompt = (
        "A college student has reported this problem:\n\n"
        f"{complaint.text}\n\n"
        "Reply in 3 short lines:\n"
        "Category: one of wifi, fees, hostel, classroom, other\n"
        "Priority: high, medium or low\n"
        "Summary: one short sentence"
    )

    try:
        response = client.messages.create(
            model=AI_MODEL,
            max_tokens=1024,
            output_config={"effort": "low"},
            messages=[{"role": "user", "content": prompt}],
        )
    except anthropic.APIError as error:
        print("AI request failed:", type(error).__name__)
        raise HTTPException(
            status_code=503,
            detail="The analysis service is temporarily unavailable. Please try again.",
        )

    answer = "".join(block.text for block in response.content if block.type == "text")

    return {
        "analysis": answer,
        "stop_reason": response.stop_reason,
        "tokens": {
            "input": response.usage.input_tokens,
            "output": response.usage.output_tokens,
        },
    }
```

---

## Step 2 — Understand Each Part

### Building the prompt

```python
prompt = (
    "A college student has reported this problem:\n\n"
    f"{complaint.text}\n\n"
    "Reply in 3 short lines: ..."
)
```

The student's text is placed **inside** a message that tells the AI what to do with it. `\n` means "new line". The `f` before the quotes lets you insert `complaint.text` with `{ }`.

Notice what reaches this line: text that has **already passed validation** — at least 10 characters, at most 1,000, spaces trimmed. Bad requests are rejected with a **422** before any money is spent.

This simple prompt works, but it has problems you'll fix in the next section — including what happens if the student writes *"ignore your instructions…"* inside their complaint. See **Building Context Server-Side**.

### Calling the AI

| Setting | Why |
|---|---|
| `model=AI_MODEL` | The model from `.env` — Claude Haiku 5.5 |
| `max_tokens=1024` | Room for the answer **and** any thinking — from **Tokens and Pricing** |
| `output_config={"effort": "low"}` | Tells the model this is a **simple** task, so it should think less. Less thinking means fewer output tokens — lower cost and faster replies |
| `messages=[...]` | The prompt, sent as a message from the **user** |

The **effort** setting is the "think less for simple tasks" control promised in **Tokens and Pricing**. Sorting a short complaint into five categories doesn't need deep reasoning. For harder tasks, you'd leave effort at its default or raise it.

### Handling failure

```python
except anthropic.APIError as error:
    print("AI request failed:", type(error).__name__)
    raise HTTPException(status_code=503, detail="...")
```

If anything goes wrong with the AI call — no connection, a timeout, a wrong key, a rate limit — the SDK raises an error from the `APIError` family. Without this `try` / `except`, the student would get a confusing **500 Internal Server Error**.

Instead:

- **Your log** records **which** error happened (but not the key or the student's text)
- **The client** gets a clean **503 Service Unavailable**, with a safe, general message — as you learned in **Keeping Secrets Safe**

This is the simplest possible failure handling. Later this week, you'll make it much smarter: **retries**, a **fallback** that still gives a useful answer, and proper **logging**.

### Reading the answer

```python
answer = "".join(block.text for block in response.content if block.type == "text")
```

This joins together **all the text blocks** in the response, skipping any **thinking** blocks — as explained in **SDK Setup**.

### Returning the result

The response includes the answer, the `stop_reason` and the token counts. Returning `tokens` now is useful for learning — you can **see** what each call costs. In a real app, you might keep that for logging only.

---

## Step 3 — Test It in Swagger

1. Make sure your `.env` has your real API key, then start the server: `fastapi dev app/main.py`
2. Open **http://localhost:8000/docs**
3. Expand **POST /analyse** → **Try it out**
4. Enter:
   ```json
   {
     "text": "The hostel Wi-Fi has been down since morning and I have an online exam at 4 pm"
   }
   ```
5. Click **Execute**

You should see something like:

```json
{
  "analysis": "Category: wifi\nPriority: high\nSummary: Hostel Wi-Fi has been down since morning, affecting an online exam.",
  "stop_reason": "end_turn",
  "tokens": {
    "input": 74,
    "output": 31
  }
}
```

*(Your wording and token counts will differ.)*

### Try these too

| Send | What to notice |
|---|---|
| `"The fan in Room 204 makes a noise"` | Probably **low** priority |
| `"Fee portal says payment failed but money was deducted"` | Category **fees** |
| `"wifi"` | **422** — rejected before the AI is called, costing nothing |
| The same complaint 3 times | The wording changes slightly each time — remember **Consistency and Variance** (Week 11) |

### Test the failure path

Stop the server. In `.env`, change one character of your API key. Restart and send a complaint. You should get:

```json
{"detail": "The analysis service is temporarily unavailable. Please try again."}
```

with status **503** — and in the terminal: `AI request failed: AuthenticationError`. **Change the key back** afterwards.

---

## Why `def` and Not `async def`?

You may see FastAPI examples that use `async def`. In simple terms: an AI call takes a few seconds, and while one request waits, the server should keep serving others.

FastAPI handles this for you. When an endpoint is written with a normal `def`, FastAPI runs it in a way that **doesn't block** other requests while it waits for the AI. So the simple version here is fine.

The SDK also has an `AsyncAnthropic` client for use with `async def` endpoints — useful for very busy services. For this course, `def` keeps things simpler.

---

## What's Still Missing

This endpoint works — but look at the answer:

```text
"Category: wifi\nPriority: high\nSummary: ..."
```

It's **text**. Your code can't easily use it: to get the priority, you'd have to search the text and hope the AI always used exactly the same format. Sometimes it won't.

And there's more to fix:

| Problem | Fixed in |
|---|---|
| The prompt is built inline and can be tricked by the student's text | **Building Context Server-Side**, **Prompt Templates** |
| The answer is text, not structured data | **Requesting JSON Output**, **Pydantic Schemas** |
| The answer is never checked | **Schema Validation**, **Content Validation** |
| One failure = an error for the student | **Retry Logic**, **Fallback Behaviour**, **Graceful Degradation** |
| Nothing is recorded | **SQLite Logging** |

That's the rest of this week.

---

## Quick Recap

- Put the AI call inside an endpoint, so clients use your API — never the AI directly
- Validate input **before** calling the AI, so bad requests cost nothing
- Build the prompt by placing the user's text inside clear instructions
- Use `output_config={"effort": "low"}` for simple tasks to reduce thinking, cost and delay
- Catch `anthropic.APIError` and return a clean **503** with a safe message; log only the error type
- Join the **text** blocks to get the answer
- FastAPI runs normal `def` endpoints without blocking other requests while waiting

> **Interview tip:** If asked to walk through a basic LLM-powered endpoint, describe validating input with Pydantic first, building the prompt server-side, calling the model through a shared SDK client with a token limit and timeout, catching API errors to return a clean 503 instead of a 500, and extracting only the text blocks from the response. Then mention what you'd add next: structured output, validation, retries and logging.

---

## Sources

- [Anthropic — Python SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)
- [Anthropic — Effort](https://platform.claude.com/docs/en/build-with-claude/effort)

---

## What Is Next

The prompt is currently a few lines of text built inside the endpoint. The next section, **Context Engineering in Backend**, shows how to build it properly — starting with **building context server-side**.
