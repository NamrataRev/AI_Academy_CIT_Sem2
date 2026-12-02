# Spec Quality as a Professional Skill

---

## Start Here: One Year Later

One year after launch, the team checks the **goals** they wrote at the very start, in **Translating to Requirements**:

| Goal | Before | Target | After one year |
|---|---|---|---|
| Unanswered morning calls | 6 in 10 | Under 2 in 10 | **1 in 10** |
| Patients arriving when their doctor isn't in | 1 in 10 | Under 1 in 50 | **1 in 60** |
| Time to book an appointment | 20+ minutes | Under 2 minutes | **About 90 seconds** |

All three goals met. And because the goals had **numbers**, nobody has to guess whether the project worked.

Then the clinic manager says something unexpected:

> *"The pharmacy and the diagnostic lab next door want something similar. I don't want to just give them an app. I want to give them **what you did first**: the questions, the spec, the checks."*

What she wants to copy isn't the technology. It's **the way the team thought**.

---

## Why Specs Matter More Than Ever

AI tools can now write code, documents and designs in seconds. **Building** is faster and cheaper than it has ever been.

But look back at the failures in this course:

| Week | What went wrong | Real cause |
|---|---|---|
| 4 | An FAQ assistant **invented** a late-submission penalty | Nobody said what to do when it didn't know |
| 5 | A food delivery chatbot gave **refunds** it wasn't allowed to | The refund limits weren't clearly written |
| 6 | The clinic assistant **guessed** a fee | *"Help with fee questions"* was vague |
| 6 | Scripted replies **broke** on Hindi and two-part messages | The spec was over-specified |
| 6 | Report messages **didn't check** who was asking | A change was made outside the spec |

**Not one of these happened because the AI wasn't clever enough.** Every one happened because nobody clearly said what it should do, and what it must never do.

### The spec is becoming the instructions

There's a second reason this skill is growing. When developers use **AI coding tools**, the description they give the tool works like a spec: the clearer it is, the better the code that comes back. Vague instructions give vague code, just like FR-09 gave a vague answer.

So writing a clear spec isn't only about **talking to people** any more. It's also how you **direct AI tools**. When building gets easy, the valuable skill becomes **deciding what to build, saying it clearly, and checking it works**.

---

## Rate Yourself: The Spec Checklist

Give yourself a ✓ for each one you could do **today**:

| | A good spec… | Learned in |
|---|---|---|
| ☐ | Starts from the **real problem**, with numbers | Understanding the Problem |
| ☐ | Has **measurable goals** | Translating to Requirements |
| ☐ | Says what's **out** of scope | Translating to Requirements |
| ☐ | Has **testable** requirements | Writing Testable Requirements (Week 5) |
| ☐ | Says what it must **never** do | Functional Requirements (Week 5) |
| ☐ | Has the **right level** of detail | Vague Specs · Over-Specification |
| ☐ | Agrees what **"done"** means before building | What Acceptance Criteria Are (Week 5) |
| ☐ | Considers **what could go wrong** | Identifying Failure Modes (Week 5) |
| ☐ | Lists **open questions** honestly | Worked Example |
| ☐ | Is **kept current**, in one place | Spec Drift · Living Specs |

You don't need every row for every task. Fixing a typo doesn't need a spec. But **the more a mistake would cost, the more rows you should tick**. Anything touching health, money or personal data needs all of them.

---

## In Your First Job

You won't write a full spec in your first month. But the habits show up every day:

| Situation | The habit |
|---|---|
| Your manager says *"Add a search box to the reports page."* | Ask: *What will people search for? What if nothing matches? How will we know it works?* Two minutes of questions, and you build it right the first time |
| You start a task | Write **3 to 5 lines**: what you're building, what it won't do, how you'll check it. Share it. You'll find misunderstandings in 5 minutes, not 5 days |
| You finish a task | Show that it meets the **acceptance criteria**, not just "it's done" |
| Something changes | Update the **notes** or the spec, not just the code |
| You use an AI coding tool | Give it a clear, mini spec: the goal, the limits, and an example. Then **check** what it produces |

---

## Quick Quiz: Who Sounds More Experienced?

| Person A | Person B |
|---|---|
| *"It should be fast and accurate."* | *"95% of replies within 5 seconds, matching the online schedule exactly."* |
| Builds exactly what was asked | First asks what problem the request is solving |
| Writes what the system does | Also writes what it must **never** do |
| Hides points that aren't decided yet | Lists open questions honestly |
| Edits a failing test until it passes | Asks why the test failed |

*Answer:* **Person B**, every time. And none of it needs years of experience. It's just **habits**, and you've practised every one of them in this section.

---

## Show It to Employers

- **Portfolio:** for each project, add a **one-page spec**: the problem, goals, scope, key requirements and acceptance criteria. Most candidates show only code. A spec shows **how you think**
- **Interviews:** when describing a project, start with **the problem and how you defined success**, before the technology
- **System design questions:** ask clarifying questions first. *Who is it for? What's out of scope? What must never happen? How will we measure success?*

A candidate who says *"Before designing anything, I'd want to understand the problem"* stands out from ten who start drawing boxes straight away.

---

## Back to the Beginning

At the very start of this section, you asked a friend to rearrange your room.

*"Just make it better"* cost two hours and gave the wrong result. *"Desk by the window, bed against the left wall, the wardrobe door must still open"* got exactly what you wanted.

At CityCare Clinic, *"We need an AI app"* became a clear spec that patients now rely on every day, because someone asked the right questions first.

The tools will keep changing. But someone will always need to decide **what "right" looks like**, and say it clearly enough for people, and AI, to build it and check it.

**That someone can be you.**

---

## Quick Recap

- As AI makes building easy, **deciding what to build and saying it clearly** becomes the valuable skill
- Every failure in this course came from an **unclear spec**, not a weak AI
- With AI coding tools, **your spec becomes the instructions**. Clear specs give better results
- Use the **checklist**. The more a mistake would cost, the more rows you need
- In your first job: **ask questions, write a few lines, check against acceptance criteria, keep notes current**
- In portfolios and interviews: **start with the problem and how you measured success**

> **Interview tip:** If asked "What skill do you have that AI can't replace?", talk about turning a vague request into a clear, testable spec. Give one example: the original request, the questions you asked, the "never" rules you added, and how it changed what was built. Then mention that the same skill makes you better at directing AI tools.

---

## What Is Next

This completes Week 6, and the **Spec-Driven Development** section. You can now turn a business problem into a clear spec, present it to the right people, avoid common failures, and keep it alive as the system grows.

In Week 7, you'll put these skills into practice in the lab: writing a spec of your own, reviewing it against a checklist, and using AI to find its gaps.
