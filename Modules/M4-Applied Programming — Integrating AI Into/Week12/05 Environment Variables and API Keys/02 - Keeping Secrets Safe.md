# Keeping Secrets Safe

---

Moving your API key into a `.env` file is a big step. But a key can still escape in many other ways — often by accident:

- A `print(API_KEY)` left in the code "just to check", which shows up in a screenshot shared in a group chat
- A full `.env` file sent to a friend on WhatsApp to "help them get set up"
- An error message that includes the request details — key and all
- A log file that records every request, including the headers that carry the key

None of these involve hacking. They're everyday mistakes. And the result is the same: someone else can use the key, and **your account pays**.

This topic covers how secrets leak, how to prevent it, and what to do if one leaks anyway.

---

## Why It Matters So Much

An API key is like an **ATM card with the PIN written on it**. Whoever has it can use it — no password, no second check.

| If an AI key leaks… | What can happen |
|---|---|
| Someone runs requests on your account | Charges you didn't expect — sometimes large, sometimes fast |
| Your usage limits are used up | Your own app stops working |
| Requests are made in your name | Misuse may be traced back to your account |

---

## Six Common Ways Secrets Leak

| How it leaks | Example | Prevention |
|---|---|---|
| **1. Hard-coded in the code** | `API_KEY = "sk-ant-..."` | Always use `.env` (last topic) |
| **2. Printed or logged** | `print(API_KEY)` or logging every request header | Never print or log secrets — log only whether they exist |
| **3. Error messages** | A crash message that includes settings or request details | Return general error messages to clients |
| **4. Shared files and screenshots** | Sending `.env` in a chat; a screenshot with the key visible | Share `.env.example`; check screenshots before sharing |
| **5. Inside an app or website** | Putting the key in a mobile app or browser JavaScript | Keep keys **only on the backend** — the reason for having one |
| **6. Uploaded to a code repository** | Pushing `.env` to GitHub | `.gitignore` — covered in **.gitignore and Secrets** |

---

## Prevention in Practice

### Never print or log the secret

If you need to check that a key loaded, show only a **masked** version:

```python
def mask(secret: str | None) -> str:
    if not secret:
        return "missing"
    return secret[:7] + "..." + secret[-4:]


print("AI key:", mask(ANTHROPIC_API_KEY))
# AI key: sk-ant-...x9Qa
```

Enough to recognise **which** key it is — not enough to use it.

### Keep error messages general

You saw this in **GET Endpoint**: error messages go to whoever called your API. Show the **details** only in your own server logs, and send the client something general:

| Server log (private) | Client sees |
|---|---|
| `AI request failed: 401 invalid x-api-key` | `"The service is temporarily unavailable. Please try again."` |

### Keep the key on the server

The AI key must never be inside a mobile app, a website's code, or anything that runs on a user's device. Anything sent to a user's device can be opened and read. That's the main reason AI calls go through a **backend** — as you learned in **Client-Server Model**.

---

## Limit the Damage in Advance

Even careful people make mistakes. So set things up so a leak **can't do much harm**.

| Precaution | How it helps |
|---|---|
| **One key per project** | If one leaks, you replace only that key — other projects keep working |
| **Separate keys for development and live systems** | A key from your laptop never has access to the live system's account |
| **Set a spending limit** | Most AI providers — including Anthropic, through its web console — let you cap how much can be spent. A leaked key can't run up an unlimited bill |
| **Check usage regularly** | A sudden spike in usage is often the first sign of a leak |
| **Give each person their own key** | You can tell who used what, and remove one person's access without affecting others |

The spending limit is the most important one for students. Set it **before** you start, at an amount you'd be comfortable losing.

---

## Protect Your Own Endpoint Too

Your **AI key** is now safe on the server. But your **API** is still open — anyone who finds its address can call `POST /complaints`, and once the AI is connected in Week 13, **every call costs you money**.

Your `max_length` limit already stops huge requests. Real systems add two more protections:

- **A key for your own API** — only approved apps (like your college's app) can call it
- **Rate limiting** — each caller can only send a certain number of requests per minute

You won't build these in this course. But whenever you put an AI-powered API on the internet, ask: ***"Who can call this — and how often?"***

---

## If a Secret Leaks: What to Do

Act **immediately** — leaked keys can be found and used within minutes.

```text
1. REVOKE     Delete or disable the leaked key in the provider's console.
              This is the only step that actually stops misuse.

2. REPLACE    Create a new key. Put it in your .env file.
              Restart the app.

3. CHECK      Look at the provider's usage page. Any requests
              you don't recognise? Note the time and amount.

4. CLEAN UP   Remove the key from wherever it leaked —
              the message, the screenshot, the file.

5. TELL       Tell your instructor or team lead. In a company,
              follow the security incident process.
```

**Step 1 comes first, always.** Deleting the message or file isn't enough — someone may already have copied the key. Only revoking it makes it useless.

**Don't be embarrassed to report it.** Leaks happen to experienced engineers too. A leak reported in five minutes is a small problem. A leak hidden for a week can be a big one.

---

## A Quick Safety Checklist

```text
□ No secrets written directly in the code
□ .env is never shared; .env.example is the template
□ No print() or log line that shows a secret
□ Error messages to clients are general
□ AI keys exist only on the backend
□ One key per project; separate development and live keys
□ A spending limit is set
□ I know how to revoke a key in my provider's console
```

---

## Quick Recap

- A leaked API key lets anyone use your account — and you pay
- Secrets leak through code, prints and logs, error messages, shared files and screenshots, apps and code repositories
- Mask secrets if you must show them; keep client error messages general; keep keys on the backend only
- Limit damage in advance: one key per project, separate development and live keys, a spending limit and regular usage checks
- Protect your own API too — ask who can call it and how often
- If a key leaks: revoke it first, then replace, check usage, clean up and report

> **Interview tip:** If asked what you'd do if an API key leaked, say you'd revoke it immediately — because deleting the message doesn't stop someone who already copied it — then issue a new key, check usage for misuse and report it. Mentioning prevention like spending limits and separate keys per environment shows mature security habits.

---

## What Is Next

Your backend is set up safely. Before connecting it to an AI model, there's an important question to answer first: **should** this task use AI at all — and if so, which model? The next topic covers **AI call as a design decision**.
