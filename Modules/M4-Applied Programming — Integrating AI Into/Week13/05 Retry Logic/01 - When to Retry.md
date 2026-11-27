# When to Retry

---

You call a friend and the call doesn't connect. Do you try again?

- If the network was busy — **yes**, try again in a minute. It will probably work.
- If you dialled a wrong number — **no**. Calling again won't change anything.
- If your phone has no balance — **no**. You need to recharge first.

Some failures are **temporary** — trying again later can succeed. Others are **permanent** — trying again just wastes time and money, because the same thing will fail the same way.

AI calls fail in both ways. Knowing **which failures are worth retrying** is one of the most important decisions in an AI backend.

---

## Temporary vs Permanent Failures

| | Temporary | Permanent |
|---|---|---|
| **Cause** | A passing problem — busy service, brief network trouble | Something about the request itself is wrong |
| **Will retrying help?** | Often, yes | No — it fails the same way every time |
| **What to do** | Wait a little, try again a limited number of times | Fix the cause, or use a fallback |

---

## Which AI Failures to Retry

These are the failures you've met so far, sorted:

| Failure | Status / reason | Temporary? | Retry? |
|---|---|---|---|
| **Couldn't connect** | `APIConnectionError` | Usually | ✓ Yes |
| **No answer in time** | `APITimeoutError` | Usually | ✓ Yes — a limited number of times |
| **Too many requests** | **429** `RateLimitError` | Yes | ✓ Yes — after waiting |
| **Service problem or overloaded** | **500, 502, 503, 529** | Usually | ✓ Yes |
| **Bad request** | **400** | No | ✗ No — fix the request |
| **Wrong or missing key** | **401** | No | ✗ No — fix the key |
| **Not allowed** | **403** | No | ✗ No |
| **Wrong model name** | **404** | No | ✗ No — fix the setting |
| **Answer cut off** | `max_tokens` | Sometimes | ✓ Once — if it keeps happening, raise `max_tokens` |
| **Answer didn't match the schema** | `invalid_output` | Usually | ✓ Once |
| **Model refused** | `refusal` | No | ✗ No — the same request will be refused again |

Notice that this matches what you learned in **HTTP Methods and Status Codes**: **4xx** errors are the client's fault — retrying won't help (except **429**, which literally means "slow down and try again"). **5xx** errors are the server's problem — a later retry may work.

**529** is a status Anthropic uses when its service is temporarily **overloaded** — a temporary problem, worth retrying.

---

## Good News: The SDK Already Retries API Errors

You don't have to write retry code for API errors. The Anthropic SDK **automatically retries** these, as you set in **SDK Setup** with `max_retries`:

- Connection errors and timeouts
- **408** Request Timeout, **409** Conflict, **429** Too Many Requests
- **5xx** server errors (including 529)

It **doesn't** retry 400, 401, 403 or 404 — exactly the permanent errors in the table.

And when a service says how long to wait — a `retry-after` header on a 429 — the SDK waits that long. Otherwise, it waits a short, growing time between attempts, called **backoff** (next topic).

So for **API errors**, your job is just to choose sensible settings.

---

## What the SDK Can't Retry: Bad Answers

The SDK only knows about **HTTP** failures. When the call **succeeds** — status 200 — but the **answer** is unusable (`max_tokens`, `invalid_output`), the SDK sees a success.

Those are your `AIOutputError`s from **Schema Validation**, and **your code** decides whether to retry them:

| Your error | Retry? | Why |
|---|---|---|
| `invalid_output` | ✓ Once | AI answers vary — a second attempt usually works |
| `max_tokens` | ✓ Once | Thinking length varies; if it happens often, raise `max_tokens` |
| `empty_response` | ✓ Once | Rare and usually temporary |
| `refusal` | ✗ Never | The same request will be refused again — and you pay for it |

You'll write this retry code in **Exponential Backoff**.

---

## Don't Retry Too Much

Retries feel safe — *"just try again"*. But every retry costs **time** and, often, **money**.

### Retries add up

Look at your settings from **SDK Setup**: `timeout=20.0` and `max_retries=2`. That means up to **3 attempts**, each waiting up to 20 seconds:

```text
Worst case: 3 attempts × 20 seconds = 60 seconds
            + waiting time between attempts
```

A student staring at a loading screen for over a minute will give up long before that.

### Retries multiply

If your own code **also** retries the whole call twice on top of the SDK's retries:

```text
2 of your attempts × 3 SDK attempts each = 6 calls
```

That's a **retry storm** — and when many students are affected at once, it hits a struggling service six times harder, making the outage worse.

### Choose settings for the user's wait

Decide the **longest a user should wait**, then set retries to fit. For an interactive request, **about 20–30 seconds** is a sensible upper limit.

Update **`app/ai_client.py`**:

```python
from anthropic import Anthropic

from app.config import ANTHROPIC_API_KEY

client = Anthropic(
    api_key=ANTHROPIC_API_KEY,
    timeout=10.0,      # each attempt: at most 10 seconds
    max_retries=1,     # the SDK tries at most twice for API errors
)
```

```text
Worst case for API errors: 2 attempts × 10 seconds ≈ 20 seconds
```

For **bad answers**, your own code will retry only **once** — and only for `AIOutputError`, never for API errors (the SDK already handled those). That avoids multiplying retries.

### Failures that cost money

| Failure | Charged? |
|---|---|
| Connection error, timeout before a reply | Usually not — no answer was produced |
| 4xx errors | No |
| A reply that failed **your** validation | **Yes** — the model produced tokens |
| A refusal | **Yes** — Anthropic bills for the tokens generated |

This is why retries were included in the cost estimate in **Estimating and Controlling Cost** — and why refusals should never be retried.

---

## When Retries Aren't Enough

Even with good retries, some requests will still fail — the service may be down for minutes. Retries handle **brief** problems. Longer problems need a different plan:

- **Fallback Behaviour** — give a useful answer **without** the AI
- **Graceful Degradation** — keep the **whole service** working when a part is down

---

## Quick Recap

- **Retry temporary failures** — connection errors, timeouts, 429, 5xx and 529
- **Don't retry permanent failures** — 400, 401, 403, 404 and refusals; they fail the same way again
- The **SDK automatically retries** API errors, waiting between attempts and respecting `retry-after`
- The SDK can't see **bad answers** — your code retries those (`invalid_output`, `max_tokens`) **once**
- Retries cost time and sometimes money; they **multiply** if layered — avoid retry storms
- Choose `timeout` and `max_retries` from the **longest a user should wait** — e.g. 10 seconds and 1 retry
- When retries run out, use a **fallback**

> **Interview tip:** If asked when you'd retry an LLM call, separate transient failures — timeouts, 429s, 5xx and overloaded errors — from permanent ones like 400, 401 and refusals. Mention that the SDK already retries transient HTTP errors, so your own code should only retry unusable outputs, once, to avoid multiplying retries — and that timeouts and retry counts should be set from the user's maximum acceptable wait.

---

## Sources

- [Anthropic — Python SDK: retries and timeouts](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)
- [Anthropic — Structured outputs: refusals are billed](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

---

## What Is Next

When you do retry, **how long** should you wait between attempts — and why not just try again immediately? The next topic covers **exponential backoff**.
