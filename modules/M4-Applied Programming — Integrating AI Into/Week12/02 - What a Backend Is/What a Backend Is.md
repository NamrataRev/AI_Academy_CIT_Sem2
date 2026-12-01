# What a Backend Is

---

When you book a movie ticket on an app, you see a list of shows, a seat map and a **Pay** button. That's the part you interact with.

But behind that button, a lot happens that you never see: checking which seats are still free, holding your seats so nobody else takes them, taking the payment, confirming the booking and sending your ticket by SMS. All of that runs on a server.

The part you see is the **frontend**. The part that does the work behind it is the **backend**.

---

## Frontend vs Backend

| | Frontend | Backend |
|---|---|---|
| **What it is** | The part users see and interact with | The part that does the work behind the scenes |
| **Runs on** | The user's phone or browser | A server |
| **Examples** | Screens, buttons, forms, menus | Business rules, data storage, calls to other services |
| **Movie booking** | Show list, seat map, Pay button | Checks seats, holds them, takes payment, issues the ticket |

Think of a **bank branch**. The **counter** is the frontend — where you hand in a form and get a receipt. The **back office** is the backend — where your form is checked, your account is updated and records are kept. You never go into the back office, but nothing works without it.

---

## What a Backend Does

Most backends do the same five jobs:

| Job | What it means | Movie booking example |
|---|---|---|
| **1. Receive requests** | Accept requests from clients | "Book seats F7 and F8 for the 7 pm show" |
| **2. Check them** | Make sure the request is valid and allowed | Is the user logged in? Do seats F7 and F8 exist in this screen? |
| **3. Apply the rules** | Do the actual work | Are the seats still free? Hold them for 10 minutes; calculate the price |
| **4. Talk to other services** | Databases, payment systems, other APIs | Save the booking; call the payment gateway; send the SMS |
| **5. Send a response** | Return the result to the client | "Booking confirmed — Booking ID MV82041, Screen 2, F7–F8" |

The frontend asks. The backend **decides**.

---

## The Backend in an AI System

In an AI system, the backend has a special job: it sits **between** the user and the AI model.

```text
             ┌──────────────────── BACKEND ────────────────────┐
             │                                                  │
User's app ──┼─► 1. Receive and check the user's text           │
             │   2. Build the full prompt (instructions + text) │
             │   3. Call the AI model ─────────────────────────────► AI service
             │   4. Check the AI's answer  ◄───────────────────────
             │   5. Save a record ─────────────────────────────────► Database
◄────────────┼── 6. Send a clean, safe response back            │
             └──────────────────────────────────────────────────┘
```

This is why the backend is called the **orchestration layer** in this course — it **coordinates** the user, the AI and the database, and makes sure each step happens safely and in the right order.

### Why not let the app talk to the AI directly?

| The backend… | Because… |
|---|---|
| Keeps the **API key** secret | Anything inside an app can be extracted |
| **Checks** the user's input | Stops empty, huge or harmful requests before they cost money |
| Writes the **instructions** for the AI | Users can't see or change the rules |
| **Checks** the AI's answer | AI can return wrong or badly formatted output |
| **Retries** or uses a **fallback** if the AI fails | The user still gets a sensible reply |
| **Logs** every call | So problems, costs and quality can be tracked |
| Controls **cost** | Limits on size, model choice and number of calls |

Every one of these is a topic in Weeks 12 and 13. The backend is where AI becomes **reliable**.

---

## What You'll Build

Over the next two weeks, you'll build a small AI backend step by step: a **Complaint Analyser API**.

It does one simple job:

```text
SEND:     {"text": "The hostel Wi-Fi has been down since morning"}

RECEIVE:  {
            "category": "wifi",
            "priority": "high",
            "summary": "Hostel Wi-Fi not working since morning"
          }
```

Small enough to build in two weeks — but it uses every important idea: endpoints, validation, secret keys, AI calls, cost control, structured output, retries, fallbacks and logging.

---

## How a Backend Is Built

A backend is a program that **waits for requests** and **responds** to them. You write it using a **web framework** — a set of ready-made tools that handle the repetitive parts, like reading requests and sending responses.

| Language | Popular frameworks |
|---|---|
| Python | **FastAPI**, Flask, Django |
| JavaScript | Express, NestJS |
| Java | Spring Boot |

This course uses **FastAPI**, a Python framework. It's fast, beginner-friendly, checks data automatically, and creates a test page for your API without any extra work. You'll set it up in the next section.

---

## Quick Recap

- The **frontend** is what users see; the **backend** does the work behind it
- A backend receives requests, checks them, applies rules, talks to other services and sends a response
- In an AI system, the backend sits between the user and the AI — it's the **orchestration layer**
- The backend keeps keys secret, checks inputs and outputs, retries and falls back, logs calls and controls cost
- You'll build a small **Complaint Analyser API** across Weeks 12 and 13
- Backends are built with web frameworks; this course uses **FastAPI**

> **Interview tip:** If asked what a backend does in an AI application, describe it as the orchestration layer between users and the model: it validates input, builds the prompt server-side, calls the model with a secret key, validates the output, handles failures with retries and fallbacks, and logs each call for cost and quality tracking.

---

## What Is Next

Time to build. The next section, **FastAPI Introduction**, starts with **setup and project structure** — installing Python packages and creating your first project.
