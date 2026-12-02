# Systems Thinking Applied to Your Spec

---

Your spec now describes what the assistant does. This final worksheet checks something else: **what happens around it** once it is used every day.

In Week 5, the food delivery chatbot's night-time callbacks caused a 7 am queue, and easy refunds fed a loop that grew every week. Neither was a bug in the chatbot. Both came from **connections** in the wider system.

Work through the five parts below. Each has a canteen example — then do the same for your own spec. Save your answers in `systems.md`.

---

## Part 1 — Map the System

List every **part** that affects, or is affected by, your system. Then draw arrows for how they connect.

**Canteen example:**

```mermaid
flowchart LR
    S[Students] --> A[Pre-order assistant]
    A --> W[Campus wallet]
    A --> K[Kitchen]
    M[Menu sheet] --> A
    K --> P[Pickup counter]
    P --> S
    WI[Walk-in customers<br/>staff, visitors] --> K
```

**Check:** Have you included people who **don't** use the assistant but are affected by it? (Here: walk-in customers.)

---

## Part 2 — Three Questions for Each Part

For each part on your map, answer:

| Part | What does it depend on? | What depends on it? | Who else does a change here affect? |
|---|---|---|---|
| Menu sheet | Kitchen staff updating it daily | Assistant's menu and allergen answers | Allergic students, if it's late |
| Kitchen | Order volume per slot | Pickup counter, walk-in queue | Walk-in customers |
| | | | |

**Look for:** any dependency your spec doesn't mention. The menu sheet depends on a person updating it every morning — does your spec say what happens if they don't?

---

## Part 3 — Find a Feedback Loop

Find at least **one reinforcing loop** (something that grows by feeding itself) and suggest **one balancing loop** (something that keeps it in check).

**Canteen example — reinforcing:**

```text
Pre-ordering is faster than queuing
      ↓
More students pre-order
      ↓
Kitchen prioritises pre-orders
      ↓
Walk-in queue gets slower
      ↓
Even more students switch to pre-ordering  ← back to the start
      ↓
Pickup slots fill up; 12:30 slot always full
```

**Balancing loop:** if any slot is full three days in a row, the canteen manager is alerted to adjust slot limits or kitchen staffing.

---

## Part 4 — Ask "And Then What?"

Pick **three requirements** from your spec. For each, ask "and then what?" at least twice.

| Requirement | First-order effect | And then what? | And then what? |
|---|---|---|---|
| FR-03 — Max 60 orders per slot | No slot is overloaded | Popular slots fill early | Students who order late get a slot after the break ends |
| FR-05 — Refund if dish sells out | Students aren't charged for missing food | Kitchen has less pressure to forecast well | More dishes sell out |
| | | | |

**Look for:** effects that hurt a group the spec was not written for, or that slowly undo the goal.

---

## Part 5 — Update Your Spec

Turn what you found into changes. Each one becomes a requirement, a scope note, an alert or an open question.

| Finding | Change to the spec |
|---|---|
| Walk-in customers wait longer | **FR-07:** Pre-orders use at most 70% of each slot's kitchen capacity — the rest is kept for walk-ins |
| Late orderers get slots after the break | **FR-08:** No slot is offered that ends after 1:15 pm; if none is left, say so before payment |
| Menu sheet may not be updated | **FR-09:** If the menu sheet hasn't been updated today, show no allergen information and tell students to ask staff |
| Kitchen may stop forecasting well | **Alert:** sold-out refunds above 5% of daily orders are reported to the canteen manager |
| Whether teaching staff can pre-order | **Open question Q4** for the canteen manager |

Commit these changes with clear messages, update your changelog, and run the final spec quality checklist from **Spec Quality as a Professional Skill**.

Then tag `v1.0`.

---

## What to Submit

- Your system map (Part 1)
- The three-questions table (Part 2)
- At least one reinforcing loop and one balancing loop (Part 3)
- "And then what?" for three requirements (Part 4)
- The changes you made to your spec, with commit references (Part 5)

> **Final tip:** The best findings in this worksheet are usually about people who never touch the system — like the walk-in customers. If your map only has the user and the AI on it, look again.
