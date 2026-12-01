# Closing the Gap

---

When the team looks back at the second term, one fact bothers them most:

The online-class problem started in **week 3**. The team only found it in **week 9** — after teachers had already sent home hundreds of comments describing present students as absent.

The AI hadn't hidden anything. The signs were there from the first day: a new attendance value, teachers suddenly editing more comments. **Nobody was watching.**

Distribution shift can't be prevented. But the gap between "it starts" and "we notice" can be made very short.

---

## Two Places to Close the Gap

```text
BEFORE LAUNCH                    AFTER LAUNCH
Make tests as close to           Watch real use closely,
real use as possible             so shift is spotted fast
```

---

## Part 1 — Before Launch: Test on Reality

### Use recent, real data

Build your test set from **recent** real examples, not old ones — and refresh it regularly. Last year's records reflect last year's college.

### Run a pilot

Before launching to the whole college, let **a few classes** use the AI for a few weeks. Real teachers, real students, real situations — on a small scale, where mistakes are cheap.

### Try shadow mode

In **shadow mode**, the AI runs on real data **but its output isn't used**. Teachers keep writing their own comments; the AI writes its comments quietly alongside. The team compares the two.

It's like a trainee driver with an instructor's brakes — real roads, but no real risk.

---

## Part 2 — After Launch: Monitoring

**Monitoring** means continuously watching how the AI behaves in real use, so problems are spotted quickly.

### Step 1 — Keep a log

Record what happens each time the AI is used:

```text
Time · AI version · Input summary · AI output ·
What the teacher did (accepted / edited / rejected)
```

Keep only what you need — remember **Data Provenance**. The log doesn't need students' names or phone numbers to spot problems.

### Step 2 — Watch four kinds of signal

| Signal | What it shows | Sunrise example |
|---|---|---|
| **Input checks** | Is the data changing? | New attendance values; % of notes in Tamil; share of Data Science students |
| **Quality** | Is the output still good? | % of comments teachers accept without editing; AI-judge score on a weekly sample |
| **Speed and errors** | Is it working smoothly? | p95 response time; failed requests |
| **Fairness** | Is any group affected more? | Edit rate by programme, section and comment language |

These signals come straight from this week's topics: distributions, percentiles, judge scores and group-by-group results.

### Step 3 — Set alerts

A dashboard nobody looks at doesn't help. Set **alerts** that notify someone when a signal crosses a line:

```text
ALERTS — Comment AI
- Any new value in attendance or grade column   → same day
- Comments accepted without edits below 70%     → weekly
- Any group's edit rate 15 points above others  → weekly
- p95 response time above 15 seconds            → daily
```

This is the **balancing loop** from Week 5: a signal moves too far, someone is alerted, the problem is fixed.

### Step 4 — Collect feedback from users

Give teachers a simple way to say *"this comment is wrong"* — and ask **why**. Their edits and complaints are the richest source of new problems.

---

## Part 3 — Respond, and Keep the Test Set Fresh

When an alert fires:

```text
1. INVESTIGATE   What changed? Inputs, meaning of "right", or usage?
2. FIX           The data, the rules, or the AI's instructions
3. RE-TEST       Run the FULL test set — not just the new problem
4. UPDATE        The spec, the test set and the monitoring
```

Step 4 matters most. Every new problem found in real use becomes **new test examples** — like the long-tail cases from **Long-Tail Distributions**. Over time, the test set gets closer and closer to reality.

Just keep the new examples **separate** from anything used to build the AI — the leakage rule from **Coverage and Balance** still applies.

---

## What Monitoring Would Have Caught

| Change in term 2 | Signal | Caught in |
|---|---|---|
| "Online — present" | New value in attendance | **Day 1** |
| Marks → grades | Format change | **Day 1** |
| More Data Science students | Change in group mix | Week 1 |
| More Tamil notes | Edit rate by language | Week 1–2 |

Instead of **six weeks** of wrong comments, the problems would have been found within **days**.

---

## Quick Recap

- Distribution shift can't be prevented, but the gap between it starting and being noticed can be made short
- Before launch: test on recent real data, run a small pilot, and try shadow mode
- After launch: log each use, watch input, quality, speed and fairness signals, and set alerts
- Collect feedback from users — their corrections show new problems fastest
- When an alert fires: investigate, fix, re-test fully, and update the spec, tests and monitoring
- Turn real problems into new test examples — keeping them separate from anything used to build the AI

> **Interview tip:** If asked how you'd keep an AI system reliable after launch, describe monitoring four kinds of signal — inputs, output quality, speed and fairness by group — with alerts, plus user feedback. Then explain that every real problem becomes a new test case, so the test set keeps up with reality. A before-and-after example, like a problem caught on day 1 instead of week 9, makes it concrete.

---

## What Is Next

This completes Week 9. You can now describe distributions, choose the right statistics, build evaluation datasets, measure AI output quality, and close the gap between testing and real use.

Week 10 turns to the final step: **communicating** what the data shows — starting with **choosing chart types**.
