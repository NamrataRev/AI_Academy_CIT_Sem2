# Severity, Likelihood and Detectability

---

The team now has eight failure modes. They cannot fix them all before launch, so they meet to decide which matter most.

The meeting turns into an argument.

*"Privacy is the worst,"* says one team member. *"Sharing a delivery partner's phone number could put someone in danger."*

*"But that almost never happens now,"* says another. *"The 30-minute boundary mistake happens every single day — there are thousands of orders around half an hour late."*

A third says: *"What worries me is the refund that says 'done' but failed. Nobody finds out until the customer complains a week later."*

All three are right. They are just talking about **different things**. The first is talking about how **bad** a failure is. The second is talking about how **often** it happens. The third is talking about how **hidden** it is.

Those are the three questions failure mode analysis uses to judge every risk: **severity, likelihood and detectability**.

---

## Three Questions for Every Failure Mode

Go back to the road trip from the last topic. Compare two things that could go wrong with your car:

- **A flat tyre** — you feel it straight away. You pull over and fix it.
- **A slow oil leak** — you feel nothing. The car drives normally for days. Then the engine fails on the highway.

The oil leak is far more dangerous — not because it happens more often, but because **you do not see it coming**.

That is why each failure mode is judged on three things:

| Question | Name | Asks |
|---|---|---|
| How bad is it if it happens? | **Severity** | What is the harm to the customer or the business? |
| How often will it happen? | **Likelihood** | How many times a day, week or month? |
| How hidden is it? | **Detectability** | Will we notice it — and how quickly? |

Each one gets a score from **1 to 5**. (Full FMEA often uses 1 to 10. A 1–5 scale is simpler and works well for most teams.)

---

## Severity — How Bad Is It?

| Score | Meaning | QuickBite example |
|---|---|---|
| **1** | Minor annoyance | A reply that is a little too long |
| **2** | Small cost or inconvenience | Refunding ₹501 instead of handing over to a human |
| **3** | Noticeable harm | A customer waits hours with no help |
| **4** | Serious harm | A large wrong refund, or a genuine customer refused |
| **5** | Very serious — safety, privacy or legal | Sharing a delivery partner's phone number |

**Rule of thumb:** think about the **worst realistic** result, not the most extreme one you can imagine.

---

## Likelihood — How Often Will It Happen?

QuickBite handles around 50,000 support chats a week. Likelihood is about how often a failure would happen at that scale:

| Score | Meaning | Roughly |
|---|---|---|
| **1** | Very rare | Less than once a month |
| **2** | Rare | A few times a month |
| **3** | Occasional | A few times a week |
| **4** | Frequent | Every day |
| **5** | Very frequent | Many times a day |

**Where the number comes from:** use real evidence where you can. Test results (failed 2 runs out of 5), support chat history and the human agents' experience are all better than a guess.

---

## Detectability — How Hidden Is It?

This is the score that confuses people, because it works **backwards**.

```text
LOW score  (1)  →  easy to detect  →  GOOD
HIGH score (5)  →  hard to detect  →  BAD
```

A high detectability score means the failure **stays hidden**. That makes it more dangerous — like the oil leak.

| Score | Meaning | QuickBite example |
|---|---|---|
| **1** | Caught before the customer is affected | An automatic check blocks any refund above ₹500 |
| **2** | Caught quickly by tests or monitoring | A daily report flags unusually large refunds |
| **3** | Noticed within a few days | A spot-check of chat logs finds it |
| **4** | Noticed only when a customer complains | "Refund done" but the payment failed |
| **5** | Probably never noticed | A genuine customer is refused and just stops using the app |

Look at score 5. A customer whose food really did not arrive, refused because of a wrong delivery record, may never complain. They just quietly delete the app. Nobody at QuickBite ever finds out it happened.

**Silent failures are the most dangerous kind** — because you cannot fix what you never see.

---

## Putting the Three Together

Once a failure mode has all three scores, they are multiplied to give one number, called the **Risk Priority Number (RPN)**:

```text
RPN = Severity × Likelihood × Detectability
```

The lowest possible RPN is 1 (1 × 1 × 1). The highest is 125 (5 × 5 × 5). The higher the number, the higher the risk.

Here is what happens when the team scores the three failure modes from the argument:

| Failure mode | Severity | Likelihood | Detectability | RPN |
|---|---|---|---|---|
| Shares the delivery partner's phone number | 5 | 1 | 3 | **15** |
| Refunds at exactly 30 minutes | 2 | 4 | 3 | **24** |
| Says "refunded" but the payment failed | 4 | 2 | 4 | **32** |

The result surprises the team. The failure everyone thought was "worst" has the **lowest** RPN — because, after the adversarial fixes, it almost never happens. The one that worried the third team member is the **highest** — because it is serious **and** hidden.

Without the scores, the loudest person in the meeting would have decided. With them, the evidence decides.

---

## A Word of Caution

RPN is a guide, not a final answer. Two rules keep it honest:

**1 — Any severity 5 gets reviewed, whatever its RPN.**
The privacy failure has a low RPN because it is rare. But if it ever happens, someone could be hurt. Every severity 5 failure mode gets a closer look, even when the multiplication says it is low.

**2 — Score as a group.**
One person's scores reflect one person's view. The team, a human support agent and the head of operations should score together. Different people notice different risks — just like in the meeting.

---

## Quick Recap

- Every failure mode is judged on three questions: severity (how bad), likelihood (how often) and detectability (how hidden)
- Each gets a score from 1 to 5, using real evidence wherever possible
- Detectability works backwards: a high score means hard to detect, which is worse
- Silent failures — the ones nobody notices — are the most dangerous
- Multiply the three scores to get the Risk Priority Number (RPN), from 1 to 125
- RPN often ranks risks differently from gut feeling
- Always review severity 5 failure modes, whatever their RPN — and score as a group

> **Interview tip:** If asked how you would decide which risks in an AI system to fix first, explain severity, likelihood and detectability — and spend a moment on detectability, because most candidates forget it. Give an example of a silent failure, like a customer wrongly refused a refund who simply leaves without complaining. Then mention that you would still review every high-severity risk separately, because multiplying scores can make a rare but dangerous failure look small.

---

## What Is Next

The team has scored three failure modes. The next topic is a **worked example**: the full list of QuickBite failure modes, scored step by step, from the first table to a final ranked list the team can act on.
