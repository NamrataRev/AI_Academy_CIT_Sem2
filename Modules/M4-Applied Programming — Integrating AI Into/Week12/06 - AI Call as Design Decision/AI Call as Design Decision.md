# AI Call as Design Decision

---

Once you know how to call an AI model, it's tempting to use it for everything. But think about a calculator app that sends **"what is 245 × 18?"** to an AI model:

- It takes **2 seconds** instead of an instant
- It **costs money** every time
- It might occasionally get the answer **wrong**
- It **stops working** if the AI service is down

Normal code gets 4,410 instantly, for free, and is right every single time.

Calling an AI model is not just a coding step — it's a **design decision**. Every AI call adds cost, delay, uncertainty and a dependency on another service. So before writing one, ask: **does this task actually need AI?**

---

## What AI Is Good At — and What Code Is Good At

| Normal code is best for | AI is best for |
|---|---|
| Exact calculations — totals, EMIs, dates | Understanding free text written in many different ways |
| Fixed rules — "if length > 1,000, reject" | Summarising or rewriting text |
| Looking up stored facts — a fee, a due date | Sorting messy text into categories |
| Checking formats — email, phone number | Handling mixed languages and spelling mistakes |
| Anything that must be **identical every time** | Tasks where the input is too varied to write rules for |

A simple test: **"Could I write clear rules for this that would work almost every time?"**

- **Yes** → use code
- **No — the input is too varied or the task needs understanding** → consider AI

### Everyday examples

| Task | Use | Why |
|---|---|---|
| Calculate GST on a bill | **Code** | Exact maths, same every time |
| Check a phone number has 10 digits | **Code** | A simple fixed rule |
| Look up a student's fee due date | **Database lookup** | A stored fact — AI might make one up |
| Summarise a 3-page complaint letter | **AI** | Needs understanding of language |
| Sort app reviews into "bug", "feature request", "praise" | **AI** | People describe the same thing in hundreds of ways |
| Translate a message from Tamil to English | **AI** | Language understanding |

Notice the third row. If a task needs an **exact fact**, get it from where the fact is stored. Asking an AI to "know" a fee or a date risks a confident, wrong answer.

---

## The Cost of Every AI Call

Each AI call brings five things with it:

| | What it means |
|---|---|
| **Cost** | You pay for every call — covered in **Tokens and Pricing** |
| **Time** | Usually one to several seconds, compared to milliseconds for code |
| **Uncertainty** | The answer can vary, and can occasionally be wrong — you saw this in Week 11 |
| **Dependency** | If the AI service is slow or down, your feature is too |
| **Data sharing** | The text is sent to another company's service — check it's allowed (**Data Provenance**, Week 8) |

None of these mean "don't use AI". They mean: **use it where it's worth these costs.**

---

## Often the Best Answer Is Both

Most good systems **combine** code and AI. Each does what it's best at.

Here's how the Complaint Analyser splits the work:

| Step | Done by | Why |
|---|---|---|
| Check the text length and format | **Code** (Pydantic) | Fixed rules |
| Reject duplicate complaints | **Code** | Exact comparison |
| Work out the **category** | **AI** | Students describe problems in many ways and languages |
| Write a one-line **summary** | **AI** | Needs language understanding |
| Suggest a **priority** | **AI** | Needs judgement about the situation |
| **Force "high" priority** if the text mentions fire, injury or electric shock | **Code** | A safety rule must work **every** time — not most of the time |
| Check the AI's answer is valid | **Code** | Covered in **Output Validation** (Week 13) |
| Save the result | **Code** | Exact storage |

Look at the safety rule. An AI will **usually** mark *"sparks coming from the switchboard"* as urgent. But "usually" isn't good enough for safety — so a simple keyword rule **guarantees** it. This is the **hard guardrail** idea from **Spec as Guardrail** (Week 5): AI for judgement, code for rules that must never fail.

```text
Student's text
      ↓
CODE:  valid? duplicate?           ✗ → reject
      ↓
AI:    category, priority, summary
      ↓
CODE:  safety keywords? → force "high"
       AI answer valid? → if not, fallback
      ↓
CODE:  save and respond
```

---

## Choosing a Model

If a task does need AI, the next decision is **which model**. AI providers usually offer a range — from **small, fast, cheap** models to **large, powerful, more expensive** ones. Anthropic, for example, offers smaller, faster models and larger, more capable ones, under different names.

| | Smaller models | Larger models |
|---|---|---|
| **Speed** | Faster | Slower |
| **Cost per call** | Much lower | Much higher |
| **Good for** | Simple, clear tasks — sorting, short summaries, extracting fields | Complex reasoning, long documents, difficult writing |
| **Example** | Sorting a complaint into 5 categories | Analysing a 40-page policy document |

**Rule of thumb:** start with the **smallest model that does the job well enough** — and prove "well enough" with tests, as you learned in Week 11. Move to a larger model only if the tests show you need to.

For the Complaint Analyser — a short text, five categories, a one-line summary — a **small, fast model** is a sensible starting point.

---

## A Decision Checklist

Before adding an AI call, answer these questions:

```text
1. Can simple code or a lookup do this reliably?
   → If yes, use code.

2. If AI is needed, which part EXACTLY needs it?
   → Use AI only for that part; keep the rest in code.

3. Are there rules that must ALWAYS hold?
   → Enforce them in code, not in the AI's instructions.

4. What's the smallest model that does it well enough?
   → Test it before choosing a larger one.

5. What happens if the AI is slow, wrong or down?
   → Plan a fallback (Week 13).

6. Is it OK to send this data to an AI service?
   → Remove personal details that aren't needed.
```

---

## Quick Recap

- Calling an AI model is a design decision — it adds cost, delay, uncertainty, a dependency and data sharing
- Use code for exact calculations, fixed rules, stored facts and anything that must be identical every time
- Use AI for understanding varied text — categorising, summarising, translating
- Get exact facts from where they're stored, not from an AI
- Most good systems combine both; rules that must never fail belong in code
- Start with the smallest model that does the job well enough, proven by tests

> **Interview tip:** If asked when you'd use an LLM in a system, say you'd use it only for the parts that genuinely need language understanding — like categorising free text — and keep exact calculations, lookups and safety rules in deterministic code. Mentioning that you'd start with the smallest model that passes your evaluation shows cost awareness.

---

## What Is Next

You've decided **where** to use AI and which kind of model. Next: how much will it actually **cost**? The next section, **Cost Model**, starts with **tokens and pricing**.
