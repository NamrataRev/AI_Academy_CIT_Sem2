# Outliers and Encoding Errors

---

The team sorts the attendance column from lowest to highest. Three values stand out at the very bottom: **3%**, **5%** and **8%**.

A team member says: *"These look like mistakes. Let's delete them so they don't mess up the averages."*

The class teacher stops them. *"The 3% is real. That student was in hospital for two months. She's exactly the student this AI is supposed to find."*

Deleting the unusual values would have removed the **one student who most needed help**.

At the same time, the team notices something odd in the teachers' comments. Many of them look like this:

*"à¤ªà¤¢à¤¼à¤¾à¤ˆ à¤®à¥‡à¤‚ à¤°à¥à¤šà¤¿"*

That was written in Hindi. Somewhere along the way, it turned into nonsense. The AI can't read it — so it ignores every one of those comments.

This topic covers both problems: **unusual numbers** and **broken text**.

---

## Part 1 — Outliers

An **outlier** is a value that is very different from most of the others — much bigger or much smaller.

Outliers are not automatically mistakes. There are three kinds:

| Kind | Sunrise College example | What to do |
|---|---|---|
| **Impossible** | 450 marks out of 100 | **Fix it** — find the real value from the source |
| **Unlikely** | A student scoring exactly 100 in every subject | **Check it** — it might be real, or a copy-paste error |
| **Real but rare** | 3% attendance due to a long illness | **Keep it** — it's true, and often the most important value |

The third row is the key lesson. In many AI tasks, the unusual cases are the ones that **matter most** — the student who needs help, the fraud transaction, the rare illness. Deleting outliers can delete exactly what the AI is meant to find.

### How to spot outliers

You don't need advanced maths. Three simple checks catch most of them:

```text
1. CHECK THE RULES    Values outside the allowed range
                      Marks below 0 or above 100

2. SORT AND LOOK      Sort each number column; look at the
                      top 10 and bottom 10 values

3. COMPARE TO MOST    Values far away from where most
                      others sit — most attendance is
                      70–95%, so 3% stands out
```

In Week 9, you will learn more precise ways to describe "far away from most values". For now, sorting and looking works well.

### The golden rule

**Never delete an outlier just because it's unusual.** Find out *why* it's unusual first — exactly like missing values.

---

## Part 2 — Encoding Errors

Computers store text as numbers. An **encoding** is the rule that says which number means which letter.

If a file is saved using one rule and opened using another, the computer uses the wrong letters — and the text turns into strange symbols. That is an **encoding error**.

| Should be | Shows up as |
|---|---|
| Hindi or Tamil text | à¤ªà¤¢à¤¼à¤¾à¤ˆ |
| don't | donâ€™t |
| ₹500 | â‚¹500 |

### Why it matters for AI

Encoding errors are especially harmful for AI, because so much AI works with **text**:

- The AI can't understand garbled comments, so it **ignores them**
- Comments in some languages are damaged more than others — so students in those classes are **treated differently** without anyone noticing
- Garbled text can look like real words to an AI, giving confusing results

At Sunrise College, **every comment written in Hindi** was broken. The AI was effectively ignoring one group of teachers — and their students.

### How to fix them

```text
1. Use UTF-8 everywhere
   UTF-8 is the standard encoding that handles almost every
   language. Save and open files using UTF-8.

2. Check a sample of every text column
   Read 20–30 values with your own eyes. Strange symbols
   are easy to spot once you look.

3. Re-export from the original source
   Don't try to "repair" garbled text by hand — get a clean
   copy from where the data came from.
```

**Don't fix it by deleting the strange characters.** That turns broken comments into missing comments — and the information is lost for good.

---

## Quick Recap

- An outlier is a value very different from most others
- Outliers can be impossible (fix), unlikely (check) or real but rare (keep)
- The rare cases are often exactly what the AI needs to find — never delete outliers just because they're unusual
- Spot outliers by checking rules, sorting and comparing to most values
- Encoding errors turn text into strange symbols when files are saved and opened with different rules
- They often damage some languages more than others, so they can quietly treat groups unfairly
- Use UTF-8, check text by eye, and re-export from the source instead of deleting characters

> **Interview tip:** If asked how you handle outliers, say you never remove them automatically — you sort them into impossible, unlikely and real, because in many AI tasks the rare real cases are the most important ones. Mention encoding errors as a common, silent problem in text data, especially for non-English text.

---

## What Is Next

You now know the most common data problems. The next section, **Data Cleaning Pipeline**, shows how to fix them in a planned, repeatable way — starting with the **pipeline stages**.
