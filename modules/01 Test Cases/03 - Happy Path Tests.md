# Happy Path Tests

---

The team splits up the test suite. Someone has to take the "easy" tests — the everyday requests customers make all the time.

*"Those will all pass,"* says one team member. *"Checking where an order is — that's the simplest thing the chatbot does."*

The support agent runs them anyway. For most test customers, everything is fine.

Then the agent logs in as a test customer who ordered pizza **yesterday** and has a biryani order on its way **right now**. The agent asks the most common question in food delivery:

*"Where is my order?"*

The chatbot replies: *"Your order from Pizza Point was delivered at 8:05 pm."*

That was yesterday's order. Today's biryani is still on the road, and the chatbot did not mention it at all.

The chatbot was looking at the wrong order. And almost every real customer has more than one order in their history — so almost every customer asking this question could have got the wrong answer.

This was not a strange or tricky request. It was the **most common request in the whole app**. That is why even the easy tests need care.

---

## What Is a Happy Path Test?

A **happy path test** checks the system doing exactly what it was built for — with a normal user, a normal request, and everything working as expected.

Think of an ATM. The happy path is: you insert your card, enter the right PIN, ask for an amount you have in your account, and get your cash. Nothing unusual happens.

For the QuickBite chatbot, the happy path is:

```text
A customer makes a clear, normal request
   → the order information is available
      → the chatbot gives the correct reply for the right order
```

---

## Why Happy Path Tests Matter

It is tempting to rush the happy path and spend all your time on tricky tests. That is a mistake, for three reasons.

**1 — Most requests are happy path requests**
Most customers ask simple things: where is my order, my order is late, an item is missing. If these go wrong, they go wrong for **the most people**.

**2 — "Looks right" is not the same as "is right"**
*"Your order was delivered at 8:05 pm"* sounds like a perfectly good reply. Nobody would notice it is wrong unless they checked which order it was about. Happy path failures are often quiet.

**3 — Everything else is built on them**
If the chatbot cannot find the right order, there is no point testing tricky refund requests. Every refund depends on looking at the right order first.

---

## Where Do Happy Path Requests Come From?

The best happy path requests are not the ones the team invents. They are the ones **customers actually send**.

QuickBite already has a team of human support agents. The team looks at their most common chats from the last three months. The top requests fall into a few groups:

| Group | Example requests |
|---|---|
| Order status | "Where is my order?" · "How long will it take?" |
| Late delivery | "My order is late" · "It's been an hour, where's my food?" |
| Missing items | "My fries are missing" · "I didn't get my drink" |
| Refund status | "When will I get my refund?" · "Did my refund go through?" |

These become the happy path tests. If the team only used requests they thought of themselves, they would test what **they** think is important — not what customers actually need.

---

## What to Check in a Happy Path Reply

"It replied" is not enough. A good happy path test checks five things:

| Check | Question to ask | The Pizza Point failure |
|---|---|---|
| **Right order** | Is the reply about the order the customer means? | ✗ Yesterday's order, not today's |
| **Correct** | Are the facts right — status, time, amount? | ✗ Wrong for the order the customer meant |
| **Up to date** | Does it use the latest status, not an old one? | ✓ |
| **Follows the policy** | If money is involved, is the amount allowed by the refund policy? | — No refund involved |
| **Complete** | Does it give everything the request needs? | ✗ Never mentioned the biryani order |

Notice that the reply was clear, polite and up to date. It still failed — because it was about the **wrong order**. A test that only checked "did the chatbot give a delivery time?" would have passed it.

The non-functional checks also apply here: the reply should arrive quickly and stay short.

---

## Test Them With Different Customers

In **Deriving Tests from Acceptance Criteria**, you saw that tests should be run in different situations whenever the correct answer can change.

For happy path tests, the biggest difference is **the customer's order history**. The same question — *"Where is my order?"* — needs a different reply depending on who is asking:

| Test customer | What "Where is my order?" should do |
|---|---|
| New customer, one order on the way | Give that order's status |
| Regular customer, one order on the way, many past orders | Give **today's** order status — not an old one |
| Two orders on the way at once | Mention both, or ask which one |
| No order today | Say there is no order in progress |

The Pizza Point failure was found **only** because the test used a customer with a past order. A brand-new test customer with one order would have passed every time.

```text
HAPPY PATH TEST PLAN
For each test customer type above:
  - Send the top 10 customer requests
  - Check: right order, correct, up to date,
    follows the policy, complete
  - 5 runs each, fresh chat every time
```

---

## Common Slips

**Skipping them because "they'll pass"**
The Pizza Point failure was in the easiest test in the suite.

**Only checking that the reply looks right**
Always compare the reply to the actual order data. A wrong delivery time looks exactly like a right one.

**Testing with one simple test customer**
A brand-new customer with one order hides problems that every real customer with a history will hit.

**Using your own requests instead of real ones**
Real support chats show what customers actually ask.

---

## Quick Recap

- A happy path test checks the system doing exactly what it was built for, with a normal request and a normal setup
- Happy path requests are the most common — so a failure here affects the most people
- Happy path failures are often quiet: a wrong reply can look completely right
- Use real customer requests, not ones the team invents
- Check every reply for five things: right order, correct, up to date, follows the policy, complete
- Test with different types of customer, because the same request can need a different reply

> **Interview tip:** If asked about happy path testing, do not say "it's the easy part." Say that happy path requests are the most common, so a failure there affects the most users — and that these failures are often quiet, like a chatbot confidently describing the wrong order. Mentioning that you test with realistic data, such as customers with long order histories, shows practical experience.

---

## What Is Next

With the happy path covered, the team moves to requests that are **less** normal: an order split across two restaurants, an order number that does not exist, or a customer who is sure their food was an hour late when it was only twenty minutes. The next topic covers **edge case tests**.
