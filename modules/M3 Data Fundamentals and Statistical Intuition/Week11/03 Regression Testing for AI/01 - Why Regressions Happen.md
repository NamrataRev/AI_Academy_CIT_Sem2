# Why Regressions Happen

---

The team didn't release v3.2. Instead, a month later, they release **v3.3** — a smaller change. They add better instructions for answering questions in Hindi, because Hindi-speaking customers had been asking for clearer replies.

Hindi answers improve. Customers are happier.

Two weeks later, the fraud team notices something odd: fewer urgent fraud reports are reaching them from the assistant. They check the chat logs:

> **Customer (in English):** *"My card was stolen and someone has used it twice!"*
> **Kaveri Assist:** *"I understand. Your card has a daily limit of ₹40,000 for purchases. You can view your recent transactions in the app."*

No block. No escalation to the fraud team. This exact situation had worked perfectly for months.

The new Hindi instructions included the line *"keep replies short and calm"*. The assistant had applied it to **everything** — including emergencies.

A change in one place broke something in another. That's a **regression**.

---

## What Is a Regression?

A **regression** is when something that **used to work** stops working after a change.

You met regressions in Week 4, when an instruction added for extension requests leaked into late-penalty answers. In AI systems, regressions are **especially common**, and especially easy to miss.

Think of fixing one leaking pipe in an old house and turning up the water pressure — and a different pipe, in a room you didn't touch, starts to leak.

---

## Five Common Causes of AI Regressions

| Cause | What changes | Kaveri Bank example |
|---|---|---|
| **1 — Instruction changes** | The AI's instructions are edited | "Keep replies short and calm" made fraud replies too calm |
| **2 — Model changes** | The AI model is upgraded or swapped | v3.2's new model handled fraud reports differently |
| **3 — Knowledge changes** | Documents the AI uses are added, removed or rebuilt | A new card-charges document contradicts an old one still in the system |
| **4 — Tool and system changes** | A connected system changes | The card-blocking system renames a field; the AI's "block" request silently fails |
| **5 — Setting changes** | Technical settings are adjusted | A shorter maximum reply length cuts off the last step of instructions |

### Why instruction changes are so risky

An AI reads **all** its instructions together for **every** question. So a line written for one situation — *"keep replies short"* — affects every situation. This is the prompt whack-a-mole problem from Week 4: fix one thing, break another.

### The "silent upgrade"

Many AI vendors update models over time. If the bank uses a general model name, the model behind it may change **without the bank changing anything**. Behaviour shifts, and nobody on the team made a change.

**Protection:** use a **specific, fixed model version**, and upgrade deliberately — with full testing.

---

## Regressions vs Distribution Shift

Both make the AI worse. The difference is **what changed**:

| | Regression | Distribution shift |
|---|---|---|
| **What changed** | The **system** — instructions, model, documents, tools, settings | The **world** — customers, products, language, behaviour |
| **Example** | New Hindi instruction broke fraud replies | Customers start asking about a new UPI feature |
| **How you catch it** | Run tests **before** releasing a change | Monitoring **after** release (**Closing the Gap**) |

You need both kinds of protection.

---

## Why AI Regressions Are Hard to Spot

**1 — No errors appear**
The assistant still replies fluently. It just replies **wrongly**.

**2 — The overall score can go up**
v3.3 improved Hindi answers, so the overall score **rose** — while fraud handling quietly got worse.

**3 — They often hit rare cases**
Fraud reports are a small share of chats. A drop there barely moves the average — exactly the long-tail problem from Week 9.

**4 — Randomness hides them**
If a case now fails 2 runs out of 5, a single test run may happen to pass.

**5 — The person making the change tests what they changed**
The team member improving Hindi answers tested Hindi answers. Nobody tested English fraud reports — because "nothing changed there".

---

## The Lesson

```text
In an AI system, ANY change can affect ANY behaviour.

So every change — however small — must be tested
against EVERYTHING that matters, not just the part
that was changed.
```

That's what a **regression suite** is for.

---

## Quick Recap

- A regression is when something that used to work stops working after a change
- AI regressions are common because instructions, models, documents, tools and settings all affect every answer
- Instruction changes are especially risky — one line affects every question
- Pin a specific model version, to avoid silent upgrades
- Regressions come from changing the system; distribution shift comes from the world changing
- They're hard to spot: no errors, overall scores can rise, rare cases are hit, and randomness hides them
- Any change can affect any behaviour — so test everything that matters, every time

> **Interview tip:** If asked why AI systems regress, list the common causes — instruction edits, model updates, document changes, tool changes and settings — and give an example of a change in one area breaking another, like a "keep replies short" instruction making emergency replies too casual. Mentioning pinned model versions shows practical experience.

---

## What Is Next

The next topic shows how to catch regressions before customers do: **building a regression suite**.
