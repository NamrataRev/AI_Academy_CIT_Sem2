# Git Basics

---

You've probably saved files like this before:

```text
main.py
main_v2.py
main_v2_final.py
main_v2_final_WORKING.py
main_v2_final_WORKING_backup.py
```

Which one works? What changed between them? If something breaks after today's change, how do you get yesterday's version back?

Programmers solve this with **Git** — a tool that records every saved version of a project, with a note explaining each change, and lets you go back to any of them.

You met Git in Week 7 for versioning **specs**. This topic covers the everyday Git commands you'll use for **code**, using your Complaint Analyser project.

---

## How Git Thinks: Three Places

Git moves your changes through three places:

```text
WORKING FOLDER  ──git add──►  STAGING AREA  ──git commit──►  HISTORY
Your files, as you            Changes you've chosen          Saved snapshots,
edit them                     to include in the next save     each with a message
```

Think of **packing for a trip**:

| Git | Packing |
|---|---|
| **Working folder** | Everything lying around your room |
| **Staging area** (`git add`) | The things you've put in the suitcase |
| **Commit** (`git commit`) | Closing the suitcase and labelling it: *"Clothes for Ooty, 3 days"* |

You choose **what** goes into each saved version — not everything in the folder has to go in.

A **commit** is one saved snapshot of the project, with a message. The list of all commits is the project's **history**.

---

## Step 1 — Install and Set Up Git (Once)

Check whether Git is installed:

```bash
git --version
```

If not, download it from **git-scm.com** and install it with the default options.

Then tell Git who you are — this name and email appear on every commit:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

You only do this **once** per computer.

---

## Step 2 — Protect Secrets Before Anything Else

Your project folder contains two things that must **never** be saved in Git:

- **`.env`** — your secret API key
- **`.venv/`** — thousands of library files that can be recreated from `requirements.txt`

So, **before** your first commit, create a file named **`.gitignore`** in the project folder with these lines:

```text
.venv/
.env
__pycache__/
```

Git will now **ignore** these completely. (`__pycache__/` holds temporary files Python creates automatically.)

You'll learn more about `.gitignore` — and what to do if a secret is committed by mistake — in **.gitignore and Secrets**. For now, the rule is simple: **create `.gitignore` first, then commit.**

---

## Step 3 — Start Tracking the Project

From inside the `complaint-analyser` folder:

```bash
git init
git branch -M main
```

- `git init` turns the folder into a Git **repository** (a project Git tracks). It creates a hidden `.git` folder where the history is stored
- `git branch -M main` names the main line of work `main`

---

## Step 4 — Check What's Changed

```bash
git status
```

This is the command you'll use most. It shows which files are new, changed or ready to be saved:

```text
Untracked files:
        .env.example
        .gitignore
        app/
        requirements.txt
```

**Check:** `.env` and `.venv/` should **not** appear in this list. If they do, check your `.gitignore` file name and contents before going further.

---

## Step 5 — Save Your First Commit

```bash
git add .
git commit -m "Create FastAPI project with health and complaint endpoints"
```

| Command | What it does |
|---|---|
| `git add .` | Stage **all** changed files (except ignored ones) — the `.` means "this folder" |
| `git commit -m "..."` | Save a snapshot with a message |

Run `git status` again — it now says **"nothing to commit, working tree clean"**.

---

## Step 6 — The Everyday Cycle

From now on, every time you finish a small piece of work:

```text
1. Edit your code
2. git status                 → what changed?
3. git diff                   → exactly which lines changed?
4. git add <files>            → choose what to include
5. git commit -m "message"    → save it
```

For example, after adding a new endpoint:

```bash
git status
git diff
git add app/main.py
git commit -m "Add GET endpoint to fetch one complaint by ID"
```

`git diff` shows changed lines — added lines with `+`, removed lines with `-`. Reading it **before** committing catches accidental changes, like a leftover `print()` or a pasted key.

---

## Step 7 — Look at the History

```bash
git log --oneline
```

```text
c41e9a2 Add GET endpoint to fetch one complaint by ID
7b2f310 Add POST endpoint with input validation
4a03b65 Create FastAPI project with health and complaint endpoints
```

Each line is one commit: a short **ID** and its message, newest first.

---

## Step 8 — Undo Mistakes

| Situation | Command | What it does |
|---|---|---|
| You changed a file and want to **throw away** the changes | `git restore app/main.py` | Puts the file back to how it was at the last commit |
| You staged a file by mistake | `git restore --staged app/main.py` | Takes it out of the suitcase — your edits are kept |
| You want to see an old version | `git show 7b2f310:app/main.py` | Shows the file as it was in that commit |

**Careful:** `git restore <file>` permanently discards your uncommitted changes to that file. Check `git diff` first.

---

## Writing Good Commit Messages

You learned this for specs in Week 7 — it applies to code too. A good message says **what** changed and, if it isn't obvious, **why**:

| Weak | Strong |
|---|---|
| `update` | `Add max_length to complaint text to limit AI cost` |
| `fix` | `Return 404 instead of empty response for unknown complaint ID` |
| `changes` | `Load API key from .env instead of code` |

**Commit small and often.** One commit per meaningful change — not one huge commit at the end of the day. Small commits are easier to understand, review and undo.

---

## Quick Recap

- **Git** records every saved version of a project, with a message, so you can see changes and go back
- Changes move from the **working folder** → **staging area** (`git add`) → **history** (`git commit`)
- Set your name and email once with `git config --global`
- Create a **`.gitignore`** with `.venv/` and `.env` **before** the first commit
- Everyday cycle: `git status` → `git diff` → `git add` → `git commit -m "..."`
- `git log --oneline` shows the history; `git restore` undoes uncommitted changes
- Write clear commit messages and commit small and often

> **Interview tip:** If asked how you use Git day to day, describe the cycle of checking `git status` and `git diff`, staging specific files, and making small commits with clear messages. Mentioning that you set up `.gitignore` for secrets and virtual environments before the first commit shows good habits from the start.

---

## What Is Next

Your history is saved on your own computer. If your laptop is lost, so is the project. The next topic covers the **GitHub workflow** — keeping a copy online and working with others safely.
