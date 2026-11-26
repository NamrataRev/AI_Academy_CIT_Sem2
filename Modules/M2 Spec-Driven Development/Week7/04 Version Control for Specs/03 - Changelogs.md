# Changelogs

---

Git keeps a record of every commit. So why do you also need a changelog?

Because Git's history is written for **people working on the files**. It is long, detailed and full of small steps. A canteen manager does not want to read 40 commit messages to find out what changed since last month.

A **changelog** is a short, human-friendly summary of what changed in each version — and why.

---

## Git Log vs Changelog

| | Git log | Changelog |
|---|---|---|
| **Written for** | The people editing the spec | Anyone who uses or approves the spec |
| **Detail** | Every small step | One summary per version |
| **Grouped by** | Time | Version, then type of change |
| **Explains why?** | Sometimes | Always |

They work together. The changelog says **what changed in v1.1**. The Git history shows **exactly how**.

---

## The Format

A common format groups each version's changes into four types:

```text
## [version] — date
### Added     new requirements, scenarios or features
### Changed   requirements that now mean something different
### Removed   requirements taken out (or retired)
### Fixed     corrections — vague wording, wrong numbers, typos
```

Each line should name the **requirement ID**, say **what** changed, and give a short **reason**. For big changes, say **who agreed**.

---

## A Filled Example

```text
# Changelog — Canteen Pre-Order Assistant

## [1.1] — Week 2 after launch
### Changed
- FR-03: Pickup slot limit reduced from 60 to 50 orders.
  Reason: kitchen fell behind in the 12:40 slot every day.
  Agreed by: canteen manager.
### Added
- AC-7 [CRITICAL]: Order placed in a full slot is moved to
  the next slot, with the student told before payment.

## [1.0] — Signed off
### Added
- Open question Q3 answered: cash not accepted in the
  assistant; students can still pay cash at the counter.
Signed off by: canteen manager.

## [0.3] — After peer review
### Changed
- FR-04: An empty allergen column is now treated as
  "unknown — ask canteen staff", never as "free from".
  Reason: peer review — could mislead an allergic student.
### Fixed
- NFR-01: Added what happens if the menu sheet takes more
  than 5 seconds to load.

## [0.2] — After AI stress test
### Added
- FR-05: If a dish sells out after ordering, the student is
  told before pickup and refunded automatically.
### Fixed
- G1: "Peak time" defined as 12:30–1:00 pm.

## [0.1] — First draft
```

Notice: **newest version at the top.** Most readers only want to know what changed recently.

---

## Rules for a Useful Changelog

**1 — Update it in the same commit as the change.**
Not "later". A changelog written from memory at the end is always incomplete.

**2 — Always give the reason.**
"FR-03 changed from 60 to 50" raises a question. "…because the kitchen fell behind" answers it.

**3 — Use requirement IDs.**
So readers can jump straight to the requirement in the spec.

**4 — Write for a non-technical reader.**
Your canteen manager should understand every line.

**5 — Retire, don't just delete.**
If a requirement is removed, list it under **Removed** with the reason — as you saw in **Living Specs**.

---

## Changelog vs Decision Log

In **Living Specs**, you met the **decision log**. They are related, but different:

- **Changelog** — *what* changed in each version
- **Decision log** — *why* an important choice was made, and the options considered

For the lab, a changelog with clear reasons is enough. For a bigger decision — like whether to accept cash — you may add a short entry to a decision log too.

---

## Template

Copy this into `CHANGELOG.md`:

```text
# Changelog — [System name]

## [x.y] — [date or milestone]
### Added
- [ID]: [what was added]. Reason: [why].
### Changed
- [ID]: [what changed]. Reason: [why]. Agreed by: [role].
### Removed
- [ID]: [what was removed or retired]. Reason: [why].
### Fixed
- [ID]: [what was corrected].
```

Leave out any heading that has nothing under it.
