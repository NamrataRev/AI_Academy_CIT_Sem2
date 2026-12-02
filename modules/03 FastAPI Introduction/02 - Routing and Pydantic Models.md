# Routing and Pydantic Models

---

A large shopping mall has dozens of shops. When you arrive, a **directory board** tells you where to go: shoes on floor 1, food court on floor 3, cinema on floor 4. Without it, everyone would wander around lost.

A backend needs the same thing. When a request arrives, the server has to decide **which piece of code** should handle it. That's called **routing**.

And once the request reaches the right place, the server needs to check the **data** that came with it — is it complete, the right type, a sensible size? In FastAPI, that's the job of **Pydantic models**.

This topic covers both.

---

## Part 1 — Routing

A **route** connects three things:

```text
METHOD  +  PATH          →  FUNCTION
GET        /health       →  health()
GET        /categories   →  list_categories()
POST       /analyse      →  analyse()
```

When a request arrives, FastAPI looks at its **method** and **path**, finds the matching route, and runs that function.

### Writing a route

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

| Part | Meaning |
|---|---|
| `@app.get` | Handle **GET** requests… |
| `("/health")` | …sent to the path `/health` |
| `def health():` | …by running this function |
| `return {...}` | Send this back as JSON |

The line starting with `@` is called a **decorator**. Think of it as a **label** stuck on the function, saying when it should run.

For other methods, use `@app.post`, `@app.put` or `@app.delete`.

### Try it

Add these routes to `app/main.py`, below the `home()` function:

```python
@app.get("/health")
def health():
    return {"status": "ok"}


@app.get("/categories")
def list_categories():
    return {"categories": ["wifi", "fees", "hostel", "classroom", "other"]}
```

Save the file. The server restarts automatically. Visit:

- `http://localhost:8000/health`
- `http://localhost:8000/categories`
- `http://localhost:8000/nothing` → returns **404 Not Found**, because no route matches

A `/health` route is common in real systems. Monitoring tools call it every minute to check the server is still alive.

---

## Sending Information in the URL

Sometimes a GET request needs extra information — *which* category, *how many* results. There are two ways to put it in the URL.

### Path parameters — part of the path

Used to say **which one** you want:

```python
@app.get("/categories/{name}")
def get_category(name: str):
    return {"category": name}
```

Visit `http://localhost:8000/categories/wifi` → `{"category": "wifi"}`

The `{name}` in the path is a placeholder. Whatever is in that position of the URL is passed to the function as `name`.

### Query parameters — after a `?`

Used for **options and filters**:

```python
@app.get("/complaints")
def list_complaints(priority: str = "all", limit: int = 10):
    return {"priority": priority, "limit": limit}
```

| Visit | Result |
|---|---|
| `/complaints` | `{"priority": "all", "limit": 10}` — the defaults |
| `/complaints?priority=high&limit=5` | `{"priority": "high", "limit": 5}` |
| `/complaints?limit=five` | **422** — "five" isn't a whole number |

Any function input that **isn't** in the path becomes a query parameter. `= "all"` and `= 10` are **default values**, used when the client doesn't send them.

### Notice the 422

You wrote `limit: int`. That **type hint** tells FastAPI that `limit` must be a whole number. When a client sends "five", FastAPI rejects it automatically with **422 Unprocessable Content** — you didn't write any checking code.

That automatic checking is the idea behind Pydantic.

---

## Part 2 — Pydantic Models

For **POST** requests, the client sends data in the **body**, as JSON. Before using it, the backend must check it:

- Are all the required fields there?
- Is each one the right type?
- Is it a sensible size?

**Pydantic** is a library that does this checking for you. You describe what the data **should** look like, and Pydantic checks every request against that description.

Think of an **exam application form**. It says exactly what to fill in: name (text), date of birth (a date), year of study (1 to 4), photo (required). If something is missing or wrong, the form is sent back. A Pydantic model is that form, for your API.

### Defining a model

```python
from pydantic import BaseModel, Field


class Complaint(BaseModel):
    text: str = Field(min_length=10, max_length=1000)
    student_year: int = Field(ge=1, le=4)
    hostel: bool = False
```

| Line | Meaning |
|---|---|
| `class Complaint(BaseModel):` | Defines the shape of a complaint |
| `text: str` | `text` must be text |
| `Field(min_length=10, max_length=1000)` | …at least 10 and at most 1,000 characters |
| `student_year: int` | `student_year` must be a whole number |
| `Field(ge=1, le=4)` | …**g**reater than or **e**qual to 1, **l**ess than or **e**qual to 4 |
| `hostel: bool = False` | Yes/no; optional, `False` if not sent |

### Why the size limit matters

`max_length=1000` is a small line with a big job.

The text in a complaint will be **sent to an AI model**, and AI services charge by the amount of text. Without a limit, someone could paste an entire book into your API — and **your** account pays for the AI to read it. Every request.

**Rule:** any text that will reach an AI model should always have a `max_length`. You'll see how text size turns into cost in **Tokens and Pricing**.

---

## See Pydantic Check Data

You can try a model on its own, without running a server. Create a file called `try_model.py` in the project folder:

```python
from pydantic import BaseModel, Field, ValidationError


class Complaint(BaseModel):
    text: str = Field(min_length=10, max_length=1000)
    student_year: int = Field(ge=1, le=4)
    hostel: bool = False


# 1. Good data
c = Complaint(text="The hostel Wi-Fi has been down since morning", student_year=2)
print(c.text, c.student_year, c.hostel)

# 2. Bad data
try:
    Complaint(text="wifi", student_year=7)
except ValidationError as e:
    print(e)
```

Run it:

```bash
python try_model.py
```

**Output (shortened):**

```text
The hostel Wi-Fi has been down since morning 2 False

2 validation errors for Complaint
text
  String should have at least 10 characters
student_year
  Input should be less than or equal to 4
```

The first complaint passes. The second is rejected — and the error says **exactly** which fields were wrong and why.

### Pydantic is helpful, not just strict

If a client sends `"student_year": "2"` — the number as **text** — Pydantic converts it to the number `2`, because the meaning is clear. But `"student_year": "second"` is rejected, because it can't be turned into a number.

---

## How Routes and Models Work Together

In the next section, you'll connect them: a **POST** route that accepts a `Complaint`. FastAPI will check every request against the model **before your function even runs** — and return a **422** automatically if anything is wrong.

```text
Request arrives
      ↓
Route found (method + path)      → no match? 404
      ↓
Body checked against the model   → doesn't fit? 422
      ↓
Your function runs, with clean, checked data
```

Your function never has to deal with missing fields or wrong types. That's one of the main reasons FastAPI is popular.

---

## Quick Recap

- **Routing** connects a method and a path to a function, using decorators like `@app.get("/health")`
- **Path parameters** (`/categories/{name}`) say which item; **query parameters** (`?limit=5`) give options
- Type hints like `limit: int` are checked automatically — a wrong type returns **422**
- A **Pydantic model** describes what request data should look like: fields, types and limits
- `Field()` adds rules like `min_length`, `max_length`, `ge` and `le`
- Always set a `max_length` on text that will be sent to an AI — it protects your costs
- FastAPI checks requests against your model before your function runs

> **Interview tip:** If asked how FastAPI validates input, explain that Pydantic models define the expected fields, types and limits, and FastAPI checks every request against them automatically, returning a 422 with details if anything is wrong. Mentioning a `max_length` on text sent to an AI model — to control cost — shows practical thinking.

---

## What Is Next

You have routes and a model. The next section, **Writing Your First Endpoint**, puts them to work — starting with a proper **GET endpoint**.
