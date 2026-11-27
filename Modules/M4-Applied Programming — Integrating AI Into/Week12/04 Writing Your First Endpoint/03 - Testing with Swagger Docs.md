# Testing with Swagger Docs

---

In the last topic, testing one POST request meant typing a long `curl` command — with the right quotes, headers and brackets. One typo, and the command fails before it even reaches your server.

FastAPI gives you something much easier, for free: an **interactive documentation page** where you can see every endpoint, fill in a form, click a button and see the response.

It's called **Swagger UI**, and it's already running at:

```text
http://localhost:8000/docs
```

---

## What Is Swagger UI?

Every FastAPI app automatically produces a **description of itself** — every endpoint, what it accepts and what it returns. This description follows a standard called **OpenAPI**.

**Swagger UI** turns that description into a web page where you can **read** about each endpoint and **try it out**.

Think of it like a **TV remote with labels**. Instead of guessing which button does what, every button is named, and you can press it to see what happens.

You can see the raw description at `http://localhost:8000/openapi.json` — Swagger UI is just a friendly view of it.

---

## Step 1 — Open the Docs

1. Make sure your server is running: `fastapi dev app/main.py`
2. Open **http://localhost:8000/docs**

You'll see a list of your endpoints, colour-coded by method:

```text
GET    /                          Home
GET    /complaints                List Complaints
GET    /complaints/{complaint_id} Get Complaint
POST   /complaints                Create Complaint
```

Below them, under **Schemas**, you'll see your Pydantic models — `ComplaintIn` and `ComplaintOut` — with every field, type and limit. You wrote no documentation; FastAPI built it from your code.

---

## Step 2 — Test a GET Endpoint

1. Click **GET /complaints** to expand it
2. Click **Try it out**
3. In the **priority** box, type `high`
4. Click **Execute**

Scroll down to see three things:

| Section | What it shows |
|---|---|
| **Curl** | The equivalent `curl` command — Swagger wrote it for you |
| **Request URL** | `http://localhost:8000/complaints?priority=high&limit=10` |
| **Server response** | The **status code** (200) and the **response body** — the 2 high-priority complaints |

Now try **GET /complaints/{complaint_id}** with `99` — you should see **404** and `"Complaint not found"`.

---

## Step 3 — Test a POST Endpoint

1. Click **POST /complaints**, then **Try it out**
2. You'll see a **Request body** box, already filled with an example:
   ```json
   {
     "text": "string",
     "location": "string"
   }
   ```
3. Replace it with:
   ```json
   {
     "text": "Projector in Room 101 is not working",
     "location": "Main block"
   }
   ```
4. Click **Execute**
5. Check the response: **201**, with a new `id` and `"status": "received"`

Now edit the body to `{"text": "wifi"}` and click **Execute** again. You'll see **422**, with the error details explaining that `text` is too short.

---

## Step 4 — Make the Docs More Helpful

The default example — `"text": "string"` — isn't very useful. You can add **descriptions** and **realistic examples** so anyone using your API understands it immediately.

### Describe the fields

Update `ComplaintIn` in `app/main.py`:

```python
class ComplaintIn(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True)

    text: str = Field(
        min_length=10,
        max_length=1000,
        description="The student's complaint, in their own words",
        examples=["The hostel Wi-Fi has been down since morning"],
    )
    location: str | None = Field(
        default=None,
        max_length=100,
        description="Where the problem is",
        examples=["Block B, 2nd floor"],
    )
```

### Describe the endpoint

Add a `summary`, a `tags` group and a short explanation:

```python
@app.post(
    "/complaints",
    status_code=201,
    response_model=ComplaintOut,
    summary="Submit a new complaint",
    tags=["Complaints"],
)
def create_complaint(complaint: ComplaintIn):
    """
    Saves a new complaint and returns its ID.

    - **text** must be 10–1,000 characters
    - Duplicate complaints are rejected with **400**
    """
    # ... rest of the function stays the same
```

| Addition | Shows in the docs as |
|---|---|
| `description=` | An explanation under each field |
| `examples=` | A realistic example in the request body box |
| `summary=` | A short title next to the endpoint |
| `tags=["Complaints"]` | Groups related endpoints together |
| The text in `"""triple quotes"""` | A longer explanation when the endpoint is expanded |

### Describe the whole API

Update the line that creates the app:

```python
app = FastAPI(
    title="Complaint Analyser API",
    description="Receives student complaints and analyses them.",
    version="0.1.0",
)
```

Save and refresh `/docs`. The page now explains itself — and the **Try it out** box starts with a realistic complaint instead of `"string"`.

---

## A Simple Test Checklist

Swagger makes it quick to test properly — not just the happy case. Use the four test types from Week 5 for every endpoint:

| Type | POST /complaints example | Expected |
|---|---|---|
| **Happy path** | A normal complaint with a location | **201** |
| **Edge case** | No location; extra spaces around the text | **201**, spaces removed |
| **Boundary** | Exactly 10 characters; exactly 1,000; 1,001 | **201**, **201**, **422** |
| **Bad input** | Missing `text`; only spaces; a number instead of text | **422** |
| **Business rule** | The same complaint twice | **201**, then **400** |

Write down what you sent, what you expected and what you got — a simple version of the test cases from **What Is a Test Case**.

---

## ReDoc: A Second View

FastAPI also creates a second documentation page at:

```text
http://localhost:8000/redoc
```

**ReDoc** is read-only — no "Try it out" button — but it's cleaner to read. It's useful for sharing with someone who needs to **understand** your API rather than test it.

---

## Docs in Real Systems

The docs page is very useful while building. But on a **live** system, it shows everyone exactly how your API works — every endpoint and every field.

For internal or sensitive APIs, teams often **hide** it in production:

```python
app = FastAPI(docs_url=None, redoc_url=None)
```

For now, keep it on — you'll use it constantly over the next two weeks.

---

## Quick Recap

- FastAPI automatically creates interactive documentation at `/docs`, built from your code
- It follows the **OpenAPI** standard; **Swagger UI** is the web page that shows it
- Use **Try it out → Execute** to send requests and see the status code and response
- Add `description`, `examples`, `summary` and `tags` to make the docs clear and realistic
- Test every endpoint with happy-path, edge, boundary, bad-input and business-rule cases
- `/redoc` gives a read-only view; consider hiding docs on live, sensitive systems

> **Interview tip:** If asked how you test a FastAPI endpoint during development, mention the auto-generated Swagger UI at `/docs`, which lets you send real requests and inspect status codes and responses. Add that you test boundaries and invalid input, not just the happy path, and enrich the docs with descriptions and examples so others can use the API correctly.

---

## What Is Next

Your API runs and is easy to test. Soon it will call an AI service, which needs a **secret key**. The next section, **Environment Variables and API Keys**, starts with **using .env files** — so that key never ends up in your code.
