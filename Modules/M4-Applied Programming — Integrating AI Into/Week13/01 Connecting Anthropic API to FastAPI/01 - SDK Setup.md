# SDK Setup

---

To use an AI model from your backend, your code has to send a request to the AI provider's API: the right address, the right headers, the API key, the JSON body — and then read the JSON that comes back and handle any errors.

You **could** write all of that by hand. But AI providers offer a ready-made library that does it for you, called an **SDK** (Software Development Kit).

Think of a **TV remote**. You could, in theory, open the TV and connect wires to change the channel. The remote gives you simple buttons for the same thing. An SDK is the remote for an API: instead of building HTTP requests yourself, you call simple Python functions.

This topic sets up Anthropic's Python SDK in your Complaint Analyser project and makes your first real AI call.

---

## Step 1 — Get an API Key

1. Go to the **Claude Console** at **platform.claude.com** and create an account
2. Open **Billing** and add credits to your account (new accounts may receive a small amount of free credit to start)
3. **Set a spending limit** — as you learned in **Keeping Secrets Safe**. Choose an amount you're comfortable with
4. Open **API Keys** → **Create Key**, and give it a clear name, like `complaint-analyser-dev`
5. **Copy the key immediately** — you may not be able to view it again

Console screens change from time to time, so the exact menu names may differ slightly.

Treat the key exactly like a password. Don't paste it into chats, documents or screenshots.

---

## Step 2 — Put the Key in .env

Open your **`.env`** file and replace the placeholder from **Using .env Files** with your real key. Add a setting for the model too:

```text
# Secrets — never share this file
ANTHROPIC_API_KEY=sk-ant-...your-real-key...

# Settings
APP_ENV=development
MAX_COMPLAINT_LENGTH=1000
AI_MODEL=claude-haiku-5-5
```

`claude-haiku-5-5` is the ID for **Claude Haiku 5.5** — Anthropic's small, fast model, built for tasks like classification and extraction. Exactly the kind of task the Complaint Analyser does, as you decided in **AI Call as Design Decision**.

Keeping the model name in `.env` means you can change it in **one place**, deliberately, after testing — never by accident.

Also add `AI_MODEL=claude-haiku-5-5` to **`.env.example`** (it's not secret).

---

## Step 3 — Install the SDK

With your virtual environment active:

```bash
pip install anthropic
pip freeze > requirements.txt
```

The SDK needs **Python 3.10 or newer** — the same as you set up in **Setup and Project Structure**.

---

## Step 4 — Read the Model Setting

Open **`app/config.py`** and add one line for the model:

```python
import os

from dotenv import load_dotenv

load_dotenv()

ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
AI_MODEL = os.getenv("AI_MODEL", "claude-haiku-5-5")
APP_ENV = os.getenv("APP_ENV", "development")
MAX_COMPLAINT_LENGTH = int(os.getenv("MAX_COMPLAINT_LENGTH", "1000"))

if not ANTHROPIC_API_KEY:
    raise RuntimeError("ANTHROPIC_API_KEY is missing. Add it to your .env file.")
```

---

## Step 5 — Create the AI Client in One Place

Create a new file, **`app/ai_client.py`**:

```python
from anthropic import Anthropic

from app.config import ANTHROPIC_API_KEY

client = Anthropic(
    api_key=ANTHROPIC_API_KEY,
    timeout=20.0,      # give up on a single attempt after 20 seconds
    max_retries=2,     # the SDK retries some failures automatically
)
```

| Line | What it does |
|---|---|
| `Anthropic(...)` | Creates a **client** — the object your code uses to talk to the API |
| `api_key=ANTHROPIC_API_KEY` | Uses the key from `.env` — never typed in the code |
| `timeout=20.0` | Stop waiting for a single attempt after 20 seconds |
| `max_retries=2` | If certain errors happen, try again up to 2 more times |

### Why set a timeout?

AI calls are slow compared to normal code — usually a few seconds. Occasionally, one gets stuck. Without a limit, the SDK's default wait is **10 minutes**. That means a student could stare at a loading screen for 10 minutes before getting an error.

A **timeout** says: *"if there's no answer within 20 seconds, give up and tell me."* Then your backend can do something useful instead — like the **fallback** you'll build later this week. You'll learn when retrying is worth it in **When to Retry**.

### Why one client file?

Every part of the app imports the **same** client, with the **same** settings. Change the timeout once, and it applies everywhere.

Your project now looks like this:

```text
complaint-analyser/
├── .env
├── .env.example
├── .gitignore
├── app/
│   ├── __init__.py
│   ├── ai_client.py    ← NEW
│   ├── config.py
│   └── main.py
└── requirements.txt
```

---

## Step 6 — Make Your First AI Call

Before connecting the AI to an endpoint, test it on its own. Create **`test_ai.py`** in the main project folder:

```python
from app.ai_client import client
from app.config import AI_MODEL

response = client.messages.create(
    model=AI_MODEL,
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "In one sentence, what is a backend?"},
    ],
)

for block in response.content:
    if block.type == "text":
        print("Answer:", block.text)

print("Stop reason:", response.stop_reason)
print("Tokens used:", response.usage.input_tokens, "in,", response.usage.output_tokens, "out")
```

| Part | What it does |
|---|---|
| `client.messages.create(...)` | Sends a request to the AI and waits for the answer |
| `model=AI_MODEL` | Which model to use |
| `max_tokens=1024` | The output limit — from **Tokens and Pricing** |
| `messages=[...]` | The conversation; here, one message from the **user** |
| `response.content` | The parts of the answer — a list of **blocks** |
| `if block.type == "text"` | Keep only the **text** blocks |
| `response.stop_reason` | Why the model stopped — normally `end_turn`; `max_tokens` means it was cut off |
| `response.usage` | The exact tokens used — what you're billed for |

Run it:

```bash
python test_ai.py
```

You should see something like:

```text
Answer: A backend is the server-side part of an application that handles data, business logic and communication with other services.
Stop reason: end_turn
Tokens used: 22 in, 85 out
```

*(Your wording and token counts will be different — that's normal.)*

### Why read only the "text" blocks?

The answer isn't always a single piece of text. Current Claude models can **think** before answering, and that thinking can appear as a separate **thinking** block in `response.content` — sometimes before the text. Code that just takes "the first block" can break. Looping and keeping only `type == "text"` always works.

This is also why the output token count may be **higher** than the short answer suggests: thinking tokens are counted and billed as output, as you saw in **Tokens and Pricing**.

---

## Common Errors

| Error | What it means | Fix |
|---|---|---|
| `AuthenticationError: 401 ... invalid x-api-key` | The key is wrong, revoked or missing | Check `.env`; make sure you restarted after editing it; create a new key if needed |
| `BadRequestError: 400` mentioning **credit balance** | Your account has no credit | Add credits in **Billing** |
| `NotFoundError: 404` mentioning the **model** | The model name is wrong | Check `AI_MODEL` in `.env` |
| `BadRequestError: 400` mentioning **temperature** | Some current models don't accept a custom `temperature` | Remove the `temperature` setting |
| `RateLimitError: 429` | Too many requests too fast | Wait and try again — covered in **Retry Logic** |
| `APIConnectionError` / `APITimeoutError` | Couldn't reach the API, or no answer in time | Check your internet connection; try again |
| `ModuleNotFoundError: No module named 'anthropic'` | SDK not installed in this environment | Activate `.venv`, then `pip install anthropic` |

Notice how these match the status codes from **HTTP Methods and Status Codes**: 4xx means **your request** needs fixing; 429 and 5xx may succeed if you try again later.

---

## Quick Recap

- An **SDK** is a ready-made library for calling an API — like a remote control for it
- Get an API key from the Claude Console, set a spending limit, and keep the key in `.env`
- Keep the model name in `.env` too, so it's changed deliberately and in one place
- Install with `pip install anthropic`; create **one** client in `app/ai_client.py`
- Always set a **timeout** — the default wait is far too long for a user-facing app
- Call the AI with `client.messages.create(model=..., max_tokens=..., messages=[...])`
- Read only the **text** blocks from `response.content`, and check `stop_reason` and `usage`

> **Interview tip:** If asked how you'd connect a backend to an LLM, describe using the provider's SDK with a single shared client created at startup — API key and model name from environment variables, a short timeout and limited retries — and reading the text blocks, stop reason and token usage from each response.

---

## Sources

- [Anthropic — Python SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)
- [Anthropic — Claude Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview)

---

## What Is Next

The AI works from a test script. The next topic puts it where it belongs — inside your API: your **first AI endpoint**.
