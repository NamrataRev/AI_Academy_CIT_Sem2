# Tokens and Pricing

---

A mobile data plan doesn't charge you per app you open — it charges per **MB** of data used. Watching a long video in HD uses far more than reading a few messages.

AI services work the same way. They don't charge per question — they charge by the **amount of text** going in and coming out. That amount is measured in **tokens**.

To build an AI backend that doesn't surprise you with a bill, you need to understand what tokens are, how they're priced, and how to estimate the cost of a call **before** you make it.

---

## What Is a Token?

A **token** is a small piece of text that an AI model reads or writes. It's not exactly a word or a letter — it's somewhere in between.

```text
"The hostel Wi-Fi isn't working"

Roughly split into tokens:
The | hostel | Wi | - | Fi | isn | 't | working
```

Common words are often one token. Longer or unusual words are split into several pieces. Punctuation and spaces count too.

### Rough rules of thumb for English

| Text | Approximate tokens |
|---|---|
| 1 short word | 1 token |
| 1 sentence (~15 words) | ~20–25 tokens |
| 1 paragraph (~100 words) | ~130–150 tokens |
| A 1,000-character complaint | ~250–350 tokens |

These are **estimates** — the exact count depends on the model and the text.

### Other languages often use more tokens

Text in **Hindi, Tamil and other languages written in non-Latin scripts** usually takes **more tokens** than the same meaning in English. A complaint written in Tamil may cost noticeably more to process than the same complaint in English. If your users write in several languages, test the cost in each.

---

## Input Tokens and Output Tokens

Every AI call has two parts, and they're counted — and priced — separately:

```text
INPUT TOKENS                              OUTPUT TOKENS
Everything you SEND to the model          Everything the model WRITES back

- Your instructions                       - The answer
- Examples                                  (category, priority, summary)
- The user's text
```

| | Who controls it | How to keep it small |
|---|---|---|
| **Input** | You — mostly | Short, clear instructions; a `max_length` on user text |
| **Output** | The model — but you set a limit | Ask for short answers; set `max_tokens` |

Notice that your **instructions** are sent with **every** call. If your instructions are 400 tokens and you get 10,000 complaints, that's 4 million tokens of instructions alone. Long instructions are an invisible, repeated cost.

---

## How Pricing Works

AI providers list prices **per million tokens** (often written **MTok**), with separate prices for input and output.

Here are Anthropic's published prices for its current main models, as of **November 2026**:

| Model | Type | Input (per million tokens) | Output (per million tokens) |
|---|---|---|---|
| **Claude Haiku 5.5** | Small, fast | $0.10 | $0.50 |
| **Claude Sonnet 5.5** | Medium, balanced | $2.00 | $10.00 |
| **Claude Opus 5.5** | Large, most capable | $4.00 | $20.00 |

*Prices are in US dollars and change over time. Always check the provider's official pricing page before estimating costs. (Haiku 5.5's price is higher for very long prompts — over 100,000 tokens.)*

Two things stand out:

**1 — Output costs more than input**
For all three, output tokens cost **5 times** as much as input tokens. Long answers are expensive.

**2 — Model choice changes cost a lot**
The large model's input costs **40 times** as much as the small model's. This is why **AI Call as Design Decision** advised starting with the smallest model that does the job well enough.

---

## Calculating the Cost of One Call

The formula:

```text
Cost = (input tokens × input price  +  output tokens × output price) ÷ 1,000,000
```

### Worked example: one complaint

| Part | Tokens |
|---|---|
| Instructions to the AI | ~300 |
| The student's complaint | ~100 |
| **Total input** | **~400** |
| The AI's answer (category, priority, one-line summary) | **~60** output |

Using the **small** model:

```text
Input:   400 × $0.10 ÷ 1,000,000 = $0.00004
Output:   60 × $0.50 ÷ 1,000,000 = $0.00003
Total per call                    = $0.00007
```

That's a tiny fraction of a rupee. So why care? Because systems make **many** calls.

### Try it in Python

Create `cost.py` in your project folder:

```python
# Prices in US dollars per million tokens (check the provider's pricing page — they change)
PRICES = {
    "small": {"input": 0.10, "output": 0.50},
    "medium": {"input": 2.00, "output": 10.00},
    "large": {"input": 4.00, "output": 20.00},
}


def cost_per_call(model: str, input_tokens: int, output_tokens: int) -> float:
    price = PRICES[model]
    return (input_tokens * price["input"] + output_tokens * price["output"]) / 1_000_000


for model in PRICES:
    one = cost_per_call(model, input_tokens=400, output_tokens=60)
    print(f"{model:<7} one call: ${one:.6f}   1,000 calls: ${one * 1000:.2f}")
```

Run it with `python cost.py`:

```text
small   one call: $0.000070   1,000 calls: $0.07
medium  one call: $0.001400   1,000 calls: $1.40
large   one call: $0.002800   1,000 calls: $2.80
```

The **same task** costs **40 times more** on the large model. At 1,000 complaints a day for a year, that's the difference between about **$26** and about **$1,000**.

Try changing the numbers — make the instructions 1,500 tokens, or the answer 500 tokens — and watch the cost change.

---

## max_tokens: Your Output Limit

Every request to an AI model includes a setting called **`max_tokens`** — the **largest number of output tokens** the model is allowed to write.

```json
{
  "model": "...",
  "max_tokens": 200,
  "messages": [...]
}
```

| `max_tokens` too high | `max_tokens` too low |
|---|---|
| A runaway answer can be long — and expensive | The answer gets **cut off** in the middle |

If the model reaches the limit, it simply **stops** — even mid-sentence — and the response says it stopped because of `max_tokens`. For a JSON answer, being cut off means broken JSON — something you'll learn to detect in **Output Validation** (Week 13).

**Rule of thumb:** set `max_tokens` a little above the longest answer you actually expect. For the Complaint Analyser's short answer (~60 tokens), **200** gives plenty of room without allowing a runaway reply.

---

## The Context Window

Every model also has a **context window** — the **maximum total number of tokens** it can handle in one call, input and output together. Modern models have large context windows — often hundreds of thousands of tokens.

That doesn't mean you should fill it. **Every token in the window is paid for.** A bigger input means a bigger bill, a slower reply and, often, a less focused answer.

---

## How to Find the Real Token Count

Estimates are useful for planning. For real numbers:

1. **Every response tells you.** The AI's reply includes a `usage` section with the exact counts:
   ```json
   "usage": {
     "input_tokens": 412,
     "output_tokens": 58
   }
   ```
   You'll read these in **First AI Endpoint**, and save them in **SQLite Logging** (Week 13).

2. **Count before sending.** Anthropic provides a **token counting** feature that tells you how many input tokens a request will use, without running it.

---

## Quick Recap

- AI services charge by **tokens** — small pieces of text, roughly ¾ of an English word on average
- Non-Latin scripts like Hindi and Tamil usually use more tokens for the same meaning
- **Input** (instructions + user text) and **output** (the answer) are priced separately; output usually costs more
- Instructions are sent with every call — long instructions are a repeated, hidden cost
- Cost = (input × input price + output × output price) ÷ 1,000,000
- Model choice can change cost by 40 times or more for the same task
- Always set **`max_tokens`** — high enough not to cut off answers, low enough to stop runaway ones
- Use the `usage` section of each response for exact counts

> **Interview tip:** If asked how LLM pricing works, explain that providers charge per token, with separate — usually higher — prices for output, and that instructions are resent with every call. Then show you can estimate: tokens per call × calls per day × price per token, and mention that choosing a smaller model and setting `max_tokens` are the two quickest cost controls.

---

## Sources

- [Anthropic — Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)

---

## What Is Next

You can calculate the cost of one call. The next topic scales it up: **estimating and controlling cost** for a whole system — and the simple habits that keep a bill under control.
