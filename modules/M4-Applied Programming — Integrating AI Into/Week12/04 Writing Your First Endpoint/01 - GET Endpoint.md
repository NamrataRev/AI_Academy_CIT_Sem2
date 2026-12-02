# GET Endpoint

---

An **endpoint** is one specific URL on your server that clients can call — like one counter in a bank, where each counter does one job: deposits at one, passbook updates at another.

A **GET endpoint** is a counter that **gives you information**. It doesn't change anything; it just looks something up and hands it back. Every time you open a profile page, a product list or your order history in an app, a GET endpoint is answering.

In this topic, you'll build two GET endpoints for the Complaint Analyser API:

| Endpoint | Returns |
|---|---|
| `GET /complaints` | A list of complaints — with optional filters |
| `GET /complaints/{id}` | One complaint, by its ID |

You'll also learn how to return a proper **error** when something isn't found.

---

## Step 1 — Add Some Sample Data

There's no database yet — that comes in Week 13. For now, store a few sample complaints in a Python **list**.

Replace everything in `app/main.py` with:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Complaint Analyser API")

# Sample data — stored in memory for now
COMPLAINTS = [
    {"id": 1, "text": "Hostel Wi-Fi down since morning", "category": "wifi", "priority": "high"},
    {"id": 2, "text": "Fee portal shows payment failed but money was deducted", "category": "fees", "priority": "high"},
    {"id": 3, "text": "Fan not working in Room 204", "category": "classroom", "priority": "low"},
    {"id": 4, "text": "Water leaking in Block B bathroom", "category": "hostel", "priority": "medium"},
]


@app.get("/")
def home():
    return {"message": "Complaint Analyser API is running"}
```

- `COMPLAINTS` is a list of **dictionaries** — each one is like a row in a table
- Writing the name in CAPITALS is a Python habit for data that's set once and not meant to change

**Note:** data in a Python list is lost whenever the server restarts. That's fine for learning; you'll save data properly in **SQLite Logging**.

---

## Step 2 — List All Complaints

Add this below the `home()` function:

```python
@app.get("/complaints")
def list_complaints(priority: str | None = None, limit: int = 10):
    results = COMPLAINTS
    if priority is not None:
        results = [c for c in results if c["priority"] == priority]
    return {"count": len(results[:limit]), "complaints": results[:limit]}
```

| Line | What it does |
|---|---|
| `priority: str \| None = None` | An **optional** filter — either text, or nothing (`None`) if not sent |
| `limit: int = 10` | Return at most 10, unless the client asks for a different number |
| `if priority is not None:` | Only filter if the client actually sent a priority |
| `[c for c in results if ...]` | Keep only complaints whose priority matches |
| `results[:limit]` | Take the first `limit` items |
| `return {"count": ..., "complaints": ...}` | Send back the number found and the list |

### Why return `count` as well as the list?

Wrapping the list in an object with a `count` makes the response easy to read — and easy to extend later. You could add a `"page"` or `"total"` field without breaking any client that already uses `"complaints"`.

### Check it works

Save the file, then visit:

| URL | Result |
|---|---|
| `localhost:8000/complaints` | All 4 complaints |
| `localhost:8000/complaints?priority=high` | The 2 high-priority complaints |
| `localhost:8000/complaints?limit=1` | Only the first complaint |

---

## Step 3 — Get One Complaint by ID

Add this below `list_complaints()`:

```python
@app.get("/complaints/{complaint_id}")
def get_complaint(complaint_id: int):
    for complaint in COMPLAINTS:
        if complaint["id"] == complaint_id:
            return complaint
    raise HTTPException(status_code=404, detail="Complaint not found")
```

| Line | What it does |
|---|---|
| `"/complaints/{complaint_id}"` | A **path parameter** — the ID is part of the URL |
| `complaint_id: int` | The ID must be a whole number |
| `for complaint in COMPLAINTS:` | Look through each complaint… |
| `if complaint["id"] == complaint_id:` | …and if the ID matches… |
| `return complaint` | …send it back, with status **200** |
| `raise HTTPException(...)` | If the loop finishes without a match, send a **404** error |

### Check it works

| URL | Status | Response |
|---|---|---|
| `localhost:8000/complaints/3` | **200** | The fan complaint |
| `localhost:8000/complaints/99` | **404** | `{"detail": "Complaint not found"}` |
| `localhost:8000/complaints/abc` | **422** | "abc" isn't a whole number |

---

## Returning Errors Properly

Look at the `404` again. Without `raise HTTPException`, the function would reach the end and return nothing — the client would get a **200 OK** with an empty response. The client would think it **worked**.

That's misleading. A client should always be able to tell, from the status code alone, what happened.

```python
raise HTTPException(status_code=404, detail="Complaint not found")
```

- `raise` **stops** the function immediately
- `status_code` sets the HTTP status
- `detail` is a short, clear message for the client

### Which error code to use

| Situation | Code | Example `detail` |
|---|---|---|
| The thing doesn't exist | **404** | "Complaint not found" |
| The request doesn't make sense | **400** | "Priority must be high, medium or low" |
| Not logged in, or wrong key | **401** | "Missing or invalid API key" |
| Not allowed | **403** | "Only staff can view all complaints" |

### Keep error messages safe

Error messages are seen by **whoever called your API**. Never put private details in them:

| Unsafe | Safe |
|---|---|
| "Database error at table complaints, password=admin123" | "Something went wrong. Please try again." |
| "Complaint 99 belongs to student 21CS042" | "Complaint not found" |

---

## The Complete File

Your `app/main.py` should now look like this:

```python
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Complaint Analyser API")

# Sample data — stored in memory for now
COMPLAINTS = [
    {"id": 1, "text": "Hostel Wi-Fi down since morning", "category": "wifi", "priority": "high"},
    {"id": 2, "text": "Fee portal shows payment failed but money was deducted", "category": "fees", "priority": "high"},
    {"id": 3, "text": "Fan not working in Room 204", "category": "classroom", "priority": "low"},
    {"id": 4, "text": "Water leaking in Block B bathroom", "category": "hostel", "priority": "medium"},
]


@app.get("/")
def home():
    return {"message": "Complaint Analyser API is running"}


@app.get("/complaints")
def list_complaints(priority: str | None = None, limit: int = 10):
    results = COMPLAINTS
    if priority is not None:
        results = [c for c in results if c["priority"] == priority]
    return {"count": len(results[:limit]), "complaints": results[:limit]}


@app.get("/complaints/{complaint_id}")
def get_complaint(complaint_id: int):
    for complaint in COMPLAINTS:
        if complaint["id"] == complaint_id:
            return complaint
    raise HTTPException(status_code=404, detail="Complaint not found")
```

---

## Good Habits for GET Endpoints

| Habit | Why |
|---|---|
| **GET never changes data** | Browsers, caches and tools may repeat GET requests freely |
| **Use plural nouns for paths** — `/complaints`, not `/getComplaints` | The method already says the action; the path names the thing |
| **Return a clear status code** — 200, 404, 422 | The client knows what happened without reading the message |
| **Set a sensible default `limit`** | Stops a client accidentally asking for thousands of records |

---

## Quick Recap

- An **endpoint** is one URL that does one job; a **GET endpoint** returns information without changing anything
- Use query parameters for optional filters, like `?priority=high`, and set sensible defaults
- Use a path parameter, like `/complaints/{complaint_id}`, to fetch one item
- Use `raise HTTPException(status_code=..., detail=...)` to return a proper error
- Never return 200 when something failed, and never put private details in error messages
- Data in a Python list is lost on restart — a database comes later

> **Interview tip:** If asked how you'd design a GET endpoint, mention plural resource paths, query parameters for filters with a sensible default limit, a path parameter for fetching one item, and correct status codes — especially returning 404 with a safe, clear message rather than an empty 200.

---

## What Is Next

GET endpoints read data. To **send** a complaint for analysis, you need a **POST** endpoint — and it needs to check the incoming data carefully. The next topic covers **POST endpoint with validation**.
