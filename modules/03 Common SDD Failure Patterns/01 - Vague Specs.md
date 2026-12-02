# Vague Specs

---

Three weeks into the build, the admissions staff send the team the answer to the open question about hostels. Applicants ask about them all the time.

The build is busy, so a new line is added to the spec quickly:

```text
FR-06  Help applicants with hostel questions.
```

Nobody runs it through the checks. It seems obvious.

A week later, the head of admissions tries the assistant:

*"Is there hostel space for first-years?"*

The assistant replies: *"Yes! Rooms are usually available for first-year students. You can request one after you're admitted."*

The head of admissions is alarmed. Hostel rooms are **limited**, and they are given out by **lottery**. Many first-years do not get one. Some families plan their whole budget around this answer.

The developer is surprised too. *"The spec said 'help applicants with hostel questions'. It helped."*

Both are right. That is the problem with a vague spec.

---

## What Is a Vague Spec?

A **vague spec** leaves room for people to read it in different ways — and each reader fills the gaps with their own guess.

Think of telling a tailor: *"Make the shirt a bit loose."* A bit loose to you might be one size up. To the tailor, it might be two. Neither of you is wrong — the instruction just did not say enough. You only find out when you try the shirt on.

Now look at FR-06 through four different readers:

| Reader | What they thought "help with hostel questions" meant |
|---|---|
| Admissions head | Give the hostel fee, and explain that rooms are limited and allocated by lottery |
| Developer | Answer any hostel question as helpfully as possible |
| Tester | Check that it answers hostel fee questions |
| The AI | Be positive and reassuring — and fill in anything missing |

Four readers, four meanings. The fourth reader is the most dangerous. Remember from **Why SDD for AI Systems**: an AI fills every gap with its own best guess, and presents it as fact.

---

## Why Careful Teams Still Write Vague Specs

The Greenfield team wrote a careful spec. They used SMART, the two-reader test and traceability. So how did FR-06 slip through?

**1 — Late additions skip the checks**
v1.0 was checked carefully. FR-06 was added in a hurry, in the middle of the build.

**2 — "Everyone knows"**
To the admissions staff, "rooms are limited" is so obvious it does not need saying. To everyone else, it is invisible.

**3 — Words that feel clear**
"Help", "handle", "support", "manage" — they sound precise. They are not.

**4 — No "does not"**
FR-06 says what to do. It says nothing about what **not** to do — like never promising a room.

---

## Signs a Requirement Is Vague

You saw a weak-word list in **Writing Testable Requirements**. Here are the signs to look for in a whole requirement:

| Sign | FR-06 |
|---|---|
| Uses a broad verb — help, handle, support, manage | ✗ "Help" |
| No clear limit on what is included | ✗ Fees? Rules? Availability? Room types? |
| No "does not" line | ✗ Nothing about promising rooms |
| No example of a good answer | ✗ |
| Depends on knowledge that is not written down | ✗ "Rooms are limited" lives only in the admissions office |
| Cannot be turned into a test with a clear pass/fail | ✗ Did it "help"? |

One or two of these is a warning. FR-06 has all six.

---

## The Cost of Vagueness

Vagueness does not show up when the spec is written. It shows up **later**, when it costs more:

```text
WRITING THE SPEC    → feels fine; everyone nods
BUILDING            → the developer guesses
TESTING             → testers argue: is this a pass?
LIVE                → applicants act on a wrong answer
```

The hostel answer was caught by the admissions head during testing. If it had gone live, the first people to find it would have been families who were told "yes" — and later found there was no room.

---

## Fixing FR-06

The team rewrites it using three questions:

**What exactly is included?** Hostel fees, how rooms are allocated, and how to apply.

**What must it never do?** Promise, predict or suggest that a room is available.

**How would we test it?** Ask about availability and check there is no promise.

```text
BEFORE
FR-06  Help applicants with hostel questions.

AFTER
FR-06  For hostel questions, the assistant uses only the
       hostel section of the admissions page to give:
       - the hostel fee
       - how rooms are allocated (limited places, by lottery)
       - how and when to apply
       It never says or suggests that a room is available or
       likely, for any applicant.

       Example
       Q: "Is there hostel space for first-years?"
       A: "Hostel places for first-years are limited and given
          by lottery. You can apply after accepting your offer.
          (Admissions page, updated 1 June)"
```

Notice two things. The admissions staff's "everyone knows" fact — limited places, by lottery — is now **written down**, in the hostel section of the admissions page and in the requirement. And the example makes the meaning hard to misread.

---

## A Simple Habit: Explain It Back

The quickest way to catch vagueness is to ask someone else to **explain the requirement back in their own words**.

The team now does this for every new requirement. The developer reads it and says: *"So, if someone asks 'will I get a room?', I should…"* If what they say does not match what the writer meant, the requirement needs more work.

It takes two minutes. It would have caught FR-06 before a single line was built.

---

## Don't Swing Too Far

Fixing vagueness does not mean writing down every possible word. The FR-06 rewrite still lets the assistant phrase its answer naturally. It fixes **facts and limits** — not exact wording.

Swinging too far the other way causes a different failure. That is the next topic.

---

## Quick Recap

- A vague spec lets each reader fill the gaps differently — and an AI fills them with confident guesses
- Even careful teams write vague requirements: late additions, "everyone knows", words that feel clear, and missing "does not" lines
- Signs of vagueness: broad verbs, no limits, no "does not", no example, unwritten knowledge, no clear pass/fail
- Vagueness costs little to fix while writing and a lot to fix once it is live
- Fix it by asking: what is included, what must it never do, how would we test it — and add an example
- Ask someone to explain the requirement back in their own words
- Every change to the spec gets the same checks as the first version

> **Interview tip:** If asked about a common way specs fail, describe vague specs — and give a concrete example, such as "help applicants with hostel questions" leading an AI to promise rooms that were limited. Explain that vagueness often enters late, through quick additions that skip review, and that "everyone knows" facts are the most dangerous gaps. Then mention the explain-it-back habit as a cheap way to catch it.

---

## What Is Next

Vague specs say too little. But a spec can also say **too much** — locking in details that should have been left open. The next topic covers **over-specification**.
