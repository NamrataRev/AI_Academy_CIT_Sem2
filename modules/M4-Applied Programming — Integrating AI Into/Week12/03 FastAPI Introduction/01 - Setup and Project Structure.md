# Setup and Project Structure

---

A common first-day problem: a student writes a working program on their laptop, sends it to a friend — and on the friend's laptop it crashes with *"ModuleNotFoundError"*. The friend has a different version of a library, or doesn't have it at all.

Professional projects avoid this with two simple habits:

- Each project gets its **own private set of libraries** — a **virtual environment**
- Each project keeps a **list of the libraries it needs** — a **requirements.txt** file

This topic sets up your FastAPI project with both, step by step, and runs your first server.

---

## What You Need

| Tool | Check it's installed | If not |
|---|---|---|
| **Python 3.10 or newer** | Run `python --version` (Windows) or `python3 --version` (Mac/Linux) | Download from python.org — on Windows, tick **"Add Python to PATH"** during installation |
| **A code editor** | — | **VS Code** is free and widely used |
| **A terminal** | — | Windows: **PowerShell** or **Command Prompt**. Mac/Linux: **Terminal**. VS Code also has one built in (**View → Terminal**) |

In the steps below, **Windows** and **Mac/Linux** commands are shown separately where they differ.

---

## Step 1 — Create a Project Folder

```bash
mkdir complaint-analyser
cd complaint-analyser
```

- `mkdir` makes a new folder
- `cd` moves into it

Everything for this project will live inside this folder.

---

## Step 2 — Create a Virtual Environment

A **virtual environment** is a private space for one project's libraries. Libraries installed here don't affect any other project on your computer.

Think of it like a **separate lunchbox for each day**: what you pack for Monday doesn't get mixed up with Tuesday.

**Windows:**
```bash
python -m venv .venv
```

**Mac/Linux:**
```bash
python3 -m venv .venv
```

This creates a hidden folder called `.venv` containing a private copy of Python.

---

## Step 3 — Activate It

Activating tells your terminal: *"use this project's private Python."*

**Windows (PowerShell):**
```bash
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```bash
.venv\Scripts\activate.bat
```

**Mac/Linux:**
```bash
source .venv/bin/activate
```

**Check it worked:** your terminal line now starts with **`(.venv)`**.

```text
(.venv) C:\Users\you\complaint-analyser>
```

**Remember:** activate the environment **every time** you open a new terminal to work on this project.

> **If PowerShell says "running scripts is disabled":** run this once, then try again:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

---

## Step 4 — Install FastAPI

With the environment active:

```bash
pip install "fastapi[standard]"
```

- `pip` is Python's tool for installing libraries
- `fastapi[standard]` installs FastAPI **plus** the extra tools you need, including the server that runs it (**Uvicorn**) and a handy `fastapi` command
- The quotes are needed on some terminals because of the square brackets

---

## Step 5 — Save the Requirements List

```bash
pip freeze > requirements.txt
```

This creates a file listing **every library and exact version** installed in your environment:

```text
fastapi==0.115.0
pydantic==2.9.2
uvicorn==0.30.6
...
```

*(Your version numbers will probably be different — that's fine.)*

Now anyone can recreate the same setup on their computer with one command:

```bash
pip install -r requirements.txt
```

**Remember:** whenever you install a new library, run `pip freeze > requirements.txt` again.

---

## Step 6 — Create the Project Structure

Create this structure of folders and files:

```text
complaint-analyser/
├── .venv/              ← virtual environment (created in Step 2)
├── app/
│   ├── __init__.py     ← empty file; marks "app" as a Python package
│   └── main.py         ← your FastAPI application
└── requirements.txt    ← list of libraries (created in Step 5)
```

In VS Code: right-click in the file explorer → **New Folder** → `app`. Then inside `app`, **New File** → `__init__.py` (leave it empty), and **New File** → `main.py`.

### Why this structure?

| Item | Purpose |
|---|---|
| `.venv/` | This project's private libraries — **never** shared or uploaded |
| `app/` | All your application code in one place |
| `__init__.py` | Tells Python `app` is a package, so files inside can import each other later |
| `main.py` | The starting point of your API |
| `requirements.txt` | The shopping list for recreating the setup |

As the project grows in Week 13, you'll add more files inside `app/` — for example, one for talking to the AI and one for logging. Keeping code in `app/` stops the project folder becoming cluttered.

Later this week, you'll also add a `.env` file for secret keys (**Using .env Files**) and a `.gitignore` file (**.gitignore and Secrets**).

---

## Step 7 — Write Your First App

Open `app/main.py` and type:

```python
from fastapi import FastAPI

app = FastAPI(title="Complaint Analyser API")


@app.get("/")
def home():
    return {"message": "Complaint Analyser API is running"}
```

| Line | What it does |
|---|---|
| `from fastapi import FastAPI` | Brings in the FastAPI library |
| `app = FastAPI(...)` | Creates your application, with a title |
| `@app.get("/")` | Says: "when a **GET** request arrives at the path `/`, run the function below" |
| `def home():` | The function that handles the request |
| `return {...}` | The response — FastAPI turns this Python dictionary into **JSON** automatically |

You'll learn how routes like `@app.get("/")` work in the next topic.

---

## Step 8 — Run the Server

In the terminal, from the `complaint-analyser` folder, with `(.venv)` showing:

```bash
fastapi dev app/main.py
```

You should see something like:

```text
 Server started at http://127.0.0.1:8000
 Documentation at http://127.0.0.1:8000/docs
```

`127.0.0.1` is the same as **localhost** — your own computer.

**Dev mode** watches your files: when you save a change, the server **restarts automatically**.

To **stop** the server: press **Ctrl + C** in the terminal.

---

## Step 9 — Check It Works

1. Open a browser and go to **http://localhost:8000**
   You should see: `{"message":"Complaint Analyser API is running"}`

2. Now go to **http://localhost:8000/docs**
   You'll see an automatic test page for your API. You'll use it properly in **Testing with Swagger Docs**.

3. Look back at the terminal — each visit shows a line like:
   ```text
   "GET / HTTP/1.1" 200 OK
   ```
   That's a **GET** request with a **200** status code — exactly what you learned in **HTTP Methods and Status Codes**.

You've just built and run a backend.

---

## Common Problems

| Problem | Likely cause | Fix |
|---|---|---|
| `python` is not recognised | Python not installed, or not added to PATH | Reinstall Python and tick **Add to PATH** (Windows) |
| `ModuleNotFoundError: No module named 'fastapi'` | Virtual environment not activated | Activate it (Step 3) — check for `(.venv)` |
| `fastapi` command not found | Installed without `[standard]`, or environment not active | Activate, then `pip install "fastapi[standard]"` |
| `Address already in use` | Another server is already running on port 8000 | Stop it with Ctrl + C, or run `fastapi dev app/main.py --port 8001` |
| `Could not import module "app.main"` | Running from the wrong folder | `cd` into `complaint-analyser` first |

---

## Quick Recap

- A **virtual environment** gives each project its own private libraries
- Create it with `python -m venv .venv`, and activate it every time you work on the project
- Install FastAPI with `pip install "fastapi[standard]"`
- Save your libraries with `pip freeze > requirements.txt`; recreate them with `pip install -r requirements.txt`
- Keep application code in an `app/` folder, starting with `main.py`
- Run the server with `fastapi dev app/main.py`, and check it at `localhost:8000` and `localhost:8000/docs`

> **Interview tip:** If asked how you set up a Python backend project, mention a virtual environment per project, a `requirements.txt` with pinned versions so anyone can reproduce the setup, and a clear folder structure with application code kept in its own package.

---

## What Is Next

Your server answers one request at `/`. The next topic shows how to add more — and how to describe exactly what data each one accepts: **routing and Pydantic models**.
