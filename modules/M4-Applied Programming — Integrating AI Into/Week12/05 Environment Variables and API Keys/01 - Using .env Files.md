# Using .env Files

---

To use an AI service, your backend needs an **API key** — a long secret code that proves the request comes from your account. Every request made with that key is **charged to your account**.

The easiest thing to do is paste it straight into your code:

```python
API_KEY = "sk-ant-api03-Xy7...long-secret..."   # ❌ never do this
```

It works — but now the key is inside your code. Anyone who sees the file can copy it: a classmate you share it with, a screenshot in a group chat, a project uploaded to GitHub. Automated bots constantly scan public code for keys like this, and can start using one within minutes.

The standard solution is to keep secrets **outside** your code, in a separate file called **`.env`**.

---

## What Are Environment Variables?

An **environment variable** is a named value that lives **outside** your program, which your program can read when it runs.

Think of a **hotel room safe**. Your valuables (the secrets) are kept in the safe, not left on the table. When you need them, you open the safe. The room (your code) can be shown to anyone — the valuables aren't lying around in it.

| In your code | In the environment |
|---|---|
| `os.getenv("ANTHROPIC_API_KEY")` | `ANTHROPIC_API_KEY=sk-ant-...` |
| Says **where** to find the value | Holds the **actual** value |

Your code only ever contains the **name** of the secret — never the secret itself.

---

## What Is a .env File?

A **`.env` file** is a simple text file that holds environment variables for one project, one per line:

```text
ANTHROPIC_API_KEY=sk-ant-your-key-here
APP_ENV=development
```

A small library called **python-dotenv** reads this file when your app starts and makes each line available to your code.

---

## Step 1 — Install python-dotenv

With your virtual environment active:

```bash
pip install python-dotenv
pip freeze > requirements.txt
```

*(It may already be installed as part of `fastapi[standard]` — installing it directly makes sure it's listed in your requirements.)*

---

## Step 2 — Create the .env File

In the **main project folder** (next to `requirements.txt`, **not** inside `app/`), create a file named exactly **`.env`**:

```text
# Secrets — never share this file
ANTHROPIC_API_KEY=sk-ant-your-key-here

# Settings
APP_ENV=development
MAX_COMPLAINT_LENGTH=1000
```

Rules for writing it:

| Rule | Right | Wrong |
|---|---|---|
| `NAME=value`, no spaces around `=` | `APP_ENV=development` | `APP_ENV = development` |
| Names in CAPITALS by convention | `MAX_COMPLAINT_LENGTH` | `maxComplaintLength` |
| No quotes needed for simple values | `APP_ENV=development` | — |
| Lines starting with `#` are comments | `# Settings` | — |

You don't have a real AI key yet — you'll create one in **SDK Setup** (Week 13). For now, the placeholder `sk-ant-your-key-here` is fine.

> **Windows tip:** create the file in **VS Code** (**New File** → `.env`). Notepad sometimes saves it as `.env.txt`, which won't be found.

Your project now looks like this:

```text
complaint-analyser/
├── .venv/
├── .env                ← NEW — secrets and settings
├── app/
│   ├── __init__.py
│   └── main.py
└── requirements.txt
```

---

## Step 3 — Load the Settings in One Place

Create a new file, **`app/config.py`**:

```python
import os

from dotenv import load_dotenv

load_dotenv()

ANTHROPIC_API_KEY = os.getenv("ANTHROPIC_API_KEY")
APP_ENV = os.getenv("APP_ENV", "development")
MAX_COMPLAINT_LENGTH = int(os.getenv("MAX_COMPLAINT_LENGTH", "1000"))

if not ANTHROPIC_API_KEY:
    raise RuntimeError("ANTHROPIC_API_KEY is missing. Add it to your .env file.")
```

| Line | What it does |
|---|---|
| `load_dotenv()` | Reads the `.env` file and loads each line as an environment variable |
| `os.getenv("ANTHROPIC_API_KEY")` | Gets the value; returns `None` if it isn't set |
| `os.getenv("APP_ENV", "development")` | Gets the value, or uses `"development"` if it isn't set |
| `int(os.getenv(...))` | Environment variables are always **text** — convert numbers yourself |
| `if not ANTHROPIC_API_KEY: raise ...` | Stop immediately, with a clear message, if the key is missing |

### Why stop if the key is missing?

Without that check, the app would start normally — and only fail later, on the first real request, with a confusing error. **Failing early with a clear message** saves a lot of debugging time.

### Why one config file?

Every setting is read in **one place**. If a setting's name changes, you change one file — not every file that uses it.

---

## Step 4 — Use the Settings

Any file can now import the settings. Update the `/health` endpoint in `app/main.py` to show that they loaded:

```python
from app.config import ANTHROPIC_API_KEY, APP_ENV, MAX_COMPLAINT_LENGTH


@app.get("/health")
def health():
    return {
        "status": "ok",
        "environment": APP_ENV,
        "max_complaint_length": MAX_COMPLAINT_LENGTH,
        "ai_key_loaded": ANTHROPIC_API_KEY is not None,
    }
```

Notice the last line. It returns **whether** the key loaded — `true` or `false` — **never the key itself**.

You can also use the setting in your model, instead of typing `1000` by hand:

```python
text: str = Field(min_length=10, max_length=MAX_COMPLAINT_LENGTH)
```

Now the limit can be changed in `.env` without touching the code.

---

## Step 5 — Check It Works

1. Restart the server: stop it with **Ctrl + C**, then `fastapi dev app/main.py`
   *(Changes to `.env` are only read when the app starts.)*
2. Visit `http://localhost:8000/health`:
   ```json
   {
     "status": "ok",
     "environment": "development",
     "max_complaint_length": 1000,
     "ai_key_loaded": true
   }
   ```
3. **Test the safety check:** rename `.env` to `env-backup` and restart. The server stops with:
   ```text
   RuntimeError: ANTHROPIC_API_KEY is missing. Add it to your .env file.
   ```
4. Rename it back to `.env` and restart.

---

## Step 6 — Create a .env.example File

Other people working on the project need to know **which** settings exist — without seeing your values. Create **`.env.example`** in the same folder:

```text
# Copy this file to .env and fill in your own values
ANTHROPIC_API_KEY=
APP_ENV=development
MAX_COMPLAINT_LENGTH=1000
```

| File | Contains | Shared? |
|---|---|---|
| `.env` | Your **real** secrets | **Never** |
| `.env.example` | The setting **names**, with secrets left blank | Yes — it's a template |

A new team member copies `.env.example` to `.env` and fills in their own key.

**Important:** `.env` must never be shared or uploaded. In **.gitignore and Secrets**, you'll make sure Git ignores it automatically.

---

## What Goes in .env?

| Put in .env | Keep in code |
|---|---|
| API keys and passwords | Business rules — like the list of categories |
| Settings that differ between your laptop and a live server | Settings that are the same everywhere |
| Limits you may want to adjust without changing code | Anything that isn't secret and rarely changes |

---

## Quick Recap

- Never put API keys or passwords directly in your code
- **Environment variables** hold values outside your code; your code only contains their names
- A **`.env`** file stores a project's environment variables; **python-dotenv** loads it
- Read all settings in one place — `app/config.py` — and convert numbers from text
- Stop the app early with a clear message if a required secret is missing
- Never return or print a secret — report only whether it loaded
- Share a **`.env.example`** template; never share `.env`

> **Interview tip:** If asked how you manage API keys in a backend, say you keep them in environment variables — loaded from a `.env` file in development — read them through a single config module, fail fast with a clear error if one is missing, and share only a `.env.example` template, never the real file.

---

## What Is Next

A `.env` file keeps a key out of your code. But secrets can still leak in other ways — through logs, error messages, screenshots and shared files. The next topic covers **keeping secrets safe**.
