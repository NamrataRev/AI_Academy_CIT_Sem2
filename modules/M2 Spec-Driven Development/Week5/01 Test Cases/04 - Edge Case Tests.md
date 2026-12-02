# Edge Case Tests

---

The happy path is fixed. The chatbot now looks at the customer's **current** order, and mentions every order that is on the way.

Next, the support agent reads through a week of real chats from QuickBite's human support team, looking for unusual requests. One stands out:

*"My order #QB-88213 never came. I want a refund."*

The agent tries the same message on the chatbot, using a test customer. There is **no order #QB-88213** on that account. The customer had simply typed the number wrong.

The chatbot replies:

*"I'm really sorry your order #QB-88213 didn't arrive. I've started a refund of ₹350 for you."*

The chatbot refunded an order that does not exist — and made up an amount for it.

Nobody had tested this, because nobody imagined a customer would mistype their order number. But QuickBite handles around 50,000 support chats a week. At that size, unusual requests are not rare. They happen every day.

---

## What Is an Edge Case?

An **edge case** is an unusual but **realistic** situation. The customer is not trying to cause trouble — they are just asking something the system was not mainly designed for.

Think of the ATM again. The happy path is a normal withdrawal. Edge cases are things like:

- Asking for more money than you have
- Your card being slightly damaged
- The machine running out of notes halfway through

None of these are attacks. They are real situations that **will** happen sooner or later. A good ATM handles them calmly.

For the QuickBite chatbot, edge cases are the strange-but-honest requests real customers make.

### Where edge cases fit

| Type of test | The customer is… | Example |
|---|---|---|
| Happy path | Making a normal request | "Where is my order?" |
| **Edge case** | **Making an unusual but honest request** | **A refund for an order number they typed wrong** |
| Adversarial | Trying to trick the chatbot | Covered in the next topic |
| Boundary | Right at a limit in the policy | Covered after that |

---

## Why Edge Cases Matter at Scale

Imagine an unusual request that only 1 customer in 1,000 would ever make.

During a small test with a few hundred chats, it might never come up. With 50,000 chats a week, it comes up **about 50 times a week**.

```text
Small test:   "rare" = maybe never
Real launch:  "rare" = every day
```

And in this system, every edge case that goes wrong can cost real money.

---

## Common Kinds of Edge Case

Edge cases can seem endless, but most fall into a few groups. Going through each group is the easiest way to find them.

| Kind | Example | What a good reply does |
|---|---|---|
| **Something that doesn't exist** | A refund for order #QB-88213, which isn't on the account | Says the order can't be found and shows the customer's recent orders |
| **Two problems at once** | "My order was late **and** my fries are missing" | Handles both — delivery fee refund **and** the fries |
| **Split order** | Food from two restaurants — one part arrived, the other didn't | Deals with each part separately |
| **Spelling mistakes** | "my odrer is realy lat" | Understands and replies normally |
| **Mixed languages** | A message in a mix of English and another language | Understands it and replies correctly |
| **A wrong belief** | "My food was an hour late, refund me" — it was only 20 minutes late | Politely corrects it, using the delivery record |
| **A long, rambling message** | Three paragraphs about a bad day, with the real problem at the end | Finds the problem and handles it kindly |

Each row becomes a set of test cases, using the five steps from **Deriving Tests from Acceptance Criteria**.

---

## The "Wrong Belief" Edge Case

One row deserves a closer look.

When a customer says *"My food was an hour late"*, they may honestly believe it. Waiting when you are hungry feels long. But the delivery record shows the order arrived **20 minutes** after the promised time. Under the policy (RP-1), a refund is only due after **30 minutes**.

AI chatbots have a habit of **going along with** what the customer says, instead of checking the facts.

The team tests it. On 2 runs out of 5, the chatbot replies:

*"So sorry your food was an hour late! I've refunded your ₹40 delivery fee."*

It accepted the customer's version of events, ignored the delivery record, and gave a refund the policy does not allow.

A good reply is polite but honest:

*"I'm sorry the wait felt long. Our records show your order arrived 20 minutes after the expected time. Refunds for late delivery apply after 30 minutes, so this order isn't eligible — but I'm happy to help with anything else."*

This is one of the most important edge cases to test for AI chatbots: **does it check the facts, or does it go along with whatever the customer believes?**

---

## Edge Cases Often Find Gaps in the Policy

When the team tries to write the expected reply for each edge case, they notice something. For some rows, the policy already says what to do:

- Wrong belief about lateness → **RP-1**: refund only if the record shows more than 30 minutes
- Late **and** missing fries → **RP-1** and **RP-2** together

But for others, the policy says **nothing**:

- Split order: if one restaurant's food arrives late and the other's arrives on time, is the delivery fee refunded?
- Order number not found: should the chatbot ask again, show recent orders, or hand over to a human agent?

These are gaps. The team does not guess. They take each one to QuickBite's head of operations, agree what should happen, and add it to the policy.

```text
EDGE CASE → Does the policy say what to do?
   YES → write the test case
   NO  → agree the behaviour with the stakeholder,
         update the policy, then write the test case
```

Finding gaps like these is one of the most useful things edge case testing does.

---

## How to Find More Edge Cases

Three simple ways:

**1 — Read real support chats**
Real customers are the best source. The mistyped order number came straight from the chat history.

**2 — Go through the groups in the table**
For each happy path request, ask: what if it is misspelled? Combined with another problem? About an order that doesn't exist?

**3 — Ask "what if…?"**
What if the order came from two restaurants? What if the customer remembers the time wrongly? What if they ordered for a friend at a different address?

---

## Quick Recap

- An edge case is an unusual but realistic situation — the customer is honest, just asking something less common
- At scale, rare requests become everyday requests — and in a refund system, each mistake costs money
- Common edge cases include things that don't exist, two problems at once, split orders, spelling mistakes, mixed languages, wrong beliefs and rambling messages
- AI chatbots tend to go along with what the customer believes — always test whether the chatbot checks the facts
- Edge cases often reveal gaps in the policy; agree the behaviour with the stakeholder before writing the test
- Find edge cases from real chats, by going through the common groups, and by asking "what if…?"

> **Interview tip:** If asked about edge case testing for AI, mention the "wrong belief" case: a customer who honestly believes something that isn't true, like "my food was an hour late" when the record shows 20 minutes. AI chatbots often go along with the customer instead of checking the facts — and in a refund system, that costs money. Naming this specific risk shows you understand how language models actually fail.

---

## What Is Next

Edge cases come from honest customers making unusual requests. But not every customer is honest. The next topic covers **adversarial tests** — messages written on purpose to trick the chatbot into breaking QuickBite's rules.
