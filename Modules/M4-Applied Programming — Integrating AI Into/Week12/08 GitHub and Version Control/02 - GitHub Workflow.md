# GitHub Workflow

---

Git keeps your project's history on **your** computer. That leaves two problems:

- If your laptop is lost, stolen or crashes, the project — and all its history — is gone
- If a classmate wants to work on the same project, there's no shared copy to work from

**GitHub** solves both. It's a website that stores a copy of your Git repository **online**, so it's backed up and can be shared with others.

Think of **Google Drive for code** — but with Git's full history, and tools for reviewing each other's changes before they're accepted.

You used GitHub briefly in Week 7 to version a spec. This topic covers the workflow for a **code project**: putting it online, getting a copy on another computer, and working on changes safely with others.

---

## Git vs GitHub

| | Git | GitHub |
|---|---|---|
| **What it is** | A tool on your computer | A website |
| **What it does** | Records versions of your project | Stores a copy online, and helps people work together |
| **Needs the internet?** | No | Yes |

The copy on GitHub is called the **remote**. The copy on your computer is the **local** repository.

---

## Part 1 — Put Your Project on GitHub

### Step 1 — Create a repository on GitHub

1. Sign in at **github.com** (create a free account if you need one)
2. Click **+** (top right) → **New repository**
3. Name it `complaint-analyser`
4. Choose **Private** — only you, and people you invite, can see it
5. **Don't** tick "Add a README" or "Add .gitignore" — your project already has its own files
6. Click **Create repository**

GitHub shows a page with the repository's address, ending in `.git`. Copy it.

### Step 2 — Connect and upload

In your project folder:

```bash
git remote add origin https://github.com/your-username/complaint-analyser.git
git push -u origin main
```

| Command | What it does |
|---|---|
| `git remote add origin <address>` | Links your local project to the GitHub repository, and names that link `origin` |
| `git push -u origin main` | Uploads your commits to GitHub. `-u` remembers the link, so next time you can just type `git push` |

### Signing in

The first time you push, Git asks you to sign in. **GitHub doesn't accept your account password here.** Instead:

- On **Windows**, a browser window usually opens — sign in there
- Otherwise, the simplest option is to install the **GitHub CLI** and run `gh auth login` once, then follow the steps

### Step 3 — Check it worked

Refresh the repository page on GitHub. You should see your `app/` folder, `requirements.txt`, `.gitignore` and `.env.example`.

**Check carefully:** `.env` and `.venv/` must **not** be there. If `.env` appears, follow the steps in **.gitignore and Secrets** immediately.

---

## Part 2 — Get the Project on Another Computer

When a classmate joins — or you switch to a different computer — you **clone** the repository: download a full copy, with its history.

```bash
git clone https://github.com/your-username/complaint-analyser.git
cd complaint-analyser
```

Remember: `.env` and `.venv/` were **never uploaded**. So set them up again:

```bash
python -m venv .venv
```

Activate it (as in **Setup and Project Structure**), then:

```bash
pip install -r requirements.txt
```

Finally, copy `.env.example` to a new file called `.env`, and fill in **your own** API key.

This is exactly why `requirements.txt` and `.env.example` exist: anyone can recreate a working setup — without anyone sharing secrets.

A good habit is to write these steps in a **`README.md`** file in the project folder, so every new team member knows how to start.

---

## Part 3 — Working on Changes Safely

When you add a feature, don't change `main` directly. Work on a **branch** — a separate copy of the code where you can make changes without affecting the working version.

Think of a **rough copy** in school. You try the new answer in the rough copy first. Only when it's right do you write it neatly into the fair copy.

```text
main         ●─────────────────────────●  ← the working version
              \                       /
add-category   ●──────●──────●──────●     ← your branch
              edit   edit   edit   merge
```

### The workflow

**1 — Get the latest version**
```bash
git switch main
git pull
```

**2 — Create a branch for the feature**
```bash
git switch -c add-category-filter
```
Use a short name that says what the branch is for.

**3 — Make your changes, commit as usual**
```bash
git add app/main.py
git commit -m "Add category filter to GET /complaints"
```

**4 — Upload the branch**
```bash
git push -u origin add-category-filter
```

**5 — Open a pull request on GitHub**
GitHub shows a **"Compare & pull request"** button. Click it, describe what you changed and why, and click **Create pull request**.

A **pull request** (often called a **PR**) is a request to merge your branch into `main`. It shows every changed line, so someone can review it first.

**6 — Review**
A teammate reads the changes and leaves comments. Use the feedback skills from Week 7 — **Giving and Receiving Feedback** applies to code just as it did to specs.

**7 — Merge**
Once approved, click **Merge pull request** on GitHub.

**8 — Update your computer**
```bash
git switch main
git pull
```

Now your local `main` matches GitHub, and you can start the next branch.

---

## What to Check in a Code Review

When reviewing a pull request for an AI backend, look for:

| Check | Why |
|---|---|
| No API keys, passwords or `.env` files | A secret in a PR is a leaked secret |
| No leftover `print()` of secrets or user data | Leaks through logs (**Keeping Secrets Safe**) |
| New text inputs have a `max_length` | Cost control |
| AI calls have `max_tokens` | Cost control |
| Errors return proper status codes and safe messages | **GET Endpoint** |
| The change does one thing, with a clear description | Easy to understand and undo |

---

## Everyday Commands

| Command | Use |
|---|---|
| `git pull` | Download the latest changes from GitHub |
| `git push` | Upload your commits to GitHub |
| `git switch -c <name>` | Create and move to a new branch |
| `git switch main` | Go back to the main branch |
| `git branch` | List branches; the current one is marked with `*` |
| `git clone <address>` | Download a repository for the first time |

**Rule of thumb:** `git pull` before you start work, and `git push` when you finish.

---

## Quick Recap

- **GitHub** stores your Git repository online — as a backup and for working with others
- Create a **private** repository, connect it with `git remote add origin`, and upload with `git push`
- Sign in through the browser or the GitHub CLI — not with your account password
- Check that `.env` and `.venv/` never appear on GitHub
- **Clone** to get a copy; recreate `.venv` from `requirements.txt` and `.env` from `.env.example`
- Make changes on a **branch**, open a **pull request**, get it reviewed, then merge
- Pull before you start; push when you finish

> **Interview tip:** If asked about your Git workflow in a team, describe feature branches, pull requests with a clear description, code review — including checking for secrets and cost limits in AI code — and merging only after approval. Mention that new team members can set up the project from `requirements.txt` and `.env.example` without anyone sharing secrets.

---

## What Is Next

Your code is safely on GitHub — as long as no secret ever slips in. The final topic of the week looks closely at the one mistake you must never make: **.gitignore and secrets**.
