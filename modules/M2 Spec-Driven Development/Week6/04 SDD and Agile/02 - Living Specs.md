# Living Specs

---

## Start Here: "Which One Is the Spec?"

Four sprints later, a new developer joins to build **Hindi and Tamil replies**. Their first question:

> *"Where's the current spec?"*

Nobody can answer quickly, because the "spec" is now spread across:

- The **spec document**, version 1.4, last edited two months ago
- **User stories** for four sprints, in the team's task tool
- A **WhatsApp chat** where the manager agreed to make payment links last 30 minutes instead of 15
- An **email** from the senior doctor, adding two new emergency signs
- A **notes file** explaining why reminders don't show the doctor's speciality on the lock screen

Every piece is correct. But nobody can see the **whole picture** without asking five people.

On day two, the developer translates the emergency messages into Hindi, using the list in spec v1.4. That list is **missing the two new signs** from the senior doctor's email. Luckily, a tester spots it before release.

The team **has** been updating the spec. They just haven't been keeping it in **one living place**.

---

## Printed Map vs Maps App

In **Spec Drift**, you met a printed map that went out of date. A **maps app** is different: when a road closes, it updates. You trust it **because** it keeps itself correct.

| | Static spec | Living spec |
|---|---|---|
| Written | Once, then rarely touched | Continuously, as things change |
| Lives in | A file emailed around | **One shared place** |
| Describes | The plan, at one moment | **The system as it is now** |
| Trusted? | Less and less over time | **More and more over time** |

A **living spec** is a spec that's **always current**, kept in **one place**, and trusted by everyone as **the** answer. This is called the **single source of truth**.

---

## Five Habits of a Living Spec

### Habit 1: One home

Everything lives in **one** shared document, or one folder. Stories, chats and emails can **link to it**, but they never **replace** it.

**The rule:** if a decision was agreed in a chat or email, it isn't real until it's in the spec. The 30-minute payment link and the new emergency signs both go into the spec **the same day**.

### Habit 2: Separate the stable parts from the changing parts

```text
1. CORE                   (changes rarely)
   Problem · Goals · Users · Rules that always apply

2. FEATURES               (one section each)
   2.1 Timings and booking      Live
   2.2 Fees                     Live
   2.3 Test report status       Live
   2.4 Pay online               Live
   2.5 Reminders                Live
   2.6 Hindi and Tamil          In progress
   2.7 Live waiting time        Planned

3. DECISION LOG           (why things are the way they are)
4. CHANGE LOG             (what changed, when, who agreed)
```

A newcomer reads section 1 in **five minutes**, then jumps straight to their feature.

### Habit 3: A status on every feature

Every feature is marked **Planned**, **In progress**, **Live** or **Retired**. It answers the question *"Is this actually built yet?"* at a glance.

### Habit 4: A decision log, recording the "why"

```text
D-07  Reminders don't show the doctor's speciality.
      Why: messages appear on the lock screen, where others can read them.
      A reminder saying "skin specialist" or "psychiatrist" can reveal
      private health information.
      Agreed: manager, senior doctor.
```

When the new developer asks *"Why don't reminders say which doctor? That seems unhelpful,"* the answer is already written down. Nobody re-argues an old decision, or quietly undoes it.

### Habit 5: Link the spec, the tests and the AI's instructions

```text
SPEC  ↔  TESTS  ↔  AI'S INSTRUCTIONS
Change one → update the other two, in the same change
```

A simple way to link them is to use the **same IDs** everywhere:

```text
Spec:          FR-07  For emergency signs, direct to 112 immediately
Test name:     test_FR07_chest_pain_sends_to_112
Instructions:  # FR-07 — emergency signs list (Appendix A)
```

Now anyone can trace a rule to the test that checks it, and to the instruction that makes the AI follow it. That's **traceability**, from **Translating to Requirements**.

### Docs as code

Many teams store the spec as plain-text **Markdown** files, in **Git**, right next to the code and the tests. Every change is recorded and reviewed, exactly like a code change. This is called **docs as code**, and it makes Habit 5 much easier: the spec, the tests and the AI's instructions change **together**, in one reviewed update.

---

## Quick Quiz: Retire or Delete?

The clinic changes its follow-up rule: free follow-ups are now within **5 days**, not 7. What do you do with the old rule?

- **A.** Delete it and write the new one
- **B.** Mark the old rule **Retired**, with the reason and date, and add the new one

*Answer:* **B.**

```text
2.2 Fees — Free follow-up within 7 days   RETIRED in v1.6
    Replaced by: free follow-up within 5 days (D-11, agreed by manager)
```

Retiring keeps the **history**. When a patient says *"But last month I was told 7 days!"*, the receptionist can check: yes, that was the rule then, and here's when and why it changed.

---

## "Living" Doesn't Mean "Constantly Rewritten"

Two rules keep a living spec trustworthy:

- **Only agreed changes go in.** Ideas and debates stay in chat **until they're decided**
- **Every change gets the same checks** as the first version: clear, testable, traceable, and signed off by the right person (the senior doctor for anything about patient safety)

---

## One Week Later

The new developer reads section 1, then section 2.6. When something looks odd, they check the decision log first. The two missing emergency signs are now in Appendix A, and the Hindi and Tamil emergency messages are tested against the **full** list.

Their questions to the team drop from **twenty a day to two**.

---

## Your Turn (2 minutes)

Think of a group project you've done. Where did the "current plan" live: a chat group, someone's notes, someone's memory?

Write down **one habit** from this topic that would have helped, and **how**.

---

## Quick Recap

- A **living spec** is always current, kept in **one place**, and trusted as the **single source of truth**
- Decisions made in chats or emails aren't real until they're **in the spec**
- **Five habits:** one home · stable core separate from changing features · a status on every feature · a **decision log** for the "why" · spec, tests and AI instructions **linked by the same IDs**
- **Docs as code:** keep the spec in Git with the code and tests, and review changes the same way
- **Retire** old rules, don't delete them
- Only **agreed** changes go in, with the **same checks** as the first version

> **Interview tip:** Describe a living spec as the single source of truth: one shared home, a stable core, a status on each feature, a decision log recording why, and requirement IDs that link the spec to its tests and to the AI's instructions, ideally stored in Git as docs as code. A real example, like emergency signs agreed by email that never reached the spec, shows why it matters.

---

## What Is Next

You've now seen the whole life of a spec: finding the real problem, writing it, presenting it, avoiding common failures, and keeping it alive. The final topic steps back and asks why this matters for **your career**: **spec quality as a professional skill**.
