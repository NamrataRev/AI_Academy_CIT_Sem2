# Git Workflow for Specs

---

This guide gives you the Git commands you need for the lab — nothing more. If you have never used Git, follow the steps in order.

**You need:** Git installed on your computer, a free GitHub account, and your spec written as `spec.md`.

> **Prefer not to use the command line?** You can do every step in this guide on the GitHub website: create a repository, edit files in the browser, create a branch from the branch menu, and open a pull request. The ideas are the same.

---

## Part 1 — Create the Repository

Open a terminal in your project folder and run:

```bash
git init
git add .
git commit -m "spec: v0.1 first draft"
```

| Command | What it does |
|---|---|
| `git init` | Turns the folder into a Git repository |
| `git add .` | Selects all files to be saved |
| `git commit -m "..."` | Saves a snapshot, with a message |

Now create an empty repository on GitHub (no README), copy its URL, and connect it:

```bash
git remote add origin https://github.com/your-name/canteen-spec.git
git branch -M main
git push -u origin main
```

Your spec is now online, and its history has started.

---

## Part 2 — Save Changes as You Work

Every time you finish a meaningful change:

```bash
git add spec.md tests.md CHANGELOG.md
git commit -m "spec: add FR-05 sold-out dish handling (AI stress test)"
git push
```

### Writing good commit messages

A commit message says **what** changed and **why**:

| Weak | Strong |
|---|---|
| `update` | `spec: define peak time as 12:30–1:00 pm in G1` |
| `changes` | `spec: add FR-05 refund when dish sells out (AI stress test)` |
| `fixed stuff` | `tests: add boundary tests for 60th and 61st order per slot` |

**One change per commit.** If you fix three unrelated things, make three commits. It makes the history easy to read and easy to undo.

---

## Part 3 — Change the Spec Through a Pull Request

For peer review changes, use a **branch** and a **pull request (PR)**. This lets your reviewer check your changes before they become part of the main spec.

**1 — Create a branch**

```bash
git switch -c peer-review-changes
```

**2 — Make your changes, then commit and push the branch**

```bash
git add spec.md tests.md CHANGELOG.md
git commit -m "spec: FR-04 treat empty allergen column as unknown (peer review)"
git push -u origin peer-review-changes
```

**3 — Open a pull request on GitHub**

GitHub will show a "Compare & pull request" button. In the description, link to your response table and list the comments you addressed.

**4 — Ask your reviewer to check it**

They can comment on individual lines of the change.

**5 — Merge, then update your computer**

After approval, click **Merge** on GitHub. Then:

```bash
git switch main
git pull
```

```text
main ──●────●───────────────●──  (v0.3)
             \             /
              ●────●──────●      peer-review-changes
              fix  fix   fix
```

---

## Part 4 — Tag the Signed-Off Version

When your spec is final, mark it with a **tag**:

```bash
git tag -a v1.0 -m "Signed-off spec for canteen pre-order assistant"
git push origin v1.0
```

A tag is a permanent label on one version. Anyone can return to exactly this spec later, even after many more changes.

---

## Useful Commands

| Command | What it shows |
|---|---|
| `git status` | Which files have changed and aren't committed yet |
| `git log --oneline` | The history, one line per commit |
| `git diff` | Exactly which lines you changed, before committing |
| `git diff v0.2 v1.0 -- spec.md` | Everything that changed in the spec between two versions |

That last command is one of the most useful tools for spec drift: it shows exactly how the spec has changed over time.

---

## Common Mistakes

- **Committing only at the end** — your history should show how the spec evolved
- **Vague messages** — "update" tells nobody anything
- **Changing the spec but not the tests** — commit them together
- **Merging your own pull request without review** — the point is a second pair of eyes
