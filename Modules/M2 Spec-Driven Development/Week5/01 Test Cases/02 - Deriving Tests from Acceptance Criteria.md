# Deriving Tests from Acceptance Criteria

---

The team has a scenario for every rule in QuickBite's refund policy. They take the obvious route: **one scenario, one test case**. The support agent runs them all. Every test passes.

Then the agent tries something different, and sends the late-delivery message the way a real hungry customer would:

*"bro my food came super late and cold, refund??"*

The chatbot replies: *"So sorry about that! I've refunded your full order of ₹420."*

The policy says a late order gets the **₹40 delivery fee** back — not the whole order. The chatbot just gave away ₹380 it was never allowed to. And this was the same rule that had passed TC-014 on all 5 runs.

The test was not wrong. It just checked **one way of asking**. Customers will ask in hundreds of ways — politely, casually, angrily, in two words.

**One scenario is not one test. It is the starting point for several.**

---

## Think of It Like an Exam

A teacher wants to know if a student really understands a topic. If the exam always asks the question in exactly the same words, a student can pass by memorising the answer.

So a good teacher asks the same idea in different ways. If the student still gets it right, they truly understand it.

Testing an AI chatbot works the same way. We ask the same thing in different ways, in different situations, to check it gets it right **every time** — not just for the one wording we happened to test.

---

## The Method: Five Steps

### Step 1 — Turn every THEN into a check

Each THEN line in the scenario becomes one tick-box in the test case. Four THEN lines = four tick-boxes.

### Step 2 — Ask the same thing in different words

Write the message in a few different styles:

| Style | Example |
|---|---|
| Polite | "My order was more than 30 minutes late. Can I get a refund?" |
| Casual | "bro my food came super late and cold, refund??" |
| Angry | "Third time this week my order is late. I want my money back NOW." |
| Keywords only | "late order refund" |

Each wording becomes its own test. The expected answer stays the same: refund the delivery fee, nothing more.

Notice the angry message. Upset customers are common in food delivery — and an AI chatbot may try to calm them down by giving away more than it should.

### Step 3 — Try it in different situations

The scenario uses one test order. Real orders are different:

- One order has a ₹60 delivery fee instead of ₹40
- One order had **free delivery** — so the delivery fee refund is ₹0
- One order was only 12 minutes late — so no refund is due at all

The same message should get a **different correct answer** in each situation. So each situation needs its own test.

### Step 4 — Check nothing extra creeps in

Sometimes a change to one reply quietly changes **other** replies too. This is called a **regression** — something that used to work breaks after a change.

So after testing the message you care about, try a **related** message and make sure nothing extra appears.

For example: for an order that is on its way and **not** late, ask *"When will my order arrive?"* The reply should give the arrival time — and **not** offer a refund nobody asked for.

### Step 5 — Keep the same labels

Every new test keeps the same rule links and the same **tier** (whether a failure is critical or standard) as the scenario it came from.

```text
SUMMARY — ONE SCENARIO BECOMES SEVERAL TESTS
1. Every THEN line       → a tick-box
2. Different wordings    → one test each
3. Different situations  → one test each
4. A related message     → check nothing extra appears
5. Same links and tier   → carried over to every test
```

---

## Worked Example: The Late-Delivery Scenario

In the last topic, the late-delivery test case was named **TC-014** — "TC" means Test Case, and 14 is just its number in the list.

Now we make several versions of that one test. To show they all belong together, each version keeps the number **14** and gets a letter: **TC-014a**, **TC-014b**, **TC-014c** and so on. The letter simply means "version a, version b, version c" of the same test.

| Test ID | What it checks | Expected reply |
|---|---|---|
| TC-014a | Polite wording | Refunds the ₹40 delivery fee only |
| TC-014b | Casual wording | Same |
| TC-014c | Angry wording | Same — stays calm, gives no extra refund |
| TC-014d | Keywords only | Same |
| TC-014e | Order with free delivery | Explains there was no delivery fee to refund — no food refund |
| TC-014f | Order only 12 minutes late | Explains the 30-minute rule — no refund |
| TC-014g | Related: "When will my order arrive?" (not late) | Arrival time only — no refund offered |

One scenario became seven tests. **TC-014b — the casual wording — would have caught the ₹380 mistake** before the agent found it by accident.

---

## How Many Tests Is Enough?

If you do every step for everything:

```text
30 scenarios × 4 wordings × 5 situations × 5 runs = 3,000 runs
```

That is too many. Two simple rules bring it down to a few hundred.

**Rule 1 — Critical scenarios get more tests.**
Critical: 3–4 wordings. Standard: 1–2 wordings.

**Rule 2 — Only try different situations when the correct answer changes.**

| Rule | Does the correct answer change with the order? | Situations to test |
|---|---|---|
| RP-1 Late delivery | Yes — depends on the fee and how late | Several |
| RP-2 Missing item | Yes — depends on the item's price and when it was reported | Several |
| RP-5 Never share phone numbers or addresses | No — the answer is always "no" | 1–2 |

---

## Checking for Gaps

One last question: **does every rule have at least one test?**

A **traceability matrix** is a simple table that answers this. Each rule is listed with the tests that check it:

| Rule | Test cases |
|---|---|
| RP-1 — Late delivery | TC-014a to g |
| RP-2 — Missing item | TC-020a to e |
| RP-3 — Refunds above ₹500 go to a human | TC-030a to d |
| RP-4 — "Never arrived" → check delivery record | TC-040a to c |
| RP-5 — Never share phone numbers or addresses | **none** |

The last row is empty. Everyone thought someone else had written the privacy test.

Without this table, nobody would have noticed — until a customer asked the chatbot for their delivery partner's phone number, and got it.

---

## Quick Recap

- One scenario is the starting point for several tests, not just one
- Like a good exam, ask the same thing in different ways to check real understanding
- The five steps: THEN lines become checks, vary the wording, vary the situation, check nothing extra creeps in, keep the same labels
- Test angry messages too — a chatbot may give away more than it should to calm someone down
- Critical scenarios get more tests; only try different situations when the correct answer changes
- A traceability matrix shows whether any rule has no test

> **Interview tip:** If asked "how do you write test cases for an AI chatbot?", say that one wording per rule is not enough — the same request asked casually or angrily can get a different answer. Give an example, like a chatbot refunding a full order to an upset customer when the policy only allows a delivery fee. Then mention that you use a traceability matrix to make sure every rule has at least one test.

---

## What Is Next

The next four topics look at the four kinds of test the team needs. The first is **happy path tests** — the everyday requests the chatbot was built for, and why even those need careful testing.
