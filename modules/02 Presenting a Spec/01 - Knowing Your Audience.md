# Knowing Your Audience

---

## Start Here: Four Replies

The spec is signed off. To keep everyone informed, the team emails it to four groups. Four very different replies come back:

| | Reply |
|---|---|
| **A** | *"I read the first page. What will it cost, and when will the phones get quieter?"* |
| **B** | *"Where is the chat data stored? How do we connect to the schedule? What happens if WhatsApp is down?"* |
| **C** | *(Not an email. A question at the front desk:)* *"Is this going to replace us?"* |
| **D** | *"What exactly will it say if a patient describes symptoms? I don't want a chatbot playing doctor."* |

**Quick quiz:** who sent each one: the **clinic manager**, the **IT vendor**, the **receptionists** or the **doctors**?

*Answers:* A = clinic manager · B = IT vendor · C = receptionists · D = doctors

Same spec. Four different questions. The document didn't speak to any of them directly.

---

## Same Facts, Different Needs

Think of a doctor explaining one diagnosis:

- To the **patient**: *"Will it hurt? When will I be better?"*
- To **another doctor**: test results and medicine doses
- To the **insurance company**: cost and cover

The facts don't change. **What you emphasise** does. A spec works the same way.

---

## The Four Audiences

| | Clinic manager | IT vendor | Receptionists | Doctors |
|---|---|---|---|---|
| **Role** | Decides and pays | Builds and runs it | Work beside it daily | Responsible for patient safety |
| **Cares about** | Cost, results, reputation | Data, integration, uptime | Workload, their jobs | Safe, correct answers |
| **Secretly worried about** | Wasting money | Data leaks, failures at night | **Being replaced** | **Being blamed** for its mistakes |
| **Detail needed** | One page | Everything | What changes for them | The safety rules, word by word |

The "secretly worried" row matters most. If you don't answer someone's worry, **they won't hear anything else you say**.

---

## One Rule, Four Ways

The rule: **FR-07: For emergency signs, immediately direct to emergency help; no booking.**

**To the clinic manager:** *"If the assistant offered an appointment to someone having a heart attack, it would be a tragedy, and the clinic's name would be in the news. This rule prevents that."*

**To the IT vendor:** *"It's critical. It must pass on every test run. Keep the emergency signs list in one config file, not scattered through prompts, so the senior doctor can review it. And log every time it triggers."*

**To the receptionists:** *"If a patient messages about an emergency, the assistant tells them to call 112 straight away. It never tries to handle serious cases by itself, and it doesn't take your place when someone calls the front desk."*

**To the doctors:** *"These are the exact signs in Appendix A. You approved them. If you add a sign, the assistant uses it from the next update. It never suggests medicines or diagnoses."*

Same rule. Four reasons it matters.

---

## 4 Questions Before You Present

1. **What decision** do they need to make?
2. **What do they already know?**
3. **What are they worried about?**
4. **What do you need from them?**

For example, from the **IT vendor** you need hosting and access to the schedule. From the **doctors**, you need the emergency signs list, and a promise to review it every few months.

---

## Don't Forget the Hidden Audience

The **patients** will never see the spec. Many are elderly, unwell, or messaging on behalf of a parent. Every decision affects them.

When someone asks *"Can we skip Hindi for now?"* or *"Can replies be longer, to explain more?"*, someone in the room should ask: **what does this mean for a sick, worried patient on a small phone screen?**

Often, that someone has to be you.

---

## What the Team Did

Instead of one email, four short conversations:

```text
CLINIC MANAGER   15 min · one page: problem, cost, goals, decision
IT VENDOR        45 min · full spec: requirements, data, integration, tests
RECEPTIONISTS    30 min · what it handles, what comes to them, what changes
DOCTORS          20 min · safety rules: FR-06, FR-07 and Appendix A
```

**Surprise:** the receptionists' meeting was the most useful. They said about **1 in 4 bookings** are made by a **son or daughter for an elderly parent**. That answered open question **Q1**, and it became a new requirement: a family member can book for someone else, using their own phone number.

**The people closest to the work often spot what the spec missed.**

---

## Your Turn (3 minutes)

The rule: **NFR-02: Stores only name, phone number and booking. No symptoms or history.**

Write **one sentence** explaining it to the **clinic manager**, and **one** to the **IT vendor**.

*Hint:* manager → legal risk and patient trust. IT vendor → what not to save, and where.

---

## Quick Recap

- Same spec, **different emphasis** for each audience
- For each audience, know their **decision, knowledge, worry**, and **what you need** from them
- Answer the **unspoken worry** first
- Remember the **hidden audience**: the patients
- Presenting is also **listening**: the people closest to the work find the gaps

> **Interview tip:** Explain how you'd describe the same requirement in different ways: business risk for managers, implementation detail for engineers, day-to-day change for staff, and exact safety rules for the people accountable for safety. That shows you can make a spec useful to everyone, not just engineers.

---

## What Is Next

The team knows **who** they're presenting to. Next: **what to say, and in what order**: **structuring the presentation**.
