# Production AI Patterns

---

Over Weeks 12 to 14 you've built a lot: validation, structured output, retries, fallbacks, a kill switch, RAG with access control, an agent with human approval, and logging. Each was taught as a separate topic. But together they follow a small number of **patterns** that experienced teams use again and again.

A **pattern** is a proven solution to a common problem. Knowing the patterns by name helps you:

- **Recognise** what a system needs, before problems happen
- **Explain** your design in reviews and interviews
- **Reuse** what works, instead of inventing it each time

This topic names the patterns in what you've built, and adds two more: **caching** and **safe releases**.

---

## Pattern 1 — Choose the Simplest Shape

Anthropic's guide to building agents describes common shapes for AI systems, from simplest to most complex:

| Shape | How it works | Campus Help example |
|---|---|---|
| **Single call** | One AI call does the job | Week 13: classify a complaint |
| **Chaining** | Fixed steps, each using the previous result | `/ask`: retrieve → generate → check sources |
| **Routing** | Decide the **type** of request, then send it down the right path | Rule questions to `/ask`; requests needing actions to `/agent` |
| **Parallel** | Run independent calls at the same time, then combine | Check one answer for faithfulness **and** tone at once |
| **Evaluator–optimiser** | One call produces, another checks, and it tries again if needed | Generate an answer → judge it → regenerate if unsupported |
| **Agent** | The AI chooses the steps and tools | `/agent` |

The rule from **Agent Design for Domain** applies to all of them: **start with the simplest shape that works**, and move up only when measurements show a need. Each step up adds cost, time and new ways to fail.

### Model tiering

Routing also applies to **models**. Use the **smallest model that passes your evaluations** for most requests, and send only the hard cases to a larger, more expensive one. For example, a small model answers handbook questions, while a larger model is used as the **judge** in evaluation, where accuracy matters more than cost.

---

## Pattern 2 — Defence in Depth

No single check is perfect. So production systems put **several** independent checks in a row, and each one catches what others miss. This is called **defence in depth**:

```text
REQUEST   → App key, role from login, input length               (Weeks 12, 14)
RETRIEVAL → Access filter in the search, distance threshold       (Retrieval Pipeline)
PROMPT    → Rules, content in tags, "data, not instructions"      (Weeks 13, 14)
MODEL     → Structured output, max_tokens, stop_reason checks     (Week 13)
OUTPUT    → Schema validation, source check, safety rules in code (Weeks 13, 14)
ACTIONS   → Least-privilege tools, draft then human confirmation  (Agent Design)
```

Look at how **access to staff documents** is protected: by the role from login, by the filter **inside** the search, and by the source check on the answer. All three would have to fail for a leak to happen.

The most important rule: **anything that must always happen is enforced in code**, not only in the prompt.

---

## Pattern 3 — Degrade Gracefully

When part of the system fails, give the **best answer still possible**, rather than an error. Plan the steps down in advance:

```text
Full answer      AI answers from retrieved sections, with sources
      ▼  AI fails or is switched off
Helpful fallback  The retrieved sections, for the student to read      (Query Endpoint)
      ▼  Search fails too
Basic message    "Please try again, or contact the college office"
```

Plus a **kill switch** (`AI_ENABLED`) to drop to the fallback instantly, and `/health` reporting `degraded` so the team knows. You built all of this in Week 13. RAG made the fallback **more useful**, because retrieval works without the chat model.

---

## Pattern 4 — Caching

Many students ask the **same** questions, especially near deadlines. Calling the AI again for an identical question wastes money and time. There are two kinds of caching:

| Kind | What's reused | Who does it |
|---|---|---|
| **Prompt caching** | The processed **start** of a prompt that's identical across calls, like long instructions. Charged at about 10% of the input price | The AI provider (**RAG vs Fine-Tuning vs Larger Context**) |
| **Answer caching** | The **whole answer** to a question asked before | **Your code** |

### Step 1 — Add an answer cache

Create **`app/answer_cache.py`**:

```python
import time

CACHE_TTL_SECONDS = 60 * 60   # keep cached answers for 1 hour

_cache = {}


def _key(question: str, role: str) -> tuple[str, str]:
    return role, " ".join(question.lower().split())


def get_cached(question: str, role: str) -> dict | None:
    entry = _cache.get(_key(question, role))
    if entry is None or time.time() - entry["saved_at"] > CACHE_TTL_SECONDS:
        return None
    return entry["response"]


def save_cached(question: str, role: str, response: dict) -> None:
    _cache[_key(question, role)] = {"response": response, "saved_at": time.time()}


def clear_cache() -> None:
    _cache.clear()
```

| Part | Why |
|---|---|
| Key includes the **role** | A staff answer may use staff-only documents. It must **never** be served to a student |
| `" ".join(question.lower().split())` | *"What time do the hostel gates close?"* and *"  what time do the HOSTEL gates close? "* count as the same question |
| `CACHE_TTL_SECONDS` | Answers expire after an hour |
| `clear_cache()` | Called whenever **documents change**, so no answer is based on an old rule |

### Step 2 — Use it in `app/main.py`

Import it:

```python
from app.answer_cache import clear_cache, get_cached, save_cached
```

At the start of `ask()`, after `record` is created:

```python
    cached = get_cached(body.question, role)
    if cached is not None:
        record.update(mode="cache", answered=cached["answered"], latency_ms=int((time.perf_counter() - started) * 1000))
        log_call(record)
        return AskResponse(**cached, mode="cache", request_id=request_id)
```

Just before `# 4. LOG and RESPOND`:

```python
    if mode == "ai" or mode == "no_match":
        save_cached(body.question, role, {"answer": answer, "answered": answered, "sources": sources})
```

Add `clear_cache()` after `add_chunks(...)` in `add_or_update_document()`, and after `path.unlink()` in `remove_document()`. Finally, add `"cache"` to the `mode` options in `AskResponse`:

```python
    mode: Literal["ai", "fallback", "no_match", "cache"]
```

### What gets cached, and what doesn't

| Cached | Not cached | Why |
|---|---|---|
| `ai` answers | | A good answer, worth reusing |
| `no_match` | | Nothing found, and that won't change until documents do |
| | `fallback` | A temporary problem. Next time the AI may be working again |
| | **Agent** answers | They depend on the **student** and on **live data**, like a complaint's status |

### Try it

| Try | Expected `mode` |
|---|---|
| Ask *"What time do the hostel gates close?"* as a student | `ai` |
| Ask it again, in different capitals and spacing | `cache`, instantly, with no AI cost |
| Ask it with the **staff** key | `ai`: a separate cache entry |
| Update `hostel_rules.md` through `POST /documents`, then ask again | `ai`: the cache was cleared |

In production, the cache would live in a shared store like **Redis**, for the same reasons as sessions (**State and Memory**).

---

## Pattern 5 — Version Everything, Release Safely

An AI system's behaviour depends on more than its code:

| What | Where you record it |
|---|---|
| Prompt | `PROMPT_VERSION`, logged with each request |
| Chat model | `AI_MODEL`, logged |
| Embedding model | Stored with the index, and checked at startup (**Vector Databases**) |
| Documents | "Last updated" date, in every citation |
| Thresholds and limits | Settings in `.env` and in code, kept in Git |

Change **any** of these and answers can change. So treat each change like a code change.

### A safe release

```text
1. CHANGE ONE THING          e.g. the embedding model
2. RUN THE EVALUATIONS       Retrieval metrics, answer quality, agent scenarios
3. CHECK THE GATES           No metric drops; access leaks = 0; forbidden actions = 0
4. RELEASE TO A FEW FIRST    e.g. one department, or 10% of requests
5. WATCH THE MONITORING      Not-answered rate, fallback rate, feedback, cost
6. ROLL OUT, OR ROLL BACK    Rolling back = changing the setting back
```

Step 4 is called a **canary release**, after the canaries once taken into mines to warn of danger early. If something is wrong, only a few users see it. Step 6 is easy **because** every version is a setting: undoing a bad change takes minutes, not a rebuild.

---

## Pattern 6 — Control Cost by Design

| Control | Where |
|---|---|
| Smallest suitable model, low effort | Weeks 12 and 13 |
| `max_tokens`, input length limits, `MAX_STEPS` | Every endpoint |
| Skip the AI when nothing relevant is found | `no_match` |
| Short tool results; limited memory | Agent and sessions |
| Answer and prompt caching | This topic |
| **Batch processing** for work that can wait | Anthropic's Batch API is **50% cheaper**. Useful for running evaluations overnight |
| A spending limit in the provider's console | Week 12 |
| Cost per request in the logs | Watched daily (**Monitoring and Observability**) |

---

## Quick Recap

- **Patterns** are proven solutions. Name them to recognise, explain and reuse good designs
- **Simplest shape first**: single call, chaining, routing, parallel, evaluator–optimiser, agent. Route to the smallest model that passes
- **Defence in depth**: several independent checks; anything that must always happen is enforced in code
- **Degrade gracefully**: plan the steps down, with a kill switch and health reporting
- **Caching**: prompt caching by the provider; answer caching by you, keyed by **role**, with expiry, and **cleared when documents change**
- **Version everything** that affects behaviour, and release with evaluation gates, a canary and an easy rollback
- **Control cost by design**, at every layer

> **Interview tip:** If asked what makes an AI system production-ready, name the patterns: the simplest architecture that meets the need, with routing to cheaper paths and models; defence in depth with critical rules enforced in code; graceful degradation with a kill switch; caching, including role-aware answer caching invalidated when source data changes; versioning prompts, models, embeddings and documents with evaluation gates and canary releases; and cost limits at every layer.

---

## What Is Next

Patterns help you build the system well. But once real people use it, you need to see what it's **actually** doing, day by day. The final topic is **monitoring and observability**.

---

**Sources**

- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents) — workflow shapes and starting simple
- [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Anthropic: Claude Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview) — Batch API 50% discount
