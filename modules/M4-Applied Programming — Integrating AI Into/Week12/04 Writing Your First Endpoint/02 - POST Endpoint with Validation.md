# POST Endpoint with Validation

---

Think about a college admission form submitted online. Before it's accepted, the system checks it: Is the name filled in? Is the phone number 10 digits? Are the marks between 0 and 100? Has this person already applied? Only when everything passes does it say **"Application received"**.

A **POST endpoint** is the backend version of that form. It **receives data** from a client — and before doing anything with it, it must **check** it carefully. Bad data that gets in can break the system, mislead the AI, or cost money.

In this topic, you'll build `POST /complaints`, which accepts a new complaint, checks it, saves it, and replies with its ID.

---

## The Plan

```text
Client sends:    {"text": "Fee portal shows payment failed", "location": "Admin block"}

Server checks:   ✓ text present, 10–1,000 characters
                 ✓ location optional, up to 100 characters
                 ✓ not already submitted

Server replies:  201 Created
                 {"id": 2, "text": "...", "location": "Admin block", "status": "received"}
```

In Week 13, this is where the AI will analyse the complaint. For now, the endpoint just stores it.

---

## Step 1 — Describe the Incoming Data

At the top of `app/main.py`, update the imports:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, ConfigDict, Field
```

Then, below the `COMPLAINTS` list, add a model for the **incoming** complaint:

```python
class ComplaintIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    text: str = Field(min_length=10, max_length=1000)
    location: str | None = Field(default=None, max_length=100)
```

| Line | What it does |
|---|---|
| `class ComplaintIn(BaseModel)` | Describes what a client **sends in** |
| `str_strip_whitespace=True` | Removes spaces at the start and end of text **before** checking it |
| `text: str = Field(min_length=10, max_length=1000)` | Required; 10 to 1,000 characters |
| `location: str \| None = Field(default=None, max_length=100)` | Optional; up to 100 characters |

### Why strip spaces?

Without it, a client could send ten spaces — `"          "` — and pass the 10-character minimum with **no real content**. Stripping first means spaces don't count.

### Why `max_length` on every text field?

As you saw in **Routing and Pydantic Models**: this text will be sent to an AI model, and AI charges by the amount of text. A size limit is your first line of cost control. It applies to **every** text field — `location` too.

---

## Step 2 — Describe the Outgoing Data

Add a second model for what the server **sends back**:

```python
class ComplaintOut(BaseModel):
    id: int
    text: str
    location: str | None
    status: str
```

Why a separate model for the response? Because the server may store **more** than the client should see — internal notes, staff names, later the AI's raw output. A response model makes sure **only these four fields** are ever sent back, even if the stored record contains more.

```text
ComplaintIn   →  what the client is ALLOWED to send
ComplaintOut  →  what the client is ALLOWED to see
```

---

## Step 3 — Write the Endpoint

Add this below your GET endpoints:

```python
@app.post("/complaints", status_code=201, response_model=ComplaintOut)
def create_complaint(complaint: ComplaintIn):
    for existing in COMPLAINTS:
        if existing["text"].lower() == complaint.text.lower():
            raise HTTPException(status_code=400, detail="This complaint has already been submitted")

    new_complaint = {
        "id": len(COMPLAINTS) + 1,
        "text": complaint.text,
        "location": complaint.location,
        "status": "received",
    }
    COMPLAINTS.append(new_complaint)
    return new_complaint
```

| Part | What it does |
|---|---|
| `@app.post("/complaints", ...)` | Handles **POST** requests to `/complaints` |
| `status_code=201` | Replies **201 Created** on success, instead of the default 200 |
| `response_model=ComplaintOut` | Sends back only the fields in `ComplaintOut` |
| `complaint: ComplaintIn` | FastAPI reads the request **body** and checks it against `ComplaintIn` |
| The `for` loop | A **business rule**: reject a complaint that's already been submitted |
| `raise HTTPException(status_code=400, ...)` | Send a clear error if the rule fails |
| `new_complaint = {...}` | Build the new record, with the next ID |
| `COMPLAINTS.append(...)` | Save it to the list |
| `return new_complaint` | Send it back — filtered through `ComplaintOut` |

---

## Two Layers of Validation

This endpoint checks data in **two different places**:

| Layer | Checked by | What it checks | Error |
|---|---|---|---|
| **1 — Format** | Pydantic, automatically | Required fields, types, lengths | **422** |
| **2 — Business rules** | Your code | Rules about meaning — like "not a duplicate" | **400** (or another code you choose) |

```text
Request arrives
      ↓
Layer 1: Pydantic — does the data have the right shape?     ✗ → 422
      ↓
Layer 2: your code — does it make sense for this system?    ✗ → 400
      ↓
Save and reply                                              ✓ → 201
```

Pydantic handles the **shape** of the data. Only your code knows the **rules** of your system.

---

## Step 4 — Check It Works

You'll test this properly in Swagger in the next topic. For a quick check, open a **new** terminal (keep the server running), activate the environment, and send a request with `curl`:

**Mac/Linux:**
```bash
curl -X POST http://localhost:8000/complaints \
  -H "Content-Type: application/json" \
  -d '{"text": "Fee portal shows payment failed", "location": "Admin block"}'
```

**Windows (PowerShell):**
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8000/complaints `
  -ContentType "application/json" `
  -Body '{"text": "Fee portal shows payment failed", "location": "Admin block"}'
```

- `-X POST` / `-Method Post` — send a **POST** request
- `Content-Type: application/json` — tell the server the body is JSON
- `-d` / `-Body` — the JSON data being sent

### What should happen

| You send | Status | Why |
|---|---|---|
| `{"text": "Fee portal shows payment failed", "location": "Admin block"}` | **201** | Valid — saved with a new ID |
| `{"text": "wifi"}` | **422** | Shorter than 10 characters |
| `{"text": "          "}` | **422** | Only spaces — stripped to nothing |
| `{"location": "Block B"}` | **422** | `text` is missing |
| A 1,500-character text | **422** | Longer than 1,000 characters |
| `{"text": "Hostel Wi-Fi down since morning"}` | **400** | Already submitted |
| `{"text": "  Projector in Room 101 is not working  "}` | **201** | Saved — with the extra spaces removed |

Then visit `localhost:8000/complaints` in your browser — your new complaints appear in the list.

---

## Reading a 422 Error

When Pydantic rejects a request, FastAPI sends back details like this:

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "text"],
      "msg": "String should have at least 10 characters",
      "input": "wifi"
    }
  ]
}
```

| Key | Meaning |
|---|---|
| `loc` | **Where** the problem is — in the body, in the field `text` |
| `msg` | **What** is wrong, in plain words |
| `input` | The value that was sent |

A frontend app can use `loc` and `msg` to show a helpful message next to the right box on a form.

---

## Quick Recap

- A **POST endpoint** receives data from a client — always check it before using it
- Use one Pydantic model for **incoming** data and another for **outgoing** data
- `str_strip_whitespace=True` stops blank text from passing a length check
- Put a `max_length` on every text field — it protects against huge, costly inputs
- Validation has two layers: **format** (Pydantic, 422) and **business rules** (your code, usually 400)
- Return **201 Created** when something new is created
- `response_model` makes sure clients only see the fields they're allowed to see

> **Interview tip:** If asked how you'd validate input in an API, describe two layers: schema validation with Pydantic — types, required fields and length limits, returning 422 — and business-rule checks in your own code, like rejecting duplicates with a clear 400. Mentioning a separate response model to avoid leaking internal fields shows good security habits.

---

## What Is Next

Typing `curl` commands gets tiring. FastAPI gives you a free, built-in test page for every endpoint. The next topic covers **testing with Swagger docs**.
