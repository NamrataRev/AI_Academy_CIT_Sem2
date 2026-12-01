# Clutter and Chart Junk

---

The IT team builds a **dashboard** for heads of department to track the comment AI each week. It has **nine charts** on one screen. Each chart has:

- 3D bars with shadows and colour gradients
- A college logo and small icons in the corner
- Thick gridlines and a border around everything
- Values with two decimal places — *"61.37%"*
- One line chart showing **all 12 departments** at once, in 12 colours

After a month, the IT team checks who's using it. Almost nobody opens it after the first week.

When asked, a head of department says: *"I open it, I see a lot of colour, I can't find my department's number, and I close it."*

Nothing on the dashboard was wrong. There was just **too much** on it — and the important numbers were buried.

---

## What Is Chart Junk?

**Chart junk** is anything on a chart that doesn't help the reader understand the data. The term was made popular by the statistician **Edward Tufte** in the 1980s.

He suggested a simple test: **most of the "ink" on a chart should be showing data.** Every line, colour or decoration that isn't showing data is competing with it for the reader's attention.

Think of a page of handwritten notes. If every line is underlined, highlighted and circled in a different colour, nothing stands out — and you can't find the important point. Fewer highlights make the important ones **stronger**.

---

## Five Kinds of Clutter

### 1 — Decoration

3D effects, shadows, gradients, background pictures, logos and clip-art.

**Why it hurts:** 3D bars are harder to read — the reader can't tell where the top of the bar is. Decoration pulls the eye away from the data.

**Fix:** remove it. Flat, plain bars are easier to read.

### 2 — Heavy lines and borders

Dark gridlines, thick axis lines, boxes around the chart and around the legend.

**Fix:** remove borders. Make gridlines very light — or remove them, and put the values directly on the bars.

### 3 — Too much precision

*"61.37%"* when *"61%"* is enough. Long numbers like *"6,412.00 comments"*.

**Why it hurts:** extra digits are harder to read and suggest a precision that isn't real. Remember **Sampling** — a result from 200 comments is only accurate to about ±7 points. *"61.37%"* pretends to be much more exact than that.

**Fix:** round to what's meaningful — usually whole numbers for percentages.

### 4 — Too many lines or colours on one chart

Twelve departments on one line chart, in twelve colours, crossing over each other. This is often called a **spaghetti chart**.

```text
BEFORE: 12 tangled lines in 12 colours — nobody can follow any one
```

**Fix — two options:**

| Option | How |
|---|---|
| **Highlight one** | Show all 12 lines in light grey, and one department in a strong colour — the one the chart is about |
| **Small multiples** | Twelve small charts in a grid, one per department, all using the **same scale** |

### 5 — Too many charts on one page

Nine charts on one dashboard means nine messages competing at once.

**Fix:** decide what the reader needs **most often**, and show only that. Put everything else one click away.

---

## The Dashboard, Fixed

The team asks heads of department one question: *"What do you need to know each week?"* The answers are simple: *how my department is doing, whether it's getting worse, and whether anything needs my attention.*

```text
COMMENT AI — WEEKLY CHECK            Week 9 · Science department

  Accepted without edits     Change since last week     Alerts
         61%                        ▼ 4 points           1 new

  Acceptance, last 9 weeks
  (Science in colour, other departments in grey)

  ⚠ Alert: 38 comments this week mention absence for students
    marked "online — present". Please check these comments.

  [ See all departments ]   [ See detailed charts ]
```

Three key numbers, one chart, one alert and two links. Everything else is still available — just not in the way.

After the change, most heads of department check it every week.

---

## Don't Remove the Wrong Things

Cutting clutter is not the same as cutting **information**. These are **not** clutter — keep them:

| Keep | Why |
|---|---|
| A clear message title | Tells the reader what to see |
| Axis labels and units | Without them, numbers are meaningless |
| Source, date and count | Shows what the numbers are based on |
| Error bars or ranges | Shows how certain the numbers are |
| A comparison — target or last week | Gives the number meaning |

**The rule:** remove anything that **doesn't help** the reader understand. Keep anything they **need** to understand.

---

## A Simple Method: Remove, Lighten, Highlight

```text
1. REMOVE     Decoration, borders, 3D, logos, extra decimals
2. LIGHTEN    Gridlines, axes, and anything that's only background
3. HIGHLIGHT  The one thing the reader should see
```

Apply it to any chart, slide or dashboard. It takes a few minutes, and almost always makes the message clearer.

---

## Quick Recap

- Chart junk is anything on a chart that doesn't help the reader understand the data
- Most of the "ink" on a chart should show data
- Five kinds of clutter: decoration, heavy lines and borders, too much precision, too many lines or colours, too many charts
- Fix spaghetti charts by highlighting one line or using small multiples on the same scale
- For dashboards, show what readers need most often; put the rest one click away
- Don't remove information — titles, labels, sources, uncertainty and comparisons all stay
- Method: remove, lighten, highlight

> **Interview tip:** If asked how you'd improve a cluttered chart or dashboard, describe "remove, lighten, highlight", and give one specific fix — like turning a 12-line spaghetti chart into one highlighted line against grey. Then add that you'd never remove context like labels or uncertainty, because clarity means less decoration, not less information.

---

## What Is Next

So far, you have made the charts yourself. Increasingly, people ask **AI tools** to analyse data and make charts for them. The next section, **AI-Assisted Data Analysis**, starts with **using AI for analysis**.
