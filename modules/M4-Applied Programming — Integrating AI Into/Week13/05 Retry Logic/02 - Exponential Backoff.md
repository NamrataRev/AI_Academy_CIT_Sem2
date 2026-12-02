# Exponential Backoff

---

A lift is full. Ten people are waiting, and everyone presses the button again **the moment** the doors close. The lift can't go any faster — the constant pressing just causes confusion.

Now imagine everyone waits a little before trying, and waits **longer** each time it's still full. The crowd spreads out, and everyone gets on eventually.

That's the idea behind **exponential backoff**: when a retry is needed, **wait before trying again — and wait longer each time**.

---

## Why Not Retry Immediately?

When a service fails because it's **busy** — a 429 or 529 — retrying instantly makes things worse:

```text
Service is overloaded
      ↓
1,000 requests fail
      ↓
All 1,000 retry instantly ← the service is still overloaded
      ↓
All fail again, retry again instantly...
```

The retries themselves keep the service overloaded. Waiting gives it time to **recover**.

---

## What Is Exponential Backoff?

**Exponential** means the wait **doubles** each time:

```text
wait = base delay × 2^(attempt − 1)
```

With a base delay of **0.5 seconds**:

| Retry | Calculation | Wait |
|---|---|---|
| 1st | 0.5 × 2⁰ | 0.5 seconds |
| 2nd | 0.5 × 2¹ | 1 second |
| 3rd | 0.5 × 2² | 2 seconds |
| 4th | 0.5 × 2³ | 4 seconds |

Short waits for brief problems; longer waits if the problem continues.

---

## Adding Jitter

There's still a problem. If 1,000 requests all fail at the same moment and all wait **exactly** 0.5 seconds, they all retry at the **same** moment again — a wave.

The fix is **jitter**: add a small **random** amount to each wait, so retries spread out.

```text
wait = base delay × 2^(attempt − 1) + a small random amount
```

| Without jitter | With jitter |
|---|---|
| 1,000 retries at exactly 0.5 s | Retries spread between 0.5 and 0.75 s |
| One big wave, again | A steady trickle the service can handle |

---

## The SDK Does This for API Errors

As you learned in **When to Retry**, the Anthropic SDK retries temporary API errors automatically. Between attempts, it waits as long as the service's `retry-after` header says — or, if there isn't one, it uses a short exponential backoff.

So you **don't** write backoff code for API errors — `max_retries` in `app/ai_client.py` is enough.

You **do** need it for the one kind of retry the SDK can't see: **bad answers** (`AIOutputError`).

---

## Step 1 — Write the Retry Function

Add this to **`app/analyser.py`**, below `call_ai()`, and add `import random` and `import time` at the top of the file:

```python
import random
import time


def analyse_with_retry(complaint_text: str, location: str | None, known_issues: list[str], max_attempts: int = 2):
    for attempt in range(1, max_attempts + 1):
        try:
            analysis, usage = call_ai(complaint_text, location, known_issues)
            return analysis, usage, attempt
        except AIOutputError as error:
            if str(error) == "refusal" or attempt == max_attempts:
                raise
            wait = 0.5 * (2 ** (attempt - 1)) + random.uniform(0, 0.25)
            time.sleep(wait)
```

### Line by line

| Line | What it does |
|---|---|
| `max_attempts: int = 2` | At most **2** attempts — the first try plus one retry |
| `for attempt in range(1, max_attempts + 1):` | Count attempts: 1, 2 |
| `return analysis, usage, attempt` | Success — return the answer **and** how many attempts it took |
| `except AIOutputError as error:` | Only **bad answers** are retried here — API errors pass straight through, because the SDK already retried them |
| `if str(error) == "refusal" ...: raise` | **Never** retry a refusal (**When to Retry**) |
| `... or attempt == max_attempts: raise` | Out of attempts — give up and pass the error on |
| `0.5 * (2 ** (attempt - 1))` | The exponential part — 0.5 seconds after the first failure |
| `+ random.uniform(0, 0.25)` | The jitter — up to a quarter of a second extra, at random |
| `time.sleep(wait)` | Wait before the next attempt |

### Why return the number of attempts?

So you can **log** it in **SQLite Logging**. If many requests need 2 attempts, something is wrong — maybe the prompt or `max_tokens` needs adjusting — even though users never see an error.

---

## Step 2 — Use It in the Endpoint

Replace `call_ai(...)` in your endpoint with:

```python
analysis, usage, attempts = analyse_with_retry(complaint.text, complaint.location, KNOWN_ISSUES)
```

Everything else stays the same. If both attempts fail, `analyse_with_retry` raises the `AIOutputError`, and your endpoint handles it — for now with a 503, and in the next topic with a **fallback**.

---

## Step 3 — Check the Waits

You can see the backoff and jitter without calling the AI. Create **`try_backoff.py`**:

```python
import random

for attempt in range(1, 5):
    base = 0.5 * (2 ** (attempt - 1))
    waits = [round(base + random.uniform(0, 0.25), 2) for _ in range(3)]
    print(f"After failure {attempt}: base {base} s, three random waits: {waits}")
```

Run `python try_backoff.py`:

```text
After failure 1: base 0.5 s, three random waits: [0.61, 0.53, 0.72]
After failure 2: base 1.0 s, three random waits: [1.18, 1.04, 1.21]
After failure 3: base 2.0 s, three random waits: [2.09, 2.24, 2.01]
After failure 4: base 4.0 s, three random waits: [4.17, 4.02, 4.23]
```

*(Your numbers will differ — that's the jitter.)*

Notice how the base doubles each time, and the random part makes every wait slightly different.

---

## Good Habits for Retries

| Habit | Why |
|---|---|
| **Always set a maximum number of attempts** | A loop that retries forever never gives up — and never stops charging |
| **Always wait between attempts** | Instant retries keep a busy service overloaded |
| **Add jitter** | Stops many clients retrying at the same moment |
| **Retry in one layer only** | Your code retries bad answers; the SDK retries API errors — no multiplying |
| **Keep the total wait short for users** | A 2-attempt retry with a 0.5 s wait adds little to the user's wait |
| **Log the attempts** | Frequent retries are an early warning sign |

---

## Quick Recap

- **Exponential backoff** means waiting before each retry, and doubling the wait each time
- Waiting gives a busy service time to recover; instant retries make overload worse
- **Jitter** adds a small random amount to each wait, so retries spread out instead of arriving in waves
- The SDK already uses backoff for API errors — your code only needs it for **bad answers**
- `analyse_with_retry` tries at most twice, never retries refusals, waits with backoff and jitter, and returns the number of attempts
- Always cap attempts, retry in one layer only, and log how many attempts each request needed

> **Interview tip:** If asked how you'd implement retries, describe exponential backoff with jitter and a capped number of attempts, retrying only transient failures. For LLM calls, mention letting the SDK handle HTTP-level retries and adding a single application-level retry for invalid outputs — and logging attempt counts to catch problems early.

---

## What Is Next

Retries handle brief problems. But if the AI is down for several minutes, every retry will fail too. Students still need an answer. The next topic covers **fallback behaviour**.
