# Monitoring and Observability

---

Your evaluations passed. The system went live. Now real students are using it, asking questions nobody put in a golden set, at times nobody planned for, while documents change and the AI provider has the occasional bad day.

In **Closing the Gap** (Week 9), you learned that a system can pass every test and still fail in the real world, and that **monitoring** is how you find out. This topic applies that to the Campus Help system: what to watch, how to turn logs into a daily report, how to raise alerts, and how to investigate when something looks wrong.

| Term | Meaning | Question it answers |
|---|---|---|
| **Monitoring** | Watching a set of **known** signals, with alerts when they go wrong | *"Is the system healthy right now?"* |
| **Observability** | Recording enough about each request that you can answer **new** questions later, without changing the code | *"Why did **this** request go wrong?"* |

Monitoring tells you **that** something is wrong. Observability helps you find out **why**.

---

## What to Watch

You already log one row per request (`rag_calls`, `agent_calls`). These are the signals that matter for a RAG and agent system:

| Area | Signal | What a change might mean |
|---|---|---|
| **Health** | Fallback rate, errors by type | The AI provider is failing, or the API key has a problem |
| **Speed** | Response time: **p50 and p95** | Slow AI calls, or too many agent steps |
| **Coverage** | **Not-answered rate** | Students asking about things the documents don't cover |
| **Retrieval** | **Average best distance** | Questions drifting away from what's indexed |
| **Quality** | **Feedback**: helpful or not | Answers that are found but not useful |
| **Cost** | Cost per day; per `/ask` vs per `/agent` | A prompt change, more agent use, or abuse |
| **Agent** | Tool calls per task; `max_steps` failures | The agent getting confused or looping |

Notice how many signals come from columns added **this week**: `best_distance`, `chunk_ids`, `mode`, `tools_used`, `tool_calls`. Logging was designed for monitoring from the start.

### Why p95, not the average

Most answers take 1 to 2 seconds. A few take 10 seconds, when the AI times out and the fallback runs. An average hides those slow requests. **p95** (the time that 95% of requests finish within) shows them. This is **Variance and Percentiles** from Week 9.

---

## Step 1 — Collect Feedback

Numbers like "not answered" show **what the system did**. Only students can say whether an answer **helped**. Add a simple feedback endpoint: a thumbs up or thumbs down under each answer, linked by `request_id`.

Add to **`app/logging_db.py`**:

```python
CREATE_FEEDBACK_TABLE = """
CREATE TABLE IF NOT EXISTS feedback (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    request_id  TEXT    NOT NULL,
    created_at  TEXT    NOT NULL,
    helpful     INTEGER NOT NULL
)
"""


def init_feedback_table() -> None:
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(CREATE_FEEDBACK_TABLE)


def save_feedback(request_id: str, helpful: bool) -> None:
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            "INSERT INTO feedback (request_id, created_at, helpful) VALUES (?, ?, ?)",
            (request_id, datetime.now(timezone.utc).isoformat(), int(helpful)),
        )
```

Add to **`app/schemas.py`**:

```python
class FeedbackIn(BaseModel):
    request_id: str = Field(pattern=r"^[0-9a-f-]{36}$")
    helpful: bool
```

In **`app/main.py`**, import `init_feedback_table` and `save_feedback` from `app.logging_db` and `FeedbackIn` from `app.schemas`, call `init_feedback_table()` in `lifespan`, and add:

```python
@app.post("/feedback")
def feedback(body: FeedbackIn, role: str = Depends(get_role)):
    save_feedback(body.request_id, body.helpful)
    return {"saved": True}
```

Feedback is stored by **request id only**, so it can be joined to the log row for that request, still with no question text and no student identity.

---

## Step 2 — A Daily Report

Create **`monitor.py`** in the project folder:

```python
import sqlite3

conn = sqlite3.connect("logs.db")
DAYS = "date(created_at) > date('now', '-7 days')"


def percentile(values: list[int], p: float) -> int:
    values = sorted(values)
    return values[min(len(values) - 1, int(p * len(values)))] if values else 0


print("CAMPUS HELP — LAST 7 DAYS\n")

print("Day          Requests  Not answered  Fallback  Avg best distance")
for day, total, not_answered, fallback, distance in conn.execute(f"""
    SELECT date(created_at), COUNT(*),
           AVG(answered = 0 AND mode != 'fallback'), AVG(mode = 'fallback'), AVG(best_distance)
    FROM rag_calls WHERE {DAYS} GROUP BY date(created_at) ORDER BY 1
"""):
    print(f"{day}   {total:>8}  {not_answered:>12.0%}  {fallback:>8.0%}  {distance:>17.2f}")

latencies = [row[0] for row in conn.execute(f"SELECT latency_ms FROM rag_calls WHERE {DAYS} AND mode = 'ai'")]
print(f"\n/ask response time (AI answers):  p50 {percentile(latencies, 0.50)} ms   p95 {percentile(latencies, 0.95)} ms")

rag_cost = conn.execute(f"SELECT SUM(cost_usd) FROM rag_calls WHERE {DAYS}").fetchone()[0] or 0
agent_cost, agent_tasks, avg_tools, agent_failures = conn.execute(f"""
    SELECT SUM(cost_usd), COUNT(*), AVG(tool_calls), SUM(mode = 'fallback') FROM agent_calls WHERE {DAYS}
""").fetchone()
print(f"Cost:  /ask ${rag_cost:.4f}   /agent ${agent_cost or 0:.4f}")
print(f"Agent: {agent_tasks} tasks, {avg_tools:.1f} tool calls on average, {agent_failures} failed")

print("\nErrors:")
for source, error, count in conn.execute(f"""
    SELECT 'ask', error_type, COUNT(*) FROM rag_calls WHERE {DAYS} AND error_type IS NOT NULL GROUP BY 2
    UNION ALL
    SELECT 'agent', error_type, COUNT(*) FROM agent_calls WHERE {DAYS} AND error_type IS NOT NULL GROUP BY 2
"""):
    print(f"  {source:<6} {error:<18} {count}")

helpful, rated = conn.execute(f"SELECT SUM(helpful), COUNT(*) FROM feedback WHERE {DAYS}").fetchone()
print(f"\nFeedback: {helpful} of {rated} rated answers were helpful ({helpful / rated:.0%})")

# Alerts: compare the last day with the week
print("\nALERTS")
last_day = conn.execute("SELECT MAX(date(created_at)) FROM rag_calls").fetchone()[0]
week_rate, day_rate = conn.execute(f"""
    SELECT AVG(answered = 0 AND mode != 'fallback'),
           AVG(CASE WHEN date(created_at) = ? THEN (answered = 0 AND mode != 'fallback') END)
    FROM rag_calls WHERE {DAYS}
""", (last_day,)).fetchone()
alerts = []
if day_rate > 1.5 * week_rate:
    alerts.append(f"Not-answered rate on {last_day} is {day_rate:.0%}, against {week_rate:.0%} for the week. "
                  "Students may be asking about something the documents don't cover.")
fallback_rate = conn.execute(f"SELECT AVG(mode = 'fallback') FROM rag_calls WHERE {DAYS}").fetchone()[0]
if fallback_rate > 0.05:
    alerts.append(f"Fallback rate is {fallback_rate:.0%} (limit 5%). Check the AI provider and API key.")
print("\n".join(f"  ! {a}" for a in alerts) or "  None")
```

### The new SQL

| SQL | Meaning |
|---|---|
| `date(created_at) > date('now', '-7 days')` | Only the last 7 days, including today |
| `AVG(mode = 'fallback')` | In SQLite, a comparison is 1 or 0, so its **average** is the share of rows where it's true: the fallback **rate** |
| `answered = 0 AND mode != 'fallback'` | "Not answered" means the system **looked and found nothing useful**. Fallbacks are counted separately, because they're a health problem, not a coverage problem |
| `CASE WHEN date(created_at) = ? THEN ... END` | Only counts rows from the last day; other rows become empty and are left out of the average |
| `UNION ALL` | Joins the results of two queries into one list |

---

## Step 3 — Try It With Practice Data

Your own `logs.db` only has a few test requests. To practise, create a week of **made-up** traffic with the script in the **Appendix** at the end of this topic, then run:

```bash
python make_sample_logs.py
python monitor.py
```

Your dates will be the last 7 days:

```text
CAMPUS HELP — LAST 7 DAYS

Day          Requests  Not answered  Fallback  Avg best distance
2026-11-21        120            9%        5%               0.33
2026-11-22        122           10%        7%               0.34
2026-11-23        140            7%        4%               0.32
2026-11-24        113            7%        4%               0.33
2026-11-25        124            5%        4%               0.33
2026-11-26        114           32%        1%               0.42
2026-11-27        140           36%        4%               0.45

/ask response time (AI answers):  p50 1578 ms   p95 2345 ms
Cost:  /ask $0.0707   /agent $0.0936
Agent: 203 tasks, 1.6 tool calls on average, 10 failed

Errors:
  ask    APITimeoutError    37
  agent  max_steps          10

Feedback: 109 of 148 rated answers were helpful (74%)

ALERTS
  ! Not-answered rate on 2026-11-27 is 36%, against 15% for the week. Students may be asking about something the documents don't cover.
```

---

## Step 4 — Read the Report

### The alert

For five days, about **1 in 12** questions went unanswered. Then it jumped to **about 1 in 3**. At the same time, the **average best distance** rose from about 0.33 to 0.45: questions were matching the documents **less closely**.

Two signals moving together tell a story: students started asking about **something new**. In this practice data, it's the **exam timetable**, released this week and not in any indexed document. This is **distribution shift** (Week 9): the questions changed, so a system that tested well is now failing on real traffic.

**The fix isn't in the code.** It's to:

1. Add the exam timetable through `POST /documents` (**Indexing Endpoint**)
2. Add a few exam-timetable questions to the **golden sets**, so this gap is tested from now on
3. Watch the not-answered rate fall over the next day

Monitoring found the gap; the RAG design made it a five-minute fix.

### The rest

| Signal | Reading |
|---|---|
| **Fallback** 1% to 7% a day, all `APITimeoutError` | Under the 5% alert limit overall, but 7% on one day. Worth watching. If it rises, check the provider's status page and your timeout setting |
| **p95 2,345 ms** | 95% of AI answers come back in under 2.4 seconds. Fallbacks are excluded here; they take 10+ seconds, because they wait for the timeout |
| **Cost** | 873 `/ask` requests cost about **$0.07**; 203 agent tasks cost about **$0.09**. So an agent task costs roughly **5 to 6 times** an `/ask` request, as **Agent Design for Domain** predicted |
| **Agent** `max_steps` 10 of 203 | About 5% of agent tasks hit the step limit. Worth investigating: which requests confuse it? |
| **Feedback** 74% helpful | A starting point. Watch the trend, and look at **which** requests got a thumbs down |

---

## Step 5 — Investigate One Request

A student reports: *"The assistant said it couldn't find the late-submission rule!"* They quote the **request id** from the response.

```sql
SELECT created_at, role, mode, answered, chunk_ids, best_distance, error_type, prompt_version, embedding_model
FROM rag_calls WHERE request_id = '0dddf4ae-8857-4773-998a-549adafe43e5'
```

That one row tells you a lot, without ever having stored the question:

| If you see… | Likely cause |
|---|---|
| `chunk_ids` empty, `mode = no_match` | Retrieval found nothing. Check the embedding model, threshold and documents |
| `academic_handbook-3` retrieved, `answered = 0` | The right chunk was found, but the AI declined. Check the prompt (**Faithfulness and Answer Quality**) |
| `mode = fallback`, `error_type = APITimeoutError` | The AI provider was slow |
| An unexpected `prompt_version` or `embedding_model` | A release changed something |

This is **observability**: recording the right facts about each request, so new questions can be answered later. Large systems use **tracing** tools (OpenTelemetry is a common standard) that record each step of a request, such as the search, each AI call and each tool call, with timings, all linked by one id. Your `request_id` is the same idea in its simplest form.

---

## Checking Quality Without Storing Questions

There's a real tension here. To check answers for **faithfulness** in production, you need the question, the chunks and the answer. But you deliberately **don't log** question text, for privacy.

Ways teams handle this:

| Approach | How |
|---|---|
| **Ask permission** | A thumbs-down offers *"Share this question with the team to help us improve?"* Only shared examples are kept, in a protected place, for a limited time |
| **Review a small, consented sample** | E.g. students in a pilot group agree to have their conversations reviewed |
| **Rely on the golden sets** | Keep them growing with realistic questions, and run them on every change |

What you should **not** do is quietly start logging every question "just for quality". That's a privacy decision, not a technical one.

---

## Alerts That People Trust

| Good practice | Why |
|---|---|
| Compare with **normal** (the week's rate), not a fixed number only | Traffic varies by day and term |
| Alert on things someone can **act on** | Every alert in `monitor.py` says what to check |
| Keep the number of alerts **small** | Too many alerts, and people start ignoring all of them (**alert fatigue**) |
| Send them where people **look** | Email or chat, not just a terminal. Run `monitor.py` on a schedule |
| Hard limits for things that must **never** happen | A leak of staff-only content is not a "trend". One case is an incident |

---

## The Full Loop

Monitoring isn't the end of the process. It feeds the start of the next round:

```text
MONITOR  →  find a problem (e.g. exam timetable questions unanswered)
   ↓
ADD TO GOLDEN SETS  →  so it's tested from now on
   ↓
FIX  →  a document, the prompt, a threshold, a model
   ↓
EVALUATE  →  retrieval, answers, agent scenarios; check the gates
   ↓
RELEASE SAFELY  →  canary, then everyone
   ↓
MONITOR …
```

This is the **EDD loop** from Week 11, running continuously on a live system.

---

## Quick Recap

- **Monitoring** watches known signals and alerts; **observability** records enough per request to answer new questions later
- Watch **health** (fallbacks, errors), **speed** (p50, p95), **coverage** (not-answered rate), **retrieval** (best distance), **quality** (feedback), **cost** and **agent behaviour**
- A **daily report** from the logs turns rows into decisions. **Alerts** compare against normal, say what to check, and stay few
- Two signals moving together, like not-answered and distance, point to **distribution shift**. In RAG, the fix is often a **new document**
- A **request id** lets you investigate one request without storing what was asked
- Production quality checks need questions, so collect them **with permission**, not by quietly logging everything
- Every problem found goes into the golden sets, and through the **EDD loop**

> **Interview tip:** If asked how you'd monitor a RAG or agent system in production, list the signals: fallback and error rates, p50 and p95 latency, the rate of unanswered questions, retrieval similarity scores, user feedback, cost per request and per day, and agent step counts and failures. Explain how a rising unanswered rate combined with worse retrieval scores signals distribution shift and usually means a missing document, and how request ids let you investigate individual failures without logging user content.

---

## What Is Next

This completes Week 14. You've built a complete AI system: **RAG** over the college's documents, with search by meaning, access control and up-to-date indexing; **evaluation** of retrieval and answers; an **agent** that can look things up and draft actions under human control; and the **patterns and monitoring** that keep it reliable in production.

---

## Appendix — Practice Data Script

Create **`make_sample_logs.py`** in the project folder. It fills `logs.db` with a week of **made-up** requests, including a new topic appearing in the last two days. You don't need to understand every line; it exists so `monitor.py` has something to report. Use it on a **copy** of your project, or delete `logs.db` afterwards, so practice data never mixes with real logs.

```python
# Practice data: fills logs.db with 7 days of made-up requests, so you can try monitor.py.
import random
import sqlite3
import uuid
from datetime import datetime, timedelta, timezone

from app.logging_db import init_agent_table, init_db, init_feedback_table

init_db()
init_agent_table()
init_feedback_table()
random.seed(7)
conn = sqlite3.connect("logs.db")
today = datetime.now(timezone.utc).replace(hour=12, minute=0, second=0, microsecond=0)


def ask_row(new_topic: bool):
    """One made-up /ask request: (mode, answered, best_distance, cost, latency_ms, error)."""
    r = random.random()
    if new_topic:                                   # a question the documents don't cover
        return "ai", 0, round(random.uniform(0.55, 0.74), 2), 0.0001, random.randint(900, 2600), None
    if r < 0.08:
        return "cache", 1, None, None, random.randint(20, 60), None
    if r < 0.14:
        return "no_match", 0, None, None, random.randint(40, 120), None
    if r < 0.18:
        return "fallback", 0, round(random.uniform(0.2, 0.5), 2), None, random.randint(10000, 12500), "APITimeoutError"
    return "ai", 1, round(random.uniform(0.18, 0.5), 2), 0.0001, random.randint(800, 2400), None


for days_ago in range(6, -1, -1):
    day = today - timedelta(days=days_ago)
    exam_week = days_ago <= 1                       # the last two days: a new topic appears

    for _ in range(random.randint(110, 140)):
        request_id = str(uuid.uuid4())
        created_at = (day - timedelta(minutes=random.randint(0, 600))).isoformat()
        mode, answered, distance, cost, latency, error = ask_row(exam_week and random.random() < 0.3)
        conn.execute(
            "INSERT INTO rag_calls (request_id, created_at, role, mode, answered, best_distance,"
            " cost_usd, latency_ms, error_type) VALUES (?, ?, 'student', ?, ?, ?, ?, ?, ?)",
            (request_id, created_at, mode, answered, distance, cost, latency, error),
        )
        if random.random() < 0.15:                  # about 15% of students give feedback
            helpful = random.random() < (0.85 if answered else 0.25)
            conn.execute("INSERT INTO feedback (request_id, created_at, helpful) VALUES (?, ?, ?)",
                         (request_id, created_at, int(helpful)))

    for _ in range(random.randint(25, 35)):
        created_at = (day - timedelta(minutes=random.randint(0, 600))).isoformat()
        failed = random.random() < 0.04
        tool_calls = random.choice([1, 1, 1, 2, 2, 3])
        conn.execute(
            "INSERT INTO agent_calls (request_id, created_at, role, mode, tool_calls, cost_usd,"
            " latency_ms, error_type) VALUES (?, ?, 'student', ?, ?, ?, ?, ?)",
            (str(uuid.uuid4()), created_at, "fallback" if failed else "ai", None if failed else tool_calls,
             None if failed else 0.0003 * tool_calls, random.randint(2500, 9000), "max_steps" if failed else None),
        )

conn.commit()
print("Practice logs created in logs.db")
```
