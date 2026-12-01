# Logging Schema

---

A flight has a **black box** — a recorder that keeps a record of what happened during the flight. On a normal day, nobody looks at it. But when something goes wrong, it's the first thing investigators reach for. Without it, they'd only have guesses.

Your backend needs a black box too. Right now, every important event — a fallback, a retry, a safety flag, the tokens used — is **printed to the terminal**, and gone the moment the server restarts. So when the principal asks:

- *"How much did the AI cost us last week?"*
- *"How often does the fallback get used?"*
- *"Why was this complaint marked low priority?"*

…you'd have no answer.

**Logging** means saving a **record of every request** so these questions can be answered. In this section, you'll save those records in a small database called **SQLite**. This topic designs **what** to record — the **logging schema**. The next topic writes and reads the records.

---

## What Is SQLite?

**SQLite** is a database stored in a **single file** on your computer — like `logs.db`. It needs no separate server and no installation: Python includes it as a built-in module called `sqlite3`.

It stores data in **tables** — like a spreadsheet, with **columns** (the kinds of information) and **rows** (one record each). You read and write it using **SQL**, the standard language for databases.

| Good for | Not designed for |
|---|---|
| Learning, small apps, prototypes | Many servers writing at the same time |
| One app on one computer | Very large, busy systems |

For a large live system, teams usually move to a database server like PostgreSQL — but the schema design and SQL you learn here carry over almost unchanged.

---

## Why Log AI Calls?

Every question you'll want to answer later needs data recorded **now**:

| Question | Needs these columns |
|---|---|
| How much are we spending? | Tokens, cost |
| How often does the fallback run? | Source — AI or fallback |
| What goes wrong most? | Error type |
| Are retries happening a lot? | Number of attempts |
| Is it fast enough? | Response time |
| Did a prompt change make things worse? | Prompt version, model |
| How often do safety rules fire? | Flags |
| Why did this particular request behave oddly? | A request ID, to find it |

This connects straight back to **Closing the Gap** (Week 9): monitoring needs logs, and logs need a schema designed **before** problems happen.

---

## What NOT to Log

This is the most important part of the design. Logs are kept for a long time, read by many people, and copied into reports. **Anything private in a log is a privacy risk.**

| Never log | Why |
|---|---|
| **API keys** or any secret | **Keeping Secrets Safe** |
| **The student's complaint text** | It may contain names, phone numbers, room numbers or personal situations |
| **The AI's full response** | It's based on the complaint, so it can contain the same details |
| **Student names, roll numbers, contact details** | Not needed to measure the system |

Log **facts about** the request, not the **content** of it. For example, instead of the complaint, log its **length** — useful for spotting very long inputs, with nothing private in it.

This is the **only what's needed** principle from **Data Provenance** (Week 8), and India's DPDP Act expects the same care with personal data.

*The complaints themselves may still need to be stored for the helpdesk to act on — but that's **business data**, kept in a separate, protected place with its own access rules. A log is for measuring the **system**, not storing people's information.*

---

## The Schema

Here is the table design — one row for every request to `/analyse`:

| Column | Type | Example | Why |
|---|---|---|---|
| `id` | INTEGER | `1042` | Unique row number, added automatically |
| `request_id` | TEXT | `4acb37fe-...` | A unique ID for the request — to find it later |
| `created_at` | TEXT | `2026-11-27T09:14:02+00:00` | When it happened, in UTC |
| `model` | TEXT | `claude-haiku-5-5` | Which model answered |
| `prompt_version` | TEXT | `v2` | Which prompt — from **Prompt Templates** |
| `source` | TEXT | `ai` / `fallback` | Where the answer came from |
| `category` | TEXT | `wifi` | The result |
| `priority` | TEXT | `high` | The result |
| `attempts` | INTEGER | `1` | How many AI attempts — from **Exponential Backoff** |
| `input_tokens` | INTEGER | `520` | For cost |
| `output_tokens` | INTEGER | `40` | For cost |
| `cost_usd` | REAL | `0.000072` | Calculated cost, in US dollars |
| `latency_ms` | INTEGER | `1830` | How long the request took, in milliseconds |
| `error_type` | TEXT | `APITimeoutError` | What went wrong, if anything |
| `flags` | TEXT | `priority_raised_for_safety` | Content checks that fired |
| `text_length` | INTEGER | `44` | Length of the complaint — **not** the complaint itself |

### SQLite data types

| Type | Holds | Example |
|---|---|---|
| `INTEGER` | Whole numbers | `520` |
| `REAL` | Decimal numbers | `0.000072` |
| `TEXT` | Text | `"wifi"` |

Any column can also be **empty** — written `NULL` in SQL. For a fallback request, `input_tokens` and `cost_usd` are empty, because no successful AI answer was used.

### Design choices worth noticing

**A request ID, not a student ID.** Each request gets a random, unique ID. If the API also returns it to the app (an easy extension), a student reporting a problem can quote it — and you can find exactly that row — without the log ever storing who they are.

**Time in UTC.** Servers in different places and daylight-saving changes make local times confusing. Store UTC, and convert to Indian time (UTC + 5:30) when displaying.

**Cost calculated at the time.** Prices change. Storing the cost **when the call happened** keeps old records accurate after prices move.

**Short codes for errors and flags.** `"invalid_output"` and `"priority_raised_for_safety"` are easy to count and group — unlike long free-text messages.

### One simplification

When an attempt fails validation and is retried, **the failed attempt's tokens are also billed** (**When to Retry**). This schema records only the tokens of the answer that was **used**, to keep the code simple. A production system would add up the tokens across **all** attempts — including attempts that ended in a fallback.

---

## The Table in SQL

This is the schema written as SQL. You'll run it in the next topic:

```sql
CREATE TABLE IF NOT EXISTS ai_calls (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    request_id     TEXT    NOT NULL,
    created_at     TEXT    NOT NULL,
    model          TEXT,
    prompt_version TEXT,
    source         TEXT    NOT NULL,
    category       TEXT,
    priority       TEXT,
    attempts       INTEGER,
    input_tokens   INTEGER,
    output_tokens  INTEGER,
    cost_usd       REAL,
    latency_ms     INTEGER,
    error_type     TEXT,
    flags          TEXT,
    text_length    INTEGER
)
```

| SQL | Meaning |
|---|---|
| `CREATE TABLE IF NOT EXISTS ai_calls` | Create a table named `ai_calls` — but only if it isn't already there |
| `INTEGER PRIMARY KEY AUTOINCREMENT` | A unique number for each row, filled in automatically |
| `NOT NULL` | This column must always have a value |

---

## Keeping Logs Safe

Even without complaint text, logs need care:

| Rule | How |
|---|---|
| **Never commit the database** | `*.db` is already in your `.gitignore` (**.gitignore and Secrets**) |
| **Limit who can read logs** | Only the people who need them |
| **Don't keep them forever** | Decide how long logs are useful — say, 90 days — and delete older rows |

---

## Quick Recap

- **Logging** saves a record of every request, so you can answer questions about cost, quality, errors and speed later
- **SQLite** is a database in a single file, built into Python
- Design the **schema** around the questions you'll need to answer
- **Never log** secrets, complaint text, full AI responses or personal details — log facts **about** the request, like its length
- Include a **request ID**, a UTC timestamp, the model and prompt version, the source, results, attempts, tokens, cost, latency, errors and flags
- Store cost at the time of the call, and keep logs out of Git, access-limited and time-limited

> **Interview tip:** If asked what you'd log for an LLM feature, list operational facts — request ID, timestamp, model and prompt version, success or fallback, error type, attempts, token counts, cost and latency — and stress what you would **not** log: user text, full responses or secrets, because logs are long-lived and widely read. That balance between observability and privacy is what interviewers look for.

---

## What Is Next

The schema is designed. The next topic writes the code to **create the table, save a record for every request and query the results**.
