# Prioritising Fixes

---

The team shares the finished matrix. The head of operations likes it — and asks the next question:

*"Good. So what happens on Monday morning?"*

The matrix shows which box each fix belongs in. It does not show **what order** to do them in, or **what will be ready** on launch day. The team has three weeks and three people. They need a plan.

This topic turns the matrix into that plan.

---

## Five Rules for Ordering Fixes

### Rule 1 — Quick wins first

Quick wins give the biggest improvement for the least work. Do them in the first few days.

If there are several, start with the **most severe**. That puts **H — hide phone numbers** (severity 5) ahead of **G — honest night message**.

### Rule 2 — Start big projects early

Big projects take time — and often depend on other people. If you wait until the quick wins are done, they will not finish before launch.

The fix for **F — confirm before saying "refunded"** needs the payments team. They have their own work and cannot start straight away. So the team sends the request on **day one**, even though their own part of the work comes later.

```text
Starting a big project ≠ finishing it.
Start early, so waiting time overlaps with other work.
```

### Rule 3 — Fill-ins go in the gaps

Fill-ins are small. They fit into the spare time while waiting on a big project — like the half-day fix for **B — stop reading delivery notes** while the payments team is busy.

### Rule 4 — Say no to money pits — and write down why

The newer AI model goes on a **"not now" list**, with one line explaining the decision:

*"Not now: the top risks come from data, staffing and payments, not the AI. Retesting would take weeks. Revisit after launch."*

Writing it down matters. Without a reason on record, the same idea comes back in every meeting.

### Rule 5 — Some fixes belong after launch

Hiring night-shift agents is a good idea — but hiring takes months. It goes on the plan for **after launch**, not into the three weeks.

---

## When a Big Project Won't Be Ready: Use a Stopgap

The team estimates that the payment confirmation fix (F) will not be finished until **two weeks after** launch. Does that mean customers will be told "refunded" when the payment failed, for those two weeks?

Not if the team adds a **stopgap** — a quick, temporary fix that reduces the risk until the real fix is ready.

For F, the stopgap is a change in wording. Instead of *"Your refund is done"*, the chatbot says:

*"I've requested your refund of ₹40. You'll get a confirmation message within 24 hours."*

It takes an hour to change. It does not solve the problem completely — a failed payment still needs fixing — but the customer is no longer told something untrue, and they know to expect a confirmation.

| | Real fix | Stopgap |
|---|---|---|
| **Effort** | Two weeks plus the payments team | One hour |
| **Result** | Problem solved | Risk reduced until the real fix arrives |
| **When** | After launch | Before launch |

A stopgap is not an excuse to skip the real fix. It is what keeps customers safe **while** the real fix is being built.

---

## The Plan

Putting the five rules and the stopgap together:

| When | Work | Box |
|---|---|---|
| **Week 1** | Hide phone numbers (H) | Quick win |
| | Honest night message + callback (G) | Quick win |
| | Send request to payments team (F) | Big project — start |
| | Start: software calculates lateness (A + E) | Big project — start |
| **Week 2** | Continue lateness calculation (A + E) | Big project |
| | Stop reading delivery notes (B) | Fill-in |
| | Stopgap wording for refunds (F) | Stopgap |
| **Week 3** | Finish lateness calculation (A + E) | Big project — finish |
| | Ask which order (C) | Fill-in |
| | Full test suite run — every test, every fix | Verify |
| **After launch** | Payment confirmation (F) · Night-shift agents (G) | Big projects |
| **Not now** | Newer AI model · Friendlier replies | Money pit · Fill-in |

Notice the last line of Week 3. Every fix is a change to the system — and as you saw in the **Spec, Build, Verify, Revise** cycle, any change can break something that used to work. So the plan saves time at the end to run the **whole** test suite again, not just the new tests.

---

## The Launch Decision

On the Friday before launch, the team re-scores every risk with the fixes and stopgap in place:

| Risk | RPN before | RPN at launch |
|---|---|---|
| D — Wrong delivery record | 60 | 16 |
| G — No human at night | 36 | 16 |
| F — "Refunded" but payment failed | 32 | 16 (stopgap) |
| A — Believes a false claim | 32 | 8 |
| B — Hidden instructions | 24 | 12 |
| E — Boundary mistake | 24 | 6 |
| C — Wrong order | 18 | 9 |
| H — Phone numbers | 15 | 5 |

No risk is zero. That is normal — **no system is risk-free**. The risk that is left after the fixes is called **residual risk**.

The head of operations reads the table and makes the decision: launch, with the remaining risks written down and the after-launch fixes on the plan. Everyone knows what risks are still there and what is being done about them.

That is a very different launch from *"we tested it and it seems fine."*

---

## Common Slips

**Doing only quick wins**
They feel productive, but big projects that start late do not finish in time.

**Starting big projects too late**
Other teams have their own schedules. Ask on day one.

**Saying yes to everything**
A plan with no "not now" list is not a plan. It is a wish list.

**Forgetting to retest**
Every fix is a change. Run the full test suite before launch.

---

## Quick Recap

- The matrix shows which box a fix belongs in; prioritising turns it into a plan
- Rule 1: quick wins first — most severe first
- Rule 2: start big projects early, especially ones that need other teams
- Rule 3: fill-ins go in the gaps
- Rule 4: say no to money pits — and write down why
- Rule 5: some fixes belong after launch
- A stopgap is a quick, temporary fix that reduces a risk until the real fix is ready
- Rerun the full test suite after all fixes — every fix is a change
- No system is risk-free; the risk left after fixes is called residual risk, and it should be written down and accepted openly

> **Interview tip:** If asked how you prioritise fixes before a release, describe the impact–effort matrix, then explain two things that show real experience: starting big projects early because they depend on other teams, and using a stopgap to reduce a risk when the real fix will not be ready in time. Finish by saying you would launch with residual risks written down and accepted — not with "it seems fine."

---

## What Is Next

The plan looks solid. But one fix has a side effect nobody expected. The night-time callback means every customer who chats between 1 am and 7 am gets a call in the morning — and at 7 am, the support team arrives to find a queue of callbacks waiting before the breakfast rush even starts. Fixing one part of a system can create a problem somewhere else. The next section, **Systems Thinking**, explains why.
