# Misleading Axes and Scales

---

The IT team tests a new version of the comment AI and sends a chart to the principal:

```text
New version is far better!
83% ┤            ████
    │            ████
82% ┤            ████
    │            ████
81% ┤            ████
    │   ████     ████
80% ┤   ████     ████
79% └───────────────────
       Old       New
```

The new bar looks **three times taller**. The principal is ready to approve it.

A team member checks the axis. It starts at **79%**, not zero. The real numbers are **80% vs 82%** — a 2-point difference. And it's based on just **50 comments each** — which, as you learned in **Sampling**, is too few to tell whether a 2-point difference is real at all.

Every number on the chart was correct. The **axis** told a story the numbers didn't support.

---

## Why Axes Matter

People don't read the numbers on a chart first. They look at the **shapes** — how tall, how steep, how big. The axes decide what those shapes look like.

Change the axis, and the same data can look like a disaster or like nothing at all. That's why axis mistakes are some of the most common — and most powerful — ways charts mislead, whether on purpose or by accident.

---

## Six Common Axis Mistakes

### 1 — A bar chart that doesn't start at zero

Bar charts compare **lengths**. If the axis starts at 79 instead of 0, a 2-point difference becomes a giant difference in length.

**Rule:** bar charts **always** start at zero.

*(Line charts are different — they show change, so zooming in can be fine. But the axis must be clearly labelled, and the zoom shouldn't exaggerate a tiny change.)*

### 2 — Different scales on charts placed side by side

The team shows two departments' acceptance charts next to each other. One axis goes 0–100%, the other 50–70%. Science looks worse than Commerce — but it's actually better.

**Rule:** charts meant to be compared must use **the same scale**.

### 3 — Time out of order, or missing periods

A line chart of weekly results skips weeks 3 and 4 — the two worst weeks. The line looks smooth.

**Rule:** show time **in order**, with **equal gaps**, and **no missing periods** unless clearly marked.

### 4 — An upside-down axis

If higher values are drawn **lower**, a rise looks like a fall. Readers almost never expect this.

**Rule:** higher values go **up**.

### 5 — A cherry-picked time range

Showing only weeks 4–15 hides the drop in week 3. Showing only weeks 1–2 hides the problem entirely.

**Rule:** choose the time range that answers the question honestly — and say why you chose it.

### 6 — Hiding uncertainty

The chart shows **80%** and **82%** as exact values. But each is an estimate with a margin of about ±14 points. The chart makes them look certain.

**Rule:** when numbers come from a **sample**, show the uncertainty.

---

## Showing Uncertainty: Error Bars

An **error bar** is a line drawn through each value, showing the range the real value is likely to fall within — the margin of error from **Sampling**.

```text
Comments rated good (50 checked per version)

100% ┤
     │    ┬           ┬
 80% ┤  ██│██       ██│██     ← each bar shows the estimate
     │  ██│██       ██│██       the line shows the likely range
 60% ┤  ██┴██       ██┴██       (about 66%–94% and 68%–96%)
     │  █████       █████
  0% └──────────────────────
        Old          New
```

The ranges **overlap almost completely**. The chart now shows the honest conclusion: **we can't tell yet whether the new version is better.**

If you prefer words to error bars, write the range on the chart: *"80% (likely 66–94%)"*.

---

## Real Examples

These well-known charts were all widely criticised for exactly these mistakes. They are described here only as chart lessons.

| What happened | The mistake |
|---|---|
| In 2012, a **Fox Business** chart compared a top tax rate of **35%** with a possible future rate of **39.6%**. The axis started at **34%**, so the second bar looked about **six times** taller — for a difference of under 5 points. | **Bar chart not starting at zero** |
| In May 2020, a **Georgia (US) state health department** chart of COVID-19 cases showed dates **out of order**, making cases look like they were falling steadily. Officials apologised and corrected it. | **Time out of order** |
| In 2014, a chart reported by **Reuters** showed gun deaths in Florida with the **vertical axis upside down**. A sharp rise in deaths looked like a fall. | **Upside-down axis** |

In each case, the underlying numbers were real. The way they were drawn changed what people believed.

---

## A Checklist for Axes and Scales

```text
□ Does every bar chart start at zero?
□ Do charts being compared use the same scale?
□ Is time in order, with equal gaps and no hidden periods?
□ Do higher values go up?
□ Is the time range honest — and explained?
□ If the numbers are estimates, is the uncertainty shown?
```

---

## Quick Recap

- People read the shapes on a chart before the numbers — and the axes decide the shapes
- Bar charts must start at zero; line charts can zoom in, but carefully and clearly
- Use the same scale for charts that will be compared
- Keep time in order, with equal gaps and no hidden periods
- Higher values go up; choose an honest time range
- Show uncertainty with error bars or written ranges when numbers come from a sample

> **Interview tip:** If asked how charts can mislead, mention a bar chart that doesn't start at zero, and give a concrete example — like a 2-point difference drawn to look three times bigger. Then add that hiding uncertainty is a quieter version of the same problem, and that error bars show when a difference might just be luck.

---

## Sources

- [Media Matters — Dishonest Fox Chart: Bush Tax Cut Edition (2012)](https://www.mediamatters.org/fox-business/dishonest-fox-chart-bush-tax-cut-edition)
- [Route Fifty — Officials apologize, retool coronavirus graph after backlash (2020)](https://route-fifty.com/management/2020/05/officials-apologize-retool-coronavirus-graph-after-backlash/165478)
- [Live Science — Misleading gun-death chart draws fire (2014)](https://www.livescience.com/45083-misleading-gun-death-chart.html)

---

## What Is Next

Axes are one way a chart misleads. Another is simply having **too much on it**. The next topic covers **clutter and chart junk**.
