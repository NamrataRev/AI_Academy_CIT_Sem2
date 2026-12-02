# Spec Drift

---

## Start Here: Spot the Difference

The WhatsApp assistant has been live for **eight months**. Phone calls are down, and patients like it.

A new developer joins the team. On day one, they read the spec (v1.2), then try the live assistant.

**Can you spot what doesn't match?**

| The spec says | The live assistant does |
|---|---|
| Test reports are **out of scope** | Tells patients *"Your blood test report is ready, collect it from the front desk"* |
| **Four** doctors | **Five**. But for the new dentist it says *"Dental services coming soon"*. The dentist joined in **March**; it's now **November** |
| Specialist fee: **₹600** | Says **₹700**. The fee went up in April. Someone changed the **test** to ₹700 so it would pass. The spec still says ₹600 |
| The online schedule is updated **within 30 minutes** of any leave | Night-shift leave often isn't updated until the next morning. Patients making a wasted trip are back up to **1 in 20** |

Nobody did anything wrong on purpose. Each change was small and made sense at the time. But together, **the spec no longer describes the real system**.

This is **spec drift**.

---

## What Is Spec Drift?

**Spec drift** is the gap that **slowly grows** between what the spec says and what is actually true.

Think of a **printed city map** from five years ago. Since then, a flyover was built, a market moved, and two roads became one-way. A visitor using that map today gets lost, and **trusts the map the whole time**.

**A drifted spec is worse than no spec, because people still believe it.**

---

## Three Ways a Spec Drifts

| Type | What changes | CityCare example |
|---|---|---|
| **1. The world changes** | Facts outside the system | A new dentist joined; the specialist fee rose to ₹700 |
| **2. The system changes** | Someone edits the assistant or its tests, but not the spec | Report messages added; the fee test edited by hand |
| **3. How people use it changes** | Users' needs move on | The most common question is now *"Is my report ready?"* |

There's a fourth, quieter kind: **promises in the spec stop being kept**. "Schedule updated within 30 minutes" was agreed at sign-off. Nobody broke it on purpose; the night shift just never knew about it.

---

## Why Nobody Notices

Look at how the changes happened:

| Month | Change | It felt like… |
|---|---|---|
| Feb | *"Dental services coming soon"* added | A quick stopgap until the dentist starts |
| Apr | Fee test changed from ₹600 to ₹700 | Fixing a failing test |
| Jun | Report-ready messages added, because receptionists asked | Helping the front desk |
| Sep | Night-shift leave not updated | Nobody noticed |

None of these felt like "changing the spec". But together, they changed it completely.

### Drift hides in the AI's instructions

With AI systems, drift often happens in the **instructions**, also called the **prompt** or **system prompt**. Adding one line like *"If asked about reports, say they're ready at the front desk"* takes 10 seconds. It doesn't feel like a big change. But it changes what the system does, just as much as new code would.

---

## Quick Quiz: What Would You Do?

The new developer sees that the assistant talks about test reports, which the spec says are **out of scope**. What should they do?

- **A.** Remove the report messages. The spec says reports are out of scope
- **B.** Ask why they were added, then update either the spec or the system

*Answer:* **B.**

Their first instinct was **A**. But the receptionists rely on those messages. Removing them without asking would have brought the phone calls back.

And asking *why* uncovered something serious: the report messages **didn't check who was asking**. Anyone who knew a patient's phone number could find out their report was ready. That breaks the privacy rule in the spec.

So the fix was neither A nor B alone: **keep the feature, add an identity check, and write both into the spec.**

**Drift isn't only untidy. It can quietly create real risks.**

---

## Four Rules That Prevent Drift

### Rule 1: Change the spec first

```text
WRONG   Change the system → (maybe) update the spec later
RIGHT   Update the spec → change the system → update the tests
```

This includes the AI's instructions. A new line in the prompt is a change to the system.

### Rule 2: When a test fails, ask why before changing it

A failing test is a **question**, not a nuisance. The answer is one of two things:

| The test failed because… | Do this |
|---|---|
| The **system is wrong** (a bug) | Fix the system. Leave the test alone |
| The **world changed** (e.g. the fee really went up) | Update the **spec** first, then the test |

Never just edit the test until it passes. Better still, make fee tests check against the **online fee list**, not a fixed number, so a real fee change doesn't break them.

### Rule 3: Version the spec, and keep a change log

Every change gets a new **version number** and a line in the **change log**: **what** changed, **why**, and **who agreed**.

```text
v1.1  FR-09 fees rewritten: exact fees, free follow-ups (manager)
v1.2  Over-specified rules removed (manager, team)
v1.3  Test report status added, with identity check (manager, senior doctor)
v1.4  Dentist added to the schedule; specialist fee ₹700 (manager)
```

Now anyone can see how the spec got here, and why.

### Rule 4: Review on a schedule

Every three months, compare all three:

```text
THE SPEC   ↔   THE LIVE SYSTEM   ↔   THE REAL WORLD
```

And keep checking automatically. Running the **acceptance tests** every week, not only before launch, catches many drifts early. The **goals** help too: if wasted trips creep back up from 1 in 50 to 1 in 20, something has drifted.

**And give every source an owner.** The schedule's "within 30 minutes" promise now names the **receptionist on duty, on every shift**, including nights.

---

## Fixing It: One Afternoon

| Drift | Decision |
|---|---|
| Report messages | **Keep**, add an identity check, write into the spec as v1.3 |
| *"Dental services coming soon"* | **Remove**. Add the dentist to the online schedule |
| Fee tests edited by hand | Check fees against the **online fee list** |
| Night-shift leave updates | Add to the night shift's handover checklist |

---

## Your Turn (3 minutes)

Your class timetable changes every term. Name:

1. **One way** your timetable could "drift" from what really happens
2. **One rule** from above that would prevent it

*Example:* a lab moves to a different room, but the timetable on the notice board still shows the old room. Rule 2 (or a named owner) would catch it.

---

## Quick Recap

- **Spec drift** is the growing gap between the spec and reality
- It happens through **small, sensible changes nobody records**: the world changes, the system changes, how people use it changes, or promises stop being kept
- With AI, drift often hides in the **instructions (prompt)**. A one-line edit is still a system change
- A drifted spec is dangerous because **people trust it**, and drift can quietly create **real risks**, like the missing identity check
- Prevent it: **spec first**, **ask why** before changing a test, **version and log** every change, **review on a schedule**, and give every source an **owner**

> **Interview tip:** Describe how small, sensible changes, like a quick edit to the AI's instructions or a test changed to pass, made a spec wrong over time, and how one of them hid a privacy risk. Then explain the habits that prevent it: spec first, failing tests treated as questions, a versioned change log, acceptance tests run regularly, and scheduled reviews.

---

## What Is Next

The team now updates the spec whenever things change. But they're also asked to add four new features in three months, working in two-week cycles. How do specs fit into that way of working? **Specs in sprints**.
