# Graceful Degradation

---

When a busy restaurant's tandoor breaks down on a Saturday night, a well-run restaurant doesn't close. It **removes the tandoor dishes from the menu**, tells customers *"no rotis tonight — we have rice and parathas instead"*, and keeps serving everything else.

A badly run restaurant either closes completely, or keeps taking roti orders it can't make — so customers wait an hour and leave angry.

**Graceful degradation** means: when **part** of a system fails, the **rest keeps working** — with reduced features, clearly communicated — instead of the whole system failing.

---

## Fallback vs Graceful Degradation

These two ideas are related, but they work at different levels:

| | Fallback | Graceful degradation |
|---|---|---|
| **Level** | **One request** | The **whole service** |
| **Question** | *"This AI call failed — what answer do I give?"* | *"A part of the system is down — how does the service keep running?"* |
| **Example** | Use keyword rules for this complaint | Switch off the AI for everyone during an outage; keep accepting complaints even if logging breaks |

You built the fallback in the last topic. This topic looks at the system as a whole.

---

## Step 1 — List What Can Fail

Every part of the Complaint Analyser can fail. Decide, **in advance**, what happens when each one does:

| Part | If it fails… | The service should… |
|---|---|---|
| **AI service** | No analysis for any complaint | Use the fallback, mark for review — **keep accepting complaints** |
| **Logging database** | Records can't be saved | **Still answer the student** — losing a log line is much better than losing a complaint |
| **Known-issues list** | No campus updates | Send "None" — the AI still works without it |
| **Content checks** | — | Never skip these: they're plain code, and they protect safety |

The pattern: **the core job — accepting and sorting complaints — must keep working.** Extras can be lost for a while.

---

## Step 2 — Define Service Levels

It helps to name the levels the service can run at:

| Level | What works | When |
|---|---|---|
| **Full** | AI analysis, content checks, logging | Normal operation |
| **Reduced** | Keyword fallback, content checks, logging; every answer marked for review | The AI is down or switched off |
| **Minimal** | Fallback and content checks, but **no logging** | The AI **and** the database are down |

In **every** level, a student who submits a complaint gets a sensible answer, and safety complaints are marked **high**.

---

## Step 3 — Add an AI On/Off Switch

During a long AI outage — or if the AI starts giving bad answers, or costs suddenly spike — you want to switch it off **for everyone** immediately, without changing code. This is often called a **kill switch**.

Add a setting to **`.env`**:

```text
AI_ENABLED=true
```

Read it in **`app/config.py`**:

```python
AI_ENABLED = os.getenv("AI_ENABLED", "true").lower() == "true"
```

`.lower() == "true"` turns the text in `.env` into a real `True` or `False` — and treats `"TRUE"` or `"True"` the same way.

Then, in the endpoint, only call the AI when it's switched on:

```python
from app.config import AI_ENABLED


@app.post("/analyse", response_model=AnalysisResponse)
def analyse_complaint(complaint: ComplaintIn):
    analysis, source = None, "ai"

    if AI_ENABLED:
        try:
            analysis, usage, attempts = analyse_with_retry(complaint.text, complaint.location, KNOWN_ISSUES)
        except (anthropic.APIError, AIOutputError) as error:
            print("AI unavailable, using fallback:", type(error).__name__, error)

    if analysis is None:
        analysis, source = fallback_analysis(complaint.text), "fallback"

    analysis, flags = check_content(analysis, complaint.text)
    needs_review = source == "fallback" or bool(flags)

    return AnalysisResponse(**analysis.model_dump(), source=source, needs_review=needs_review)
```

| Situation | What happens |
|---|---|
| `AI_ENABLED=true`, AI works | AI answer — **full** service |
| `AI_ENABLED=true`, AI fails | Fallback for that request |
| `AI_ENABLED=false` | **No AI calls at all** — every request uses the fallback straight away, with no waiting and no cost |

Notice the structure: `analysis` starts as `None`, and **anything** that leaves it as `None` — the AI being off, or failing — ends up at the same fallback line. One path for every failure is easier to get right.

### When to use the switch

- The AI provider reports an outage — **stop waiting for timeouts on every request**
- The AI starts giving clearly wrong answers after a change — **stop the damage** while you investigate
- Costs suddenly jump — **stop spending** while you find out why

After changing `.env`, restart the server.

---

## Step 4 — Report the Service Level

Operators need to know which level the service is running at. Update the **`/health`** endpoint:

```python
@app.get("/health")
def health():
    return {"status": "ok" if AI_ENABLED else "degraded", "ai_enabled": AI_ENABLED}
```

With the AI switched off, `/health` returns:

```json
{"status": "degraded", "ai_enabled": false}
```

**"Degraded"** means: *working, but with reduced features.* Monitoring tools that check `/health` every minute can alert the team automatically.

---

## Step 5 — Make Logging Unable to Break Requests

In **SQLite Logging**, you'll save a record of every request. If the database has a problem — a full disk, a locked file — saving the record will fail.

The rule: **a logging failure must never stop the student getting an answer.** You'll build this in by wrapping the database write in its own `try` / `except`, so a failure prints a warning and the request continues normally.

---

## Tell Users What's Happening

Degrading **gracefully** includes being **honest** with users. The response already includes `source` and `needs_review`. A frontend app can use them:

| Response | What the app can show |
|---|---|
| `"source": "ai"` | *"Your complaint has been sorted and sent to the Wi-Fi team."* |
| `"source": "fallback"` | *"Your complaint has been received. A staff member will review it shortly."* |

The student isn't shown an error, isn't asked to try again, and isn't misled — they're told what's actually happening.

---

## A Simple Test Plan

Try each level on purpose — it's the only way to know they work:

| Test | How | Expected |
|---|---|---|
| **Full** | Normal settings | `source: "ai"`; `/health` says `ok` |
| **AI fails** | Break one character of the API key, restart | `source: "fallback"`, `needs_review: true`, status 200 |
| **AI switched off** | `AI_ENABLED=false`, restart | Instant fallback answers; `/health` says `degraded` |
| **Safety in reduced mode** | AI off; send *"Smoke coming from the lab"* | Priority `high` |

**Change everything back** after testing.

---

## Quick Recap

- **Graceful degradation** keeps the core service working when a part fails, with reduced features clearly communicated
- A **fallback** handles one request; graceful degradation plans for the **whole service**
- List every part that can fail and decide in advance what happens — the core job must keep working
- Define **service levels** — full, reduced, minimal — with safety checks in every level
- Add an **AI on/off switch** in `.env` to stop AI calls instantly during outages, bad behaviour or cost spikes
- Report the level in **`/health`** — `ok` or `degraded`
- Logging must never break a request; tell users honestly what's happening

> **Interview tip:** If asked how you'd design an AI feature for reliability, describe graceful degradation: identify each dependency, decide in advance how the service behaves without it, keep the core job working with a rules-based fallback, provide a kill switch to disable AI calls instantly, expose a degraded status in the health check, and never let non-essential parts like logging fail a user's request.

---

## What Is Next

Throughout this week, important events — fallbacks, retries, flags, token counts — have only been printed to the terminal, and lost when the server stops. The next section, **SQLite Logging**, starts with the **logging schema**: deciding exactly what to record.
