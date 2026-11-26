# Why Version Specs

---

Look in any shared folder and you will find files like these:

```text
canteen_spec.docx
canteen_spec_v2.docx
canteen_spec_v2_FINAL.docx
canteen_spec_v2_FINAL_updated.docx
canteen_spec_v2_FINAL_updated_USE_THIS.docx
```

Which one is current? What changed between them? Who changed it, and why? Nobody knows.

In Week 6 you saw where this leads: **spec drift**, where the spec slowly stops describing reality, and the need for a **living spec** that is always current. Version control is the tool that makes a living spec practical.

---

## What Versioning Gives You

| Without versioning | With versioning |
|---|---|
| "Which file is current?" | One file; history kept automatically |
| No idea what changed | See exactly which lines changed |
| No idea why | Every change has a message explaining why |
| Hard to undo a bad change | Go back to any earlier version |
| Reviews happen over email | Changes are reviewed before they are accepted |
| Can't tell which spec the live system used | A version tag matches each release |

The last row matters most for AI systems. When an assistant gives a strange answer, the first question is: **which version of the spec — and the instructions — was it running?** Without versions, nobody can say.

---

## Why Git?

Software teams already use **Git** to version code. Using it for specs too has three benefits:

- **The spec lives next to the system** — the spec, tests and AI instructions can change together, in one commit
- **The same review process** — spec changes go through pull requests, just like code
- **A skill you'll need anyway** — almost every tech job uses Git

Specs work well in Git when they are written in plain text — usually **Markdown** (`.md` files), like the files in this course.

---

## Version Numbers for a Spec

A simple numbering scheme tells everyone how big a change is:

```text
v0.x   Drafts — still being written and reviewed
v1.0   First signed-off version
v1.1   Small change — a clarification, a fixed boundary,
       a new edge case
v2.0   Big change — new scope, a changed rule, a new feature
       that changes what the system is for
```

Canteen example:

| Version | Change |
|---|---|
| v0.1 | First draft |
| v0.2 | After AI stress test — sold-out dishes, peak time defined |
| v0.3 | After peer review — empty allergen column rule |
| **v1.0** | Signed off by the canteen manager |
| v1.1 | Pickup slot limit changed from 60 to 50 after the first week |
| v2.0 | Teaching staff added as users |

Anyone reading "v1.1 → v2.0" knows something big changed — before reading a single line.

---

## What Goes Into Each Version

A version is more than the spec file. Each one should keep these together:

```text
spec.md         what the system must do
tests.md        how it is checked
CHANGELOG.md    what changed and why
```

If the spec changes but the tests don't, the version is incomplete.

---

## Quick Recap

- Without versioning, nobody knows which spec is current, what changed or why
- Versioning gives history, reasons, undo, review and a link between spec and release
- For AI systems, you must be able to say which spec version a behaviour came from
- Git lets specs live next to the system and be reviewed like code
- Use v0.x for drafts, v1.0 for sign-off, minor numbers for small changes and major numbers for big ones
- Version the spec, tests and changelog together
