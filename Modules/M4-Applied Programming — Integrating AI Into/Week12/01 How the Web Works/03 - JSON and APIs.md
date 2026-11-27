# JSON and APIs

---

When a weather app asks a server for today's weather, the server could reply in a sentence: *"It's 32 degrees and sunny in Chennai."*

That's easy for a person to read — but hard for a program. Where exactly is the temperature? Is "32" a number or part of a sentence? What if the next reply is worded differently?

So instead, servers reply in a **structured format** that any program can read reliably:

```json
{
  "city": "Chennai",
  "temperature": 32,
  "condition": "sunny"
}
```

This format is called **JSON**. It's the standard way programs exchange data over the web — and the way you'll send data to, and receive data from, AI models.

---

## What Is JSON?

**JSON** (JavaScript Object Notation) is a simple text format for storing and sending data as **labelled values**.

Think of a **form** you fill in: each box has a **label** (Course, Year, City) and a **value** you write in it. JSON is the same idea, written as text:

```json
{
  "course": "B.Sc Computer Science",
  "year": 1,
  "city": "Madurai"
}
```

Each line is a **key** (the label) and a **value**, joined by a colon. Despite its name, JSON is used by almost every programming language — including Python.

---

## The Building Blocks

JSON has only a few types of value:

| Type | Example | Notes |
|---|---|---|
| **String** (text) | `"Chennai"` | Always in **double** quotes |
| **Number** | `32`, `4.5` | No quotes |
| **True / false** | `true`, `false` | Lower case, no quotes |
| **Empty** | `null` | Means "no value" |
| **Object** | `{"city": "Chennai", "temperature": 32}` | A group of key-value pairs, in curly brackets `{ }` |
| **Array** (list) | `["Chennai", "Madurai", "Coimbatore"]` | An ordered list, in square brackets `[ ]` |

Objects and arrays can go **inside each other**, to describe more complex data:

```json
{
  "order_id": 10425,
  "customer_id": "C-2041",
  "paid": true,
  "items": [
    {"name": "Masala Dosa", "quantity": 2, "price": 80},
    {"name": "Filter Coffee", "quantity": 1, "price": 30}
  ],
  "delivery_note": null
}
```

This one block describes a full food order: who ordered, whether it's paid, a **list** of items, and a note that's empty.

---

## Common JSON Mistakes

JSON is strict. One small mistake, and a program can't read it at all.

| Mistake | Wrong | Right |
|---|---|---|
| Single quotes | `{'city': 'Chennai'}` | `{"city": "Chennai"}` |
| Comma after the last item | `{"a": 1, "b": 2,}` | `{"a": 1, "b": 2}` |
| Missing quotes around a key | `{city: "Chennai"}` | `{"city": "Chennai"}` |
| Number written as text | `{"temperature": "32"}` | `{"temperature": 32}` |
| Comments | `{"a": 1 // note}` | JSON doesn't allow comments |

The fourth one isn't technically invalid — but `"32"` is **text**, not a number. Remember **wrong types** from Week 8: it can quietly break calculations.

These mistakes matter for AI. In Week 13, you'll ask AI models to **reply in JSON** — and sometimes they make exactly these mistakes. You'll learn how to catch and handle them in **Output Validation**.

---

## JSON in Python

Python has a built-in library for JSON. A JSON object becomes a Python **dictionary**:

```python
import json

# JSON text → Python dictionary
text = '{"city": "Chennai", "temperature": 32, "condition": "sunny"}'
data = json.loads(text)
print(data["temperature"])      # 32

# Python dictionary → JSON text
order = {"customer_id": "C-2041", "paid": True, "items": 3}
print(json.dumps(order))        # {"customer_id": "C-2041", "paid": true, "items": 3}
```

| Function | Does |
|---|---|
| `json.loads(text)` | Reads JSON text into Python (**load s**tring) |
| `json.dumps(data)` | Turns Python data into JSON text (**dump s**tring) |

Notice that Python's `True` becomes JSON's `true`. The `json` library handles these small differences for you.

---

## What Is an API?

An **API** (Application Programming Interface) is a set of rules for how one program can ask another program for something.

Go back to the **restaurant** from **Client-Server Model**. The **menu** is like an API. It tells you:

- what you **can** order
- what **information** to give (size, spice level)
- what you'll **get back**

You don't need to know how the kitchen works. You just follow the menu.

A web API works the same way. It's a list of **endpoints** — specific URLs you can send requests to — each with a clear rule for what to send and what you'll get back:

| Endpoint | Method | Send | Get back |
|---|---|---|---|
| `/weather?city=Chennai` | GET | City name in the URL | Weather as JSON |
| `/orders` | POST | Order details as JSON in the body | Order ID and status |
| `/orders/10425` | GET | Order ID in the URL | That order's details |

This is the pattern for almost every API you'll ever use: **a method, an endpoint, JSON in, JSON out**.

---

## AI Services Are APIs Too

When your backend uses an AI model, it calls the AI provider's **API** — sending JSON and getting JSON back. Simplified, a request looks like this:

```json
{
  "model": "model-name",
  "max_tokens": 300,
  "messages": [
    {"role": "user", "content": "Summarise this complaint in one line: ..."}
  ]
}
```

And the reply contains the AI's answer, plus extra details — like how many **tokens** were used, which affects cost. You'll set this up for real in **Connecting Anthropic API to FastAPI** (Week 13).

---

## Try It Yourself

1. Open this address in your browser: `https://api.github.com/users/octocat`
2. You'll see **JSON** — information about a sample GitHub user
3. Find the keys: `"login"`, `"name"`, `"public_repos"`
4. Many browsers show a **Raw / Pretty** option — try both views

You just used a real API — with a **GET** request, to an **endpoint**, and received **JSON** back.

---

## Quick Recap

- **JSON** is a text format for data as labelled key-value pairs — easy for programs to read
- Values can be strings, numbers, true/false, null, objects `{ }` and arrays `[ ]`, and can be nested
- JSON is strict: double quotes only, no trailing commas, no comments
- In Python, `json.loads()` reads JSON and `json.dumps()` writes it; JSON objects become dictionaries
- An **API** is a set of rules for how programs request things from each other — like a menu
- APIs are made of **endpoints**: a method, a URL, JSON in, JSON out
- AI providers are APIs too — your backend sends them JSON and receives JSON back

> **Interview tip:** If asked what an API is, describe it as a contract between programs — like a restaurant menu that defines what you can ask for, what to provide and what you'll get back — and mention that most web APIs exchange JSON over HTTP. Adding that AI models are used through APIs too shows you see how the pieces connect.

---

## What Is Next

You now know how clients and servers talk. The next topic looks at the server side properly: **what a backend is**, and what it does in an AI system.
