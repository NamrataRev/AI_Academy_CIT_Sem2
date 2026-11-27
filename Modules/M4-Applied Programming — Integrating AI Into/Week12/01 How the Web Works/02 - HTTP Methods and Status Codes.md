# HTTP Methods and Status Codes

---

When a client sends a request, the server needs to know two things straight away: **what** the client wants to do, and — when it replies — the client needs to know whether it **worked**.

Clients and servers on the web agree on a shared set of rules for this, called **HTTP** (HyperText Transfer Protocol). Two parts of HTTP matter most when you build a backend:

- **Methods** — what the client wants to do
- **Status codes** — whether it worked

---

## HTTP Methods: What Do You Want to Do?

Every request starts with a **method** — a single word that says what kind of action the client wants.

Think of the things you can do with your contacts on your phone: **view** a contact, **add** a new one, **edit** one, or **delete** one. HTTP methods map neatly onto those four actions:

| Method | Meaning | Contacts example | Shopping app example |
|---|---|---|---|
| **GET** | Read or fetch something | View a contact | Show the product list |
| **POST** | Create something new, or send data to be processed | Add a new contact | Place an order |
| **PUT** | Replace or update something | Edit a contact | Change your delivery address |
| **DELETE** | Remove something | Delete a contact | Cancel an item in your cart |

You'll mostly use **GET** and **POST** in Weeks 12 and 13.

### GET vs POST

| | GET | POST |
|---|---|---|
| **Used for** | Asking for information | Sending information |
| **Changes anything on the server?** | No — just reads | Usually — creates or processes something |
| **Where the data goes** | In the URL: `/products?category=shoes` | In the **body** of the request — hidden from the URL |
| **Example** | Search results, a profile page | A login form, a payment, a question to an AI |

Sending text to an AI and asking it to analyse it is a **POST** — you're sending data to be processed.

**Rule of thumb:** never send passwords or private information in a GET URL. URLs are saved in browser history and server logs.

---

## What a Request Looks Like

A request has three main parts:

```text
POST /analyse                              ← method and path
Content-Type: application/json             ← headers (extra information)

{"text": "The hostel Wi-Fi has been down since morning"}
                                           ← body (the data being sent)
```

| Part | What it holds |
|---|---|
| **Method and path** | What to do, and where |
| **Headers** | Extra details — the type of data, login information, and so on |
| **Body** | The actual data being sent (POST and PUT only) |

---

## Status Codes: Did It Work?

Every response comes back with a **status code** — a three-digit number that says what happened.

You've almost certainly seen one: **404 — Page Not Found**.

The **first digit** tells you the type of result:

| Starts with | Meaning | Simple way to remember |
|---|---|---|
| **2xx** | Success | ✅ It worked |
| **3xx** | Redirect | ➡️ Look somewhere else |
| **4xx** | Client error | 🙋 **You** (the client) made a mistake |
| **5xx** | Server error | 🖥️ **The server** had a problem |

The difference between 4xx and 5xx matters a lot. A **4xx** means the request was wrong — sending it again won't help. A **5xx** means the server had a problem — trying again later might work.

---

## The Status Codes You'll Meet Most

| Code | Name | Meaning | Example |
|---|---|---|---|
| **200** | OK | It worked | A product page loads |
| **201** | Created | Something new was created | A new account is made |
| **400** | Bad Request | The request didn't make sense | A form was sent with a missing field |
| **401** | Unauthorized | You're not logged in, or your key is wrong | A wrong or missing API key |
| **403** | Forbidden | You're logged in, but not allowed to do this | A student trying to open the admin page |
| **404** | Not Found | That thing doesn't exist | A broken link |
| **422** | Unprocessable Content | The data's format is wrong | Age sent as "twenty" instead of 20 |
| **429** | Too Many Requests | You're sending too many requests too fast | Hitting a service's limit |
| **500** | Internal Server Error | Something broke on the server | A bug in the server's code |
| **503** | Service Unavailable | The server is overloaded or down for a while | A busy service during a sale |

You'll see **422** often in FastAPI — it's what FastAPI returns automatically when the data sent doesn't match what it expected.

When your backend calls an AI service, you'll see these codes come back **from the AI service** too. A **401** means your API key is wrong. A **429** means you've sent too many requests. A **5xx** means the AI service is having trouble. In Week 13, you'll learn which of these are worth **retrying**.

---

## Try It Yourself

### See a status code in your browser

1. Open **Developer Tools** (**F12**) → **Network** tab
2. Visit any website and refresh
3. Look at the **Status** column — most rows show **200**
4. Now type a made-up page into the address bar, like `https://www.wikipedia.org/this-page-does-not-exist`
5. Find the first request in the list — its status is **404**

### Send a request from the command line

Open a terminal (Command Prompt, PowerShell or Terminal) and type:

```bash
curl -i https://api.github.com
```

- `curl` is a tool that sends a request — like a browser without the screen
- `-i` shows the response **headers**, including the status code

The first line of the reply will start with something like `HTTP/2 200` — the server's status code.

---

## Quick Recap

- **HTTP** is the shared set of rules clients and servers use to talk
- **Methods** say what the client wants: GET (read), POST (create or send for processing), PUT (update), DELETE (remove)
- A request has a method and path, headers and, for POST and PUT, a body
- **Status codes** say what happened: 2xx success, 3xx redirect, 4xx client mistake, 5xx server problem
- 4xx errors won't be fixed by trying again; 5xx errors sometimes will
- Common codes: 200, 201, 400, 401, 404, 422, 429, 500, 503

> **Interview tip:** If asked the difference between 4xx and 5xx errors, say 4xx means the client sent something wrong — like bad data or a missing key — so retrying won't help, while 5xx means the server failed, so a later retry might succeed. Mentioning 429 as a rate limit shows you've worked with real APIs.

---

## What Is Next

You've seen that a request's body can carry data like `{"text": "..."}`. That format is called **JSON**, and it's the standard way APIs exchange data. The next topic covers **JSON and APIs**.
