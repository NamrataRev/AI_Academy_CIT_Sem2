# EDD vs SDD

---

After the EMI feature launches, two team members disagree about how to build the next one — **credit card disputes**.

The first says: *"We should start with a spec — like in SDD. Define exactly what the assistant must and must not do, agree it with the disputes team, then build."*

The second says: *"Specs are guesses. With EMIs, we only found the arithmetic problem by running tests and reading failures. We should start with evaluation cases and iterate — like EDD."*

Both are describing something that worked. And both are partly right.

This topic compares **Spec-Driven Development** (from M2) and **Evaluation-Driven Development** (from the last topic) — and shows how they fit together.

---

## The Core Difference

| | Spec-Driven Development (SDD) | Evaluation-Driven Development (EDD) |
|---|---|---|
| **Starts with** | A written spec: what the system must and must not do | An evaluation set: cases with expected behaviour |
| **"Correct" is…** | **Defined upfront**, in requirements and acceptance criteria | **Discovered and measured** through repeated evaluation |
| **Main question** | "What should it do?" | "How well does it do it — and what's failing?" |
| **Progress shown by** | Acceptance criteria passing | Scores improving, failure types shrinking |
| **Strongest at** | Hard rules, limits, agreement with stakeholders | Quality, tone, helpfulness, unexpected problems |
| **Weak spot** | Can miss problems nobody imagined | Can optimise a score without agreeing what really matters |

A simple way to remember it:

```text
SDD decides WHAT "right" means.
EDD measures HOW OFTEN you get there — and finds what you missed.
```

---

## Where Each One Shines

**SDD is strongest for things that must never go wrong** — and where people must **agree** on the rule before building:

- *"Never ask for a customer's OTP"*
- *"Fraud reports must reach the fraud team immediately"*
- *"No personal investment advice"*

These aren't things to "discover" through iteration. They're decisions — and in a bank, often regulatory ones.

**EDD is strongest for qualities that are hard to define upfront**, and for finding problems nobody predicted:

- Is the explanation of an EMI change **clear** to a first-time borrower?
- Are replies the right **length** for a phone?
- The **arithmetic** problem nobody expected

---

## How They Work Together

They aren't rivals. Each one feeds the other:

```text
        SPEC (SDD)
   Requirements and acceptance criteria
             │
             │  each acceptance criterion
             ↓  becomes evaluation cases
     EVALUATION SET (EDD)
   Golden cases, subsets, bug tests
             │
             │  error analysis reveals gaps
             ↓  the spec never mentioned
        UPDATE THE SPEC
             │
             └──────→ back to the top
```

### Spec → evaluation

Every acceptance criterion from M2 becomes evaluation cases. The **Given-When-Then** scenarios you wrote in Week 4 are already test cases waiting to be run many times, in many wordings — exactly what **Deriving Tests from Acceptance Criteria** taught.

### Evaluation → spec

Error analysis often finds things the spec never covered. During the EMI work, customers kept asking:

*"Is it better to prepay my loan or put the money in an FD?"*

The spec said "no personal financial advice" — but didn't say what to do **instead**. The assistant was either refusing coldly or drifting into advice. The finding went back to the spec:

```text
FR-21  When asked to compare financial options, the assistant
       explains the relevant features of each (e.g. interest
       saved by prepaying vs interest earned on an FD) using
       the customer's actual numbers, states clearly that it
       cannot recommend one, and offers to connect the customer
       with a relationship manager.
```

Then it became new evaluation cases. That's the two methods working as one cycle — the **Spec, Build, Verify, Revise** loop from Week 4, with evaluation doing the verifying.

---

## The Combined Approach for Card Disputes

The two team members agree on a plan that uses both:

| Step | Method | What happens |
|---|---|---|
| 1 | **SDD** | Write the spec with the disputes team: what's in scope, hard rules (never promise a refund, always log the dispute), acceptance criteria |
| 2 | **SDD → EDD** | Turn every acceptance criterion into evaluation cases; add edge and adversarial cases |
| 3 | **EDD** | Baseline, then change one thing at a time; error analysis after each round |
| 4 | **EDD → SDD** | Gaps found by error analysis go back into the spec, agreed with the disputes team |
| 5 | **Both** | Release gates from the spec's critical rules; regression suite from the evaluation set |

---

## Choosing the Balance

Most real projects use both. The balance depends on the situation:

| Situation | Lean towards |
|---|---|
| Regulated, high-stakes rules (banking, health, legal) | **More SDD** — agree the rules first |
| Open-ended quality — tone, clarity, helpfulness | **More EDD** — measure and improve |
| A new feature with lots of unknowns | **Start SDD, iterate EDD** |
| Improving an existing feature | **Mostly EDD**, with spec updates as gaps appear |

---

## Quick Recap

- SDD defines what "correct" means upfront; EDD measures how often you achieve it and finds what you missed
- SDD is strongest for hard rules that need agreement; EDD is strongest for quality and unexpected problems
- They feed each other: acceptance criteria become evaluation cases, and error analysis reveals spec gaps
- Most real projects use both — leaning towards SDD for regulated rules, and towards EDD for open-ended quality

> **Interview tip:** If asked "spec-driven or evaluation-driven?", say both — specs define what correct means and set the hard rules, while evaluation measures how often you get there and uncovers gaps the spec missed. Give an example of an evaluation finding that changed the spec, like customers asking for comparisons the spec hadn't covered.

---

## What Is Next

So far, every evaluation has used your **own** test cases. But AI vendors advertise their models using **public** tests called benchmarks. The next section, **Benchmark Literacy**, starts with **reading benchmarks**.
