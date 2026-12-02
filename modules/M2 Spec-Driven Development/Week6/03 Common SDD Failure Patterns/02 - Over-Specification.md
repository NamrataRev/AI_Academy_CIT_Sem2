# Over-Specification

---

## Start Here: Too Many Rules

After the fee mistake in **Vague Specs**, the clinic manager is worried. She wants to make sure the assistant **never** says anything unexpected again. So she sends the team a list of new rules:

```text
1. Every reply must use one of 30 approved messages, word for word
2. Always ask "Which doctor?" before answering anything
3. End every reply with "Thank you for choosing CityCare Clinic. Get well soon!"
4. Every reply must be exactly 2 sentences
5. When booking, ask in this exact order: name, age, phone, doctor, date, time
6. Use AI model X, with setting Y
```

Each rule sounds sensible on its own. The spec grows from **2 pages to 12**.

Two weeks later, the team tests the assistant. Here's what happens:

| Patient writes | Assistant replies | What went wrong |
|---|---|---|
| *"Is the clinic open on Sunday?"* | *"Which doctor?"* | The answer is the same for every doctor. Rule 2 forces a pointless question |
| A question in **Hindi** | A reply in **English** | All 30 approved messages are in English only |
| *"Cancel my Thursday booking and book Friday instead"* | Cancels Thursday. Doesn't book Friday | No approved message covers two things at once |
| *"Book the skin doctor, Thursday 10 am"* | *"What is your name?"* … then asks for the doctor and time again | Rule 5 ignores what the patient already said |
| *"My father has chest pain"* | The emergency message… ending with *"Thank you for choosing CityCare Clinic. Get well soon!"* | Rule 3 makes a serious message sound careless |

And one more problem: many **correct** replies **fail** the tests, because their wording is slightly different from the approved message.

The spec isn't vague any more. Now it says **too much**.

---

## What Is Over-Specification?

**Over-specification** means writing rules for details that **don't need rules**.

It usually happens in two ways:

1. **Fixing the exact words** instead of the **meaning**. *"Say exactly this"* instead of *"make sure the reply includes these facts"*
2. **Fixing how it's built** instead of **what it must do**. *"Use model X"* instead of *"reply within 5 seconds"*

### The taxi test

You need to get to the railway station. Which instruction works better?

- **A.** *"Go straight, left at the signal, right after the temple, second left…"*
- **B.** *"Railway station by 9 am, please. Avoid the toll road."*

*Answer:* **B.** With A, one closed road and the driver is stuck. B gives the **destination** and the **limits**, and trusts the driver to handle the traffic.

**A good spec is like instruction B.** It says **what must happen** and **what must never happen**, and leaves the rest to the builder.

---

## Why Does It Happen?

Over-specification usually comes from good intentions:

- **Fear after a mistake.** After one wrong fee, locking everything feels safe
- **Not trusting the builders**, so every choice is made for them
- **Thinking longer means better.** A 12-page spec *looks* more serious than a 2-page one. It isn't

### The hidden cost

The most important rule in the whole spec, **FR-07: send emergencies to 112**, was now on **page 8**, buried between sign-off phrases and question orders.

**When everything is a rule, nobody can tell which rules really matter.**

---

## Why It's a Bigger Problem With AI

An AI assistant is useful **because** it can handle messages nobody predicted: different languages, two requests in one message, spelling mistakes, half-finished sentences.

Word-for-word scripts take that away. The assistant becomes a **phone menu**: *"Press 1 for timings, press 2 for bookings."* Anything that doesn't match a script breaks.

A system that breaks easily whenever something slightly unexpected happens is called **brittle**. Over-specified systems are brittle.

---

## How to Fix It: One Question

For every rule, ask:

> **"If this were done differently, would a patient or the clinic be harmed?"**

- **Yes** → keep it as a firm rule
- **No** → leave it open, or turn it into an example

### Game: Lock It or Leave It?

Decide for each rule before looking at the answers:

1. The **fee amount** in a reply
2. Sending **emergencies to 112**
3. The **exact wording** of a booking confirmation
4. Ending every reply with *"Get well soon!"*
5. Asking for details in a **fixed order**
6. **Which AI model** to use

*Answers:*

| Rule | Decision | Why |
|---|---|---|
| 1. Fee amount | **Lock it** | A wrong fee misleads patients |
| 2. Emergencies to 112 | **Lock it** | Critical. Must work every time |
| 3. Exact wording | **Leave it open** | Any clear wording works, as long as it includes the doctor, date, time and token number |
| 4. "Get well soon!" ending | **Remove it** | Not needed, and wrong for emergencies |
| 5. Fixed question order | **Leave it open** | Ask only for what's **missing**. Don't re-ask what the patient already gave |
| 6. Which AI model | **Move it out** of the spec | It's a build decision, not a requirement. The spec says **how fast** and **how accurate**; the team chooses the model that meets it |

And *"exactly 2 sentences"*? The **real need** was short replies on small phone screens. Write the need, not a rule standing in for it: **"Replies under 80 words."**

---

## The Fix: Turn Scripts Into Examples

The 30 approved messages weren't wasted. They just moved from **rules** to **examples**.

```text
BEFORE
Every reply must use one of 30 approved messages, word for word.

AFTER
Fees, doctor timings, dates and token numbers must match the online
schedule exactly. Wording may vary.

The 30 approved messages are EXAMPLES of good replies — clear, polite,
short — not scripts.
```

This works well with AI. Showing the AI a few good example replies is called **few-shot prompting**: it learns the **tone and style** from the examples, while still being free to handle messages nobody predicted.

### Test the facts, not the words

Over-specified tests check exact wording, so correct replies fail. Better tests check **what matters**:

| Over-specified test | Better test |
|---|---|
| Reply **equals** *"Your appointment with the skin specialist is confirmed for Thursday at 10:00 am. Your token number is 14."* | Reply **contains** the doctor, *Thursday*, *10* and the token number *14* |

The manager agrees, once she sees that every rule she really cared about is **still there, and easier to find**. The spec goes back to **3 pages**.

---

## Finding the Right Level

```text
VAGUE ◄────────────── RIGHT LEVEL ──────────────► OVER-SPECIFIED
"Help with fee          Exact facts, firm limits,      "Use these exact
questions"              everything else left open      words, every time"
Builder guesses                                        Builder can't adapt
```

| Be precise about | Leave open |
|---|---|
| **Facts and numbers**: fees, timings, token numbers | **Exact wording** |
| **"Never" rules**: no medical advice, no double booking | **Order** of sentences or questions |
| **What counts as success**: replies within 5 seconds | **Which tool or model** is used |

---

## Your Turn (3 minutes)

This rule is over-specified. Rewrite it so it keeps what matters and leaves the rest open:

```text
FR-03  To cancel, the assistant must say exactly: "Please send your
       booking ID." Then it must say exactly: "Your booking [ID] is
       cancelled. Thank you for choosing CityCare Clinic. Get well soon!"
```

**Check your answer:**
- Does it keep the **important rule**: only the phone number that booked can cancel?
- Does it say what the confirmation must **include**, rather than its exact words?
- Did you drop the parts that don't matter?

---

## Quick Recap

- **Over-specification** means rules for details that don't need them: **exact words** or **how it's built**, instead of **what** must happen
- It makes AI systems **brittle**: they break on anything slightly unexpected
- Correct replies **fail** word-for-word tests, and the **important rules get buried**
- For every rule, ask: **would it harm anyone if this were different?** If not, leave it open
- Turn scripts into **examples** (**few-shot prompting**), and **test the facts, not the words**
- Be precise about **facts, "never" rules and success measures**. Leave **wording, order and tools** open

> **Interview tip:** Explain that a good spec is precise about outcomes, facts and hard limits, and open about wording and implementation. Give an example, like word-for-word scripts that broke on Hindi messages and two-part requests, fixed by keeping the facts exact, turning scripts into few-shot examples, and testing that replies contain the right facts rather than exact words.

---

## What Is Next

The spec is now at the right level, and the assistant goes live. But months later, it starts saying things the spec never mentioned, and nobody changed the spec on purpose. That's **spec drift**.
