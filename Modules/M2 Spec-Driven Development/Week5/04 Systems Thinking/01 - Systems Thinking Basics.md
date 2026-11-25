# Systems Thinking Basics

---

The chatbot launches. The first week goes well. Customers get answers in seconds, the risky refunds have stopped, and late-night customers are no longer left waiting with no help — the chatbot tells them honestly when agents are back and books a callback.

Then, on the first Monday, the support team arrives at 7 am to find **40 callbacks** waiting.

At the same time, the breakfast rush starts. New customers are chatting with problems about their morning orders. The agents are trying to make 40 calls **and** handle the morning chats. Wait times for morning customers double. By 9 am, complaints are coming in — not from night customers, but from **breakfast** customers.

The fix for one group of customers made things worse for another.

The first reaction in the team meeting is: *"The morning agents need to work faster."*

But the morning agents did nothing different. What changed was how the parts of the system were **connected**. To understand problems like this, you need **systems thinking**.

---

## What Is a System?

A **system** is a group of parts that are connected and work together for a purpose.

Every system has three things:

| | Meaning | QuickBite example |
|---|---|---|
| **Parts** | The things in the system | Customers, chatbot, human agents, delivery partners, restaurants, order records, payment system |
| **Connections** | How the parts affect each other | The chatbot books callbacks → agents must make them |
| **Purpose** | What the system is for | Solve customers' order problems quickly and fairly |

Most people notice the **parts**. Systems thinking means paying attention to the **connections** — because that is where surprises come from.

---

## Think of City Traffic

A city has a traffic jam at one busy junction every evening. So it builds a flyover there.

The jam at that junction disappears. But now cars reach the **next** junction faster — and the jam simply moves there. Some drivers who used to avoid the area now drive through it, because the flyover makes it look quicker. A few months later, traffic is just as bad, in a new place.

The flyover was not a bad idea. But the city fixed **one part** without thinking about how it **connected** to the rest of the roads.

The night-time callback was QuickBite's flyover.

---

## Mapping the QuickBite System

A simple way to start thinking in systems is to **draw the parts and the connections**.

```mermaid
flowchart LR
    C[Customer] --> CB[Chatbot]
    CB --> OR[Order records]
    DP[Delivery partner] --> OR
    R[Restaurant] --> OR
    CB --> P[Payment system]
    CB --> HA[Human agents]
    HA --> C
    P --> C
```

Each arrow is a connection: one part affects another.

- The **delivery partner** updates the order record — so a wrong "delivered" mark reaches the chatbot
- The **chatbot** hands over to human agents — so every handover adds to their workload
- The **payment system** sends money to the customer — so if it fails, the chatbot's promise fails too

Look back at the top risks in the **Worked Example**: a wrong delivery record, no human at night, a failed payment. None of them came from inside the chatbot. Every one came through an **arrow** on this map.

---

## The Iceberg: Events, Patterns and Structure

When something goes wrong, it helps to look at it at three levels. This is often drawn as an **iceberg** — only the top is visible.

```text
        EVENT       "There were 40 callbacks this morning."
     ─────────────  ← what you see
       PATTERN      "It happens every morning, and gets worse
                     after busy nights and weekends."
     ─────────────
      STRUCTURE     "All night-time callbacks are scheduled for
                     7 am — the same time, and the same agents,
                     as the breakfast rush."
```

Each level leads to a different kind of fix:

| Level | Question | Fix at this level |
|---|---|---|
| **Event** | What happened? | Agents rush through this morning's calls |
| **Pattern** | Does it keep happening? | Ask agents to come in early on Mondays |
| **Structure** | What causes the pattern? | Spread callbacks across the morning, or let the customer choose a time |

Fixes at the **event** level have to be repeated every day. Fixes at the **structure** level stop the problem happening in the first place.

"The morning agents need to work faster" is an event-level answer. The real cause was structural: two flows of work — night callbacks and breakfast chats — were connected to the same people at the same time.

---

## Three Questions Before Any Fix

Systems thinking does not need complicated tools. Before making a change, ask three questions:

**1 — What does this part depend on?**
The chatbot depends on order records, the payment system and human agents. If any of them fails, the chatbot fails too.

**2 — What depends on this part?**
Human agents depend on the chatbot's handovers and callbacks. Any change to what the chatbot hands over changes their workload.

**3 — Who else does this change affect?**
The night callback helped night customers. It also affected morning agents and breakfast customers — two groups nobody thought about when the fix was planned.

If the team had asked question 3 before adding the callback, they would have planned for the 7 am queue.

---

## Quick Recap

- A system is a group of connected parts working together for a purpose
- Systems thinking means paying attention to the connections between parts, not just the parts
- Fixing one part can move the problem somewhere else — like a flyover moving a traffic jam
- Drawing a simple map of parts and arrows shows where problems can travel
- The iceberg model looks at three levels: event, pattern and structure — fixes at the structure level last longest
- Before any fix, ask: what does this depend on, what depends on it, and who else does it affect?

> **Interview tip:** If asked what systems thinking means for AI products, say that an AI component is one part of a larger system — data, other software and people — and that many failures travel in through those connections. Give an example of a fix that caused a problem elsewhere, like a chatbot callback feature overloading the morning support team. Then mention the iceberg model: look past the event to the pattern and the structure causing it.

---

## What Is Next

The 7 am queue was a problem that appeared once a fix went live. But some effects build up over time and feed back into themselves — making things steadily better or steadily worse. The next topic covers **feedback loops and second-order effects**.
