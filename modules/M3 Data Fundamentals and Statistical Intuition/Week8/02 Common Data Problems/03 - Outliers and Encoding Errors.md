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

### Two standard methods: IQR and z-score

"Far away from most values" can also be measured. Data teams use two common rules. You'll learn the maths behind them in Week 9 (**Normal Distribution** and **Variance and Percentiles**). For now, just know what they are and how they're used.

**1. The IQR rule**

Sort the values and split them into four equal parts. The **middle half** of the values is called the **interquartile range (IQR)**.

```text
Attendance, sorted:
  lowest ......... [ middle half: 78% to 92% ] ......... highest
                     ↑                     ↑
                 lower quartile       upper quartile
IQR = 92 − 78 = 14

Outlier if more than 1.5 × IQR outside the middle half:
  below 78 − 21 = 57%    or    above 92 + 21 = 113%
```

So 3%, 5% and 8% are all flagged. Nothing above 113% is possible, so no high outliers.

**2. The z-score**

A **z-score** says how far a value is from the average, measured in "typical distances" (**standard deviations**, which you'll meet in Week 9).

```text
Average attendance: 84%        Typical distance: 10%
3% attendance → (3 − 84) ÷ 10 = −8.1
```

A z-score of −8.1 means "8 typical distances below average": extremely unusual. A common rule flags anything **beyond 3 or −3**.

| Method | Good for |
|---|---|
| **IQR rule** | Any data, including skewed data. Not thrown off by the outliers themselves |
| **Z-score** | Data shaped like a bell curve, where most values sit near the average |

Both methods only **flag** values to check. They don't tell you whether a value is a mistake. That still needs a person.

### The golden rule

**Never delete an outlier just because it's unusual.** Find out *why* it's unusual first — exactly like missing values.

In some fields, outliers are called **anomalies**, and finding them is **anomaly detection**. For example, a bank's fraud checks look for unusual transactions, which are often exactly the ones that matter.

---

## Part 2 — Encoding Errors

Computers store text as numbers. An **encoding** is the rule that says which number means which letter.

If a file is saved using one rule and opened using another, the computer uses the wrong letters — and the text turns into strange symbols. That is an **encoding error**. The garbled text itself has a name too: **mojibake**, a Japanese word meaning "changed characters".

### Unicode and UTF-8

These two words are often mixed up:

| Term | What it is | Like… |
|---|---|---|
| **Unicode** | One giant list giving every character in every language its own number: English letters, Hindi, Tamil, ₹, emoji | A dictionary of all characters |
| **UTF-8** | The most common way to **store** those Unicode numbers in a file | The way the dictionary is written down |

Older encodings, like **ASCII**, only cover English letters and a few symbols. That's why Hindi, Tamil and even the ₹ sign break when a file uses the wrong one.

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

In pandas, say the encoding when you open a file: `pd.read_csv("students.csv", encoding="utf-8")`.

---

## Key Terms

| Term | Meaning |
|---|---|
| **Outlier** | A value very different from most others: impossible, unlikely, or real but rare |
| **Anomaly detection** | Finding unusual values, like possible fraud |
| **Interquartile range (IQR)** | The range of the middle half of the values |
| **IQR rule** | Flag values more than 1.5 × IQR outside the middle half |
| **Z-score** | How many standard deviations a value is from the average. Beyond ±3 is usually flagged |
| **Encoding** | The rule that turns letters into numbers for storage |
| **Unicode** | The universal list giving every character in every language a number |
| **UTF-8** | The standard way to store Unicode text in files |
| **ASCII** | An old encoding that covers only English letters and basic symbols |
| **Mojibake** | Garbled text caused by an encoding error |

---

## Quick Recap

- An outlier is a value very different from most others
- Outliers can be impossible (fix), unlikely (check) or real but rare (keep)
- The rare cases are often exactly what the AI needs to find — never delete outliers just because they're unusual
- Spot outliers by checking rules, sorting and comparing to most values; the **IQR rule** and **z-scores** measure this, but only flag values for a person to check
- Encoding errors turn text into strange symbols (**mojibake**) when files are saved and opened with different rules
- **Unicode** lists every character; **UTF-8** stores them. Old encodings like **ASCII** break Indian languages
- They often damage some languages more than others, so they can quietly treat groups unfairly
- Use UTF-8, check text by eye, and re-export from the source instead of deleting characters

> **Interview tip:** If asked how you handle outliers, say you never remove them automatically — you flag them with a rule such as IQR or z-score, then sort them into impossible, unlikely and real, because in many AI tasks the rare real cases are the most important ones. Mention encoding errors as a common, silent problem in text data, especially for non-English text, fixed by using UTF-8 end to end and re-exporting from the source.

---

## What Is Next

You now know the most common data problems. The next section, **Data Cleaning Pipeline**, shows how to fix them in a planned, repeatable way — starting with the **pipeline stages**.
