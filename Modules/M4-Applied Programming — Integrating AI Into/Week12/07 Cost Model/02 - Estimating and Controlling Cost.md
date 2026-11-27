# Estimating and Controlling Cost

---

Families plan a monthly household budget. They don't just look at what one day costs — they think about the whole month, the festival when spending doubles, the surprise repair, and they keep a little extra aside. And they have habits that stop spending getting out of hand: buying in bulk, switching off lights, setting a limit.

Running an AI system needs the same thinking. In the last topic, you calculated the cost of **one** call. This topic answers the questions a manager will actually ask:

- *"How much will this cost per month?"*
- *"What's the worst case?"*
- *"How do we make sure it doesn't go over budget?"*

---

## Part 1 — Estimating Cost

### The basic formula

```text
Monthly cost = calls per day × cost per call × 30
```

But real systems make **more** calls than you'd first expect. A good estimate adds four things:

| Factor | Why it adds cost | Typical allowance |
|---|---|---|
| **Retries** | When an AI call fails, it's tried again — and the failed attempt may still be charged (Week 13) | +5–10% |
| **Peak days** | Exam results, admission week, the first day of term — traffic can triple | Plan for 2–3× on peak days |
| **Several calls per request** | Some features make more than one AI call for each user request | Count every call |
| **Safety margin** | Longer texts, more users, things nobody predicted | +30–50% |

### Worked example

Extend your `cost.py` idea into a full estimate. Create `estimate.py`:

```python
# Small model prices, US dollars per million tokens (check current prices)
INPUT_PRICE = 0.10
OUTPUT_PRICE = 0.50

# Your assumptions
calls_per_day = 1_000
input_tokens = 400        # instructions + complaint
output_tokens = 60        # the answer
retry_rate = 0.05         # 5% of calls are retried once
peak_multiplier = 3       # busiest days have 3x the normal traffic
safety_margin = 1.5       # 50% extra for things you didn't think of

cost_per_call = (input_tokens * INPUT_PRICE + output_tokens * OUTPUT_PRICE) / 1_000_000
calls_with_retries = calls_per_day * (1 + retry_rate)

normal_day = calls_with_retries * cost_per_call
peak_day = normal_day * peak_multiplier
monthly = normal_day * 30 * safety_margin

print(f"Cost per call:  ${cost_per_call:.6f}")
print(f"Normal day:     ${normal_day:.2f}")
print(f"Peak day:       ${peak_day:.2f}")
print(f"Monthly budget: ${monthly:.2f}")
```

Run `python estimate.py`:

```text
Cost per call:  $0.000070
Normal day:     $0.07
Peak day:       $0.22
Monthly budget: $3.31
```

Now change the prices to the **medium** model ($2.00 input, $10.00 output) and run it again:

```text
Normal day:     $1.47
Peak day:       $4.41
Monthly budget: $66.15
```

Same system, same traffic — **20 times** the budget.

### Write your assumptions down

An estimate is only as good as its assumptions. Always show them next to the number:

```text
ESTIMATE — Complaint Analyser
Model:            small
Calls per day:    1,000 (based on last term's helpdesk emails)
Tokens per call:  ~400 in, ~60 out (measured on 20 test calls)
Retries:          5%
Peak days:        3× normal
Safety margin:    50%
Monthly budget:   ~$3.30
```

If someone disagrees with the number, they can see **which assumption** to question.

---

## Part 2 — Controlling Cost

Estimating tells you what it **should** cost. Controls make sure it **doesn't cost more**.

### The cost levers

Every cost comes from this formula — so every control works on one part of it:

```text
Cost = number of calls × (input tokens × input price + output tokens × output price)
```

| Lever | Control | Where you've seen it |
|---|---|---|
| **Fewer calls** | Use code instead of AI where possible | **AI Call as Design Decision** |
| | Reject bad requests **before** calling the AI | **POST Endpoint with Validation** |
| | Reuse answers for repeated requests | Below |
| **Fewer input tokens** | Limit the size of user text — `max_length` | **Routing and Pydantic Models** |
| | Keep instructions short and clear | Below |
| **Fewer output tokens** | Ask for short answers; set `max_tokens` | **Tokens and Pricing** |
| **Lower prices** | Use the smallest model that does the job | **AI Call as Design Decision** |
| | Use batch processing for work that isn't urgent | Below |

### Keep instructions short

Instructions are sent with **every** call. Cutting them from 800 tokens to 300 cuts **input cost by more than half**. Remove repetition, long explanations and examples you don't need — then **test** that quality didn't drop.

### Reuse answers for repeated requests

If two students send **exactly** the same complaint, there's no need to ask the AI twice. Save the first answer and reuse it. This is called **caching**.

For the Complaint Analyser, your duplicate check (**POST Endpoint with Validation**) already prevents some repeated calls.

AI providers also offer **prompt caching**, which makes the repeated **instructions** part of a prompt much cheaper on later calls. It's worth exploring once your system is running.

### Batch work that isn't urgent

Some tasks don't need an instant answer — like analysing all of last term's complaints overnight. Many providers, including Anthropic, offer a **batch** option that processes many requests together at a **discount** — Anthropic's is **50%** — in return for waiting longer for results.

---

## Part 3 — Limits and Alerts

Even with good controls, something can go wrong — a bug that calls the AI in a loop, a sudden flood of requests, a leaked key. **Limits** cap the damage.

| Limit | What it does |
|---|---|
| **Input size limit** | Stops any single request being huge — your `max_length` |
| **Output limit** | Stops any single answer being huge — `max_tokens` |
| **Spending limit in the provider's console** | Stops **all** spending above a set amount — the last line of defence (**Keeping Secrets Safe**) |
| **Usage alerts** | Warns you **before** the limit is reached — e.g. at 50% and 80% of the monthly budget |

And watch the numbers:

- **Check usage regularly** in the provider's console — daily at first
- **Log tokens and cost for every call** — you'll add this in **SQLite Logging** (Week 13)
- **Compare real cost with your estimate** — if it's very different, find out which assumption was wrong

---

## A Cost Checklist

```text
Before launch
□ Estimate written down, with assumptions
□ Smallest model that passes the tests
□ Short instructions
□ max_length on all user text
□ max_tokens on every AI call
□ Spending limit set in the provider's console
□ Usage alerts set

After launch
□ Check real usage against the estimate
□ Look for repeated requests that could be reused
□ Move non-urgent work to batch processing
```

---

## Quick Recap

- Estimate monthly cost from calls per day, tokens per call and prices — then add retries, peak days and a safety margin
- Always write down your assumptions next to the estimate
- Control cost through fewer calls, fewer input tokens, fewer output tokens and lower prices
- Keep instructions short, reuse repeated answers, and batch non-urgent work
- Set hard limits — input size, `max_tokens` and a spending limit — and alerts before the limit is reached
- Compare real cost with your estimate, and find out why if they differ

> **Interview tip:** If asked how you'd keep an AI feature within budget, describe estimating cost from expected traffic and tokens per call — including retries, peak days and a margin — and then controlling it with the smallest suitable model, short prompts, input and output limits, caching, batching for non-urgent work, and a hard spending limit with alerts.

---

## Sources

- [Anthropic — Claude API pricing (including batch processing discount)](https://platform.claude.com/docs/en/about-claude/pricing)

---

## What Is Next

Your API is built and cost-aware. Before it grows any further, it needs to be saved safely, with a history of every change. The next section, **GitHub and Version Control**, starts with **Git basics**.
