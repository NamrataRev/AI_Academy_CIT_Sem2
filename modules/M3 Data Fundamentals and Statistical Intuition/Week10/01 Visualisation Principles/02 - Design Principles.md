# Design Principles

---

The team swaps the 3D pie chart for a bar chart, as planned. But the new version still confuses people:

```text
Chart 1
┌─────────────────────────────────────────┐
│ ▓▓▓▓▓▓▓▓▓▓▓▓  ░░░░░░░░  ▒▒▒▒▒▒  ▓▓▓▓  ▒▒▒ │
│                                         │
│ Legend: ▓ Reason A  ░ Reason B  ▒ ...   │
└─────────────────────────────────────────┘
```

- The title just says **"Chart 1"**
- There are no numbers and no units — are those counts or percentages?
- Every bar is a different colour, so people keep looking down at the legend and back up
- Nothing tells the reader what they're supposed to **notice**

The chart type is right now. But the **design** still makes the reader do all the work.

Good chart design follows a few simple principles. Each one removes a bit of effort for the reader.

---

## Principle 1 — One Message per Chart

Before you draw anything, finish this sentence: **"The reader should see that…"**

*"…'wrong reason for absence' is the biggest cause of edits."*

If you can't finish the sentence, you're not ready to make the chart. If you have **two** messages, make **two** charts.

---

## Principle 2 — Make the Title Say the Message

Most charts have a title that only names the topic. A better title tells the reader **what to conclude**.

| Topic title (weak) | Message title (strong) |
|---|---|
| Edit reasons | "Wrong reason for absence" causes 4 in 10 edits |
| Weekly acceptance rate | Acceptance fell sharply in week 3 and never recovered |
| Response time | 95% of comments arrive within 12 seconds |

A busy reader who reads **only the title** still gets the point.

---

## Principle 3 — Label Everything the Reader Needs

| Label | Why |
|---|---|
| **Axis labels and units** | "%" or "number of comments"? "seconds" or "minutes"? |
| **Values on the bars** | So nobody has to guess from the gridlines |
| **Labels next to the data** | Name each line or bar directly, instead of a separate legend |
| **Source, date and count** | "Teacher edits, Term 2, 6,400 comments" — so the reader knows what it's based on |

The last row connects to **Choosing the Right Statistic**: a number without its count can't be judged.

---

## Principle 4 — Use Colour With a Purpose

Colour should **point** at something — not decorate.

**Use one highlight colour.** Make every bar grey, except the one that carries the message.

```text
"Wrong reason for absence" causes 4 in 10 edits
Wrong reason for absence  ██████████████████████  41%   ← highlight colour
Too long                  ███████████  21%                ← grey
Wrong tone                ███████  14%                    ← grey
Missing next step         █████  10%                      ← grey
Other                     ███████  14%                    ← grey
```

The reader's eye goes straight to the highlighted bar.

**Keep meanings consistent.** If red means "problem" on one chart, don't use it for "Science department" on the next.

**Don't rely on colour alone.** About 1 in 12 men has some form of colour blindness — red and green are the most commonly confused. Add labels or patterns as well, so the chart still works in black and white.

---

## Principle 5 — Arrange for Easy Reading

- **Sort bars** from largest to smallest, unless the categories have a natural order (like weeks, or grades A–F)
- **Group "Other"** — show the top 4–5 items and combine the rest
- **Use the same scale** when placing charts side by side, so they can be compared fairly
- **Write labels horizontally** — if bar labels are long, make the bars horizontal rather than tilting the text

---

## Principle 6 — Keep It Simple and Honest

- Remove anything that doesn't help the reader — 3D effects, heavy gridlines, shadows, decorative pictures
- Start bar charts at **zero**, so bar lengths are honest

Both of these are covered in more detail in **Common Visualisation Mistakes**.

---

## The Team's Chart, Fixed

```text
"Wrong reason for absence" causes 4 in 10 edits
Why teachers edited AI comments — Term 2 (6,400 edited comments)

Wrong reason for absence  ██████████████████████  41%
Too long                  ███████████  21%
Wrong tone                ███████  14%
Missing next step         █████  10%
Other                     ███████  14%

Source: teacher edit log, Term 2
```

Every principle is applied: one message, a title that says it, clear labels and units, one highlight colour, sorted bars, "Other" grouped, the source and count shown.

The principal reads it in five seconds — and asks the right next question: *"Why is the AI getting the reason for absence wrong?"*

---

## A Checklist for Every Chart

```text
□ Can I say the message in one sentence?
□ Does the title say that message?
□ Are the axes, units and values labelled?
□ Is the source, date and count shown?
□ Does colour highlight the message — and work without colour?
□ Are bars sorted, and is "Other" grouped?
□ Is there anything I can remove?
```

---

## Quick Recap

- Give each chart one message, and make the title say it
- Label axes, units and values; label data directly instead of using a legend
- Show the source, date and count
- Use one highlight colour with purpose; keep colour meanings consistent; don't rely on colour alone
- Sort bars, group small items into "Other", and use the same scale for charts you compare
- Remove anything that doesn't help the reader

> **Interview tip:** If asked what makes a good chart, mention three things: one clear message stated in the title, labels and context so the reader doesn't have to guess, and colour used to highlight the key point rather than decorate. Showing a before-and-after example — like a "Chart 1" turned into a message title — makes the point clearly.

---

## What Is Next

A well-designed chart shows one message clearly. But a presentation usually needs **several** charts that work together to tell a story. The next section, **Data Storytelling**, starts with **narrative structure**.
