# Building the Matrix

---

The head of operations reads the ranked risk list and replies with one question:

*"Launch is in three weeks, and your team is three people. Which of these can you actually fix before then?"*

The obvious answer is: start at the top. Fix the highest RPN first, then the next, and keep going.

But when the team looks closer, that plan falls apart. Some fixes would take an afternoon. Others would take a month. If they spend all three weeks on one big fix, six other risks go live untouched — including some that could have been fixed in a day.

The RPN tells them **how big each risk is**. It does not tell them **how much work each fix takes**. To decide what to do first, they need both.

That is what a **priority matrix** does.

---

## Think of It Like Exam Revision

You have five days before an exam and six topics to revise. Some topics carry a lot of marks; some carry very few. Some are quick to learn; some take days.

A smart student does not start at chapter 1. They ask two questions about each topic:

- **How many marks is it worth?**
- **How long will it take to learn?**

Then the plan is easy:

- Lots of marks, quick to learn → **do these first**
- Lots of marks, slow to learn → **plan time for these**
- Few marks, quick to learn → **do if there is time left**
- Few marks, slow to learn → **skip**

A priority matrix is the same idea, applied to fixes.

---

## The Two Questions

For every fix, the team asks:

| Question | Name | How the team measures it |
|---|---|---|
| How much does this fix help? | **Impact** | How much it lowers the RPN — and whether it touches a severity 5 risk |
| How much work does it take? | **Effort** | Days of work, and who is needed |

To keep it simple, each answer is just **High** or **Low**:

- **High impact:** lowers the RPN by 15 or more, or reduces a severity 5 risk
- **High effort:** more than 3 days of work, or needs another team's help

---

## The Four Boxes

Put impact on one side and effort on the other, and you get four boxes:

```text
                    LOW EFFORT              HIGH EFFORT
               ┌──────────────────────┬──────────────────────┐
  HIGH IMPACT  │    QUICK WINS        │    BIG PROJECTS      │
               │    Do these first    │    Plan for these    │
               ├──────────────────────┼──────────────────────┤
  LOW IMPACT   │    FILL-INS          │    MONEY PITS        │
               │    Do if time allows │    Avoid             │
               └──────────────────────┴──────────────────────┘
```

---

## Step 1 — Write a Fix for Each Risk

The matrix places **fixes**, not risks. So the team writes a fix for each risk, estimates what the RPN would become, and estimates the work. Team members also add three ideas of their own: hiring night-shift agents, making replies friendlier, and switching to a newer AI model.

| Fix | Impact | Effort | Box |
|---|---|---|---|
| **G** — Chatbot says honestly that agents are back at 7 am, and books a callback | High — 36 → 16 | Low — 1 day | **Quick win** |
| **H** — Remove phone numbers from the data the chatbot can see | High — severity 5 | Low — 1 day | **Quick win** |
| **A + E** — Normal software works out how late an order was; the chatbot only explains | High — 32 → 8 and 24 → 6 | High — 1 week | **Big project** |
| **F** — Only say "refunded" after the payment system confirms | High — 32 → 8 | High — needs the payments team | **Big project** |
| **G** — Hire night-shift agents | High | High — hiring takes months | **Big project** |
| **B** — Stop the chatbot reading delivery notes | Low — 24 → 12 | Low — half a day | **Fill-in** |
| **C** — When there are several recent orders, ask which one | Low — 18 → 9 | Low — 1 day | **Fill-in** |
| Friendlier replies | Low — no risk reduced | Low — 1 day | **Fill-in** |
| Newer AI model | Low — top risks aren't AI mistakes | High — retest everything | **Money pit** |

Two fixes are worth a closer look.

**A + E: one fix lowers two risks.** If normal software calculates the lateness, the chatbot cannot believe a false "an hour late" claim **and** cannot get the 30-minute boundary wrong. That is the idea from **Boundary Conditions**, now paying off.

**H: the safest data is data that isn't there.** If the chatbot never sees phone numbers, no trick can get them out.

---

## Step 2 — Draw the Matrix

Each fix goes into its box:

```text
                    LOW EFFORT                     HIGH EFFORT
               ┌─────────────────────────────┬─────────────────────────────┐
  HIGH IMPACT  │ QUICK WINS                  │ BIG PROJECTS                │
               │ • Honest night message (G)  │ • Software calculates       │
               │ • Hide phone numbers (H)    │   lateness (A + E)          │
               │                             │ • Confirm refunds (F)       │
               │                             │ • Night-shift agents (G)    │
               ├─────────────────────────────┼─────────────────────────────┤
  LOW IMPACT   │ FILL-INS                    │ MONEY PITS                  │
               │ • Stop reading notes (B)    │ • Newer AI model            │
               │ • Ask which order (C)       │                             │
               │ • Friendlier replies        │                             │
               └─────────────────────────────┴─────────────────────────────┘
```

---

## What the Matrix Shows

Two things surprise the team.

**1 — The same risk can have fixes in different boxes.**
Risk G has two fixes. Hiring night-shift agents is a big project that takes months. An honest message with a callback is a quick win that takes a day. The matrix makes it obvious which one to start with.

**2 — The most exciting idea is a money pit.**
The newer AI model sounded like the biggest improvement. But the **Worked Example** showed the top risks are not AI mistakes — they come from data, staffing and payments. A new model would take weeks to retest and fix almost none of them.

Without the matrix, the team might have spent three weeks on the most exciting idea instead of the most useful ones.

---

## Quick Recap

- RPN shows how big a risk is; it does not show how much work the fix takes
- A priority matrix places each **fix** by two things: impact (how much it helps) and effort (how much work it takes)
- The four boxes: quick wins (do first), big projects (plan for), fill-ins (if time allows), money pits (avoid)
- Write a fix for each risk, estimate the RPN after it and the effort, then place it in a box
- One fix can lower several risks — and the same risk can have fixes in different boxes
- The most exciting idea is not always the most useful one

> **Interview tip:** If asked how you decide what to fix first, describe an impact–effort matrix and connect impact to something measurable, like the drop in a risk score. Then give an example where the matrix changed the decision — such as a one-day fix that handled a risk better than a months-long one, or an exciting upgrade that turned out to be a money pit. That shows you prioritise with evidence, not enthusiasm.

---

## What Is Next

The matrix shows which box each fix belongs in. But the team still has to turn it into a plan for three weeks: what to do in week one, what to start now and finish later, and what to leave out. The next topic covers **prioritising fixes**.
