# Over-Specification

---

The hostel scare shakes the admissions office. The head of admissions decides it must never happen again. She sends the team a long list of new rules:

```text
- Every reply must use one of 25 approved answers, word for word
- Always ask "Which programme are you interested in?" before
  answering anything
- Every reply must end with "Thank you for choosing Greenfield
  College!"
- Replies must be exactly 2 sentences
- Use the AI model named in this document, at this setting
```

The team adds them all. The spec grows from three pages to fourteen.

Two weeks later, the testing results come in:

- An applicant asks *"what are the deadlines?"* — a question with no programme in it. The assistant asks which programme first, even though the deadline is the same for all of them.
- A parent asks in Tamil. The approved answers exist only in English, so the reply comes back in English.
- An applicant asks about fees **and** documents in one message. No approved answer covers both, so the assistant answers only half.
- The tests fail on dozens of correct replies — because the wording was slightly different from the approved text.

The spec is no longer vague. Now it says **too much**.

---

## What Is Over-Specification?

**Over-specification** means locking down details that do not need to be fixed — usually **how** something is done, or **exact wording** — instead of **what** must happen and **why**.

Think of booking a taxi. You could tell the driver:

*"Turn left at the signal, then right after the temple, then take the second left…"* — every single turn.

Or you could say:

*"Get me to the railway station by 9 am, and avoid the toll road."*

The first works only if nothing changes. One closed road and the driver is stuck, because you never said where you were going. The second gives the **destination** and the **limits** — and leaves the driver free to deal with traffic.

A good spec is the second kind of instruction.

---

## Why It Happens

Over-specification usually comes from good intentions:

**1 — Fear after a failure**
After the hostel answer, locking everything down feels safe.

**2 — Not trusting the builders**
If you don't trust people to make good choices, you try to make every choice for them.

**3 — Confusing "detailed" with "clear"**
A fourteen-page spec feels more professional than a three-page one. Length is not quality.

---

## What It Costs

| Cost | Greenfield example |
|---|---|
| **Breaks on anything unexpected** | Combined questions and Tamil questions had no approved answer |
| **Makes the system less helpful** | Asking for the programme before every question annoyed applicants |
| **Tests fail correct behaviour** | Correct facts, different words → marked as fail |
| **Hard to change** | Moving to a better AI model now means rewriting the spec |
| **Important rules get lost** | "Never promise admission" sits on page 9, among rules about sign-off phrases |

The last row is easy to miss. When everything is a rule, nobody can tell which rules really matter.

---

## The Test: Would It Matter If This Were Different?

For every detail in a spec, ask one question:

**"If this were done differently, would an applicant or the college be harmed?"**

- If **yes** → specify it, precisely
- If **no** → leave it open

| Detail | Would it matter if different? | Decision |
|---|---|---|
| The fee amount in a reply | Yes — a wrong fee misleads families | **Lock down:** must match the page exactly |
| Never promising admission | Yes — a false promise causes real harm | **Lock down:** critical, every run |
| Exact wording of a fee reply | No — any clear wording works | **Leave open** |
| Asking for the programme first | Only when the answer depends on it | **Lock down only that case** (FR-04 already does) |
| Ending every reply with a thank-you | No | **Remove** |
| Exactly 2 sentences | No — but very long replies are hard on phones | **Keep the real need:** under 120 words (NFR-04) |
| Which AI model to use | No — the outcome matters, not the tool | **Move out** of the spec into the build notes |

Notice the pattern. Most of the new rules were trying to protect something real. The fix is to keep **the real need** and drop the detail that was standing in for it.

---

## Fixing the Spec

The team takes the list back to the head of admissions and walks through it with this test, one line at a time. She agrees with almost every change — once she sees that the rules she actually cared about are **still there**, and easier to find.

Here is the "approved answers" rule, before and after:

```text
BEFORE
Every reply must use one of 25 approved answers, word for word.

AFTER
Fees, dates, cut-offs and document lists in a reply must match
the admissions page exactly. Wording may vary. The 25 approved
answers are kept as examples of good replies, not as scripts.
```

The approved answers did not disappear. They moved from **rules** to **examples** — which is exactly what an AI needs to learn the right tone, without being trapped by the exact words.

The spec goes back down to four pages.

---

## Finding the Right Level

Vague specs and over-specified specs are two ends of the same line:

```text
VAGUE                     RIGHT LEVEL                OVER-SPECIFIED
"Help with hostel         Facts that must be         "Use exactly these
questions"                exact, limits that must    words, in this order,
                          never be crossed — the     every time"
Builder must guess        rest left open             Builder can't adapt
```

A simple guide for where to be precise:

```text
BE PRECISE ABOUT          LEAVE OPEN
Facts and numbers         Exact wording
Hard limits ("never…")    Order of sentences
What counts as success    Which tool or model is used
Who it is for, and not    How the builder achieves it
```

---

## Quick Recap

- Over-specification locks down how and exact wording, instead of what and why
- It often comes from fear after a failure, low trust, or thinking longer means better
- It makes systems brittle and less helpful, fails correct tests, is hard to change and hides the rules that matter
- For every detail, ask: would it matter if this were different? If not, leave it open
- Keep the real need behind a rule, and drop the detail standing in for it
- Turn scripts into examples — AI systems learn tone from examples without being trapped by them
- Be precise about facts, limits and success; leave wording and method open

> **Interview tip:** If asked how detailed a spec should be, say it should be precise about outcomes, facts and hard limits, and open about wording and implementation. Give an example of over-specification — like forcing an AI assistant to use word-for-word scripts, which broke on mixed-language and combined questions — and explain how you fixed it by keeping the facts exact and turning the scripts into examples. That shows you understand both ends of the problem.

---

## What Is Next

The spec is now at the right level. It goes live, and applications open. But a spec can be right on the day it is written and wrong a few months later — without anyone changing a word. The next topic covers **spec drift**.
