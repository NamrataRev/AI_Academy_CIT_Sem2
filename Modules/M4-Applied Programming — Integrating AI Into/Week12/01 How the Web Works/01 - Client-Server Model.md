# Client-Server Model

---

When you open a weather app and see today's temperature, the temperature isn't stored inside your phone. Your phone **asks** a computer somewhere on the internet, and that computer **sends back** the answer.

That simple idea — one side asks, the other side answers — is how almost every app and website works. It's called the **client-server model**.

---

## Client and Server

| Role | What it does | Examples |
|---|---|---|
| **Client** | **Asks** for something | Your browser, a mobile app, a smartwatch |
| **Server** | **Answers** the request | The computers run by Google, Instagram, your bank or a weather service |

A simple way to picture it is a **restaurant**:

- You (the **client**) order from the menu
- The **kitchen** (the **server**) prepares the food
- The **waiter** carries your order to the kitchen and brings the food back — on the web, that's the **internet**

You never walk into the kitchen, and you don't need to know how the food is made. You just place an order in a standard way and get a result.

---

## One Request, One Response

Every conversation between a client and a server follows the same pattern:

```text
CLIENT                                   SERVER

   │  1. REQUEST                            │
   │  "What's the weather in Chennai?"      │
   │ ─────────────────────────────────────► │
   │                                        │  2. Server looks it up
   │  3. RESPONSE                           │
   │  "32°C, sunny"                         │
   │ ◄───────────────────────────────────── │
```

Three rules:

- The **client** always starts the conversation
- The **server** waits for requests and replies
- Each request gets **one** response

### Everyday examples

| You do this | Request sent | Response received |
|---|---|---|
| Search on Google | "Find pages about FastAPI" | A list of results |
| Open a food delivery app | "Show restaurants near me" | Restaurant names, ratings, times |
| Pay with UPI | "Send ₹200 to this account" | "Payment successful" |
| Ask an AI chatbot a question | "Explain photosynthesis" | The AI's answer |

---

## A Server Can Also Be a Client

Servers often need help from **other** servers. When you place an order in a food delivery app:

```text
Your app  →  Delivery app's server  →  Payment server
                     │
                     ├──→  Restaurant's system
                     └──→  Maps service (for delivery time)
```

The delivery app's server **answers** your app — so it's a server. But it also **asks** the payment server, the restaurant and the maps service — so it's a client too.

A server that coordinates several other services like this is called an **orchestration layer** — like a conductor who doesn't play every instrument, but makes sure each one plays at the right time.

This is exactly the role a **backend** plays in an AI system. Your app sends a request to the backend; the backend asks the **AI service**, saves a record in a **database**, and sends the result back.

---

## How a Client Finds a Server

Every server has an address, called a **URL**:

```text
https://api.weather.com/today?city=Chennai
└─┬──┘  └──────┬──────┘└─┬──┘└─────┬─────┘
protocol    domain      path     extra details
```

| Part | Meaning |
|---|---|
| **Protocol** | The rules for talking — `https` means a secure, encrypted connection |
| **Domain** | Which server to contact |
| **Path** | Which service on that server |
| **Extra details** | Information for the request, like which city |

When you build a server **on your own computer**, its address looks like this:

```text
http://localhost:8000/
```

- **localhost** means "this computer"
- **8000** is the **port** — like a room number, so several programs on one computer can each have their own door

You'll use addresses like this all through Weeks 12 and 13.

---

## Why Keep the AI Call on the Server?

You could, in theory, call an AI service directly from a mobile app. Real systems don't, because:

| Reason | What goes wrong otherwise |
|---|---|
| **Secret keys stay safe** | The AI service needs a secret key. If it's inside the app, anyone can extract it and run up charges |
| **Rules in one place** | Checking answers, logging and cost limits happen once, not in every app |
| **Many clients, one server** | A website, a phone app and an admin dashboard can all use the same backend |
| **Easy to change** | Switch AI provider or fix a bug on the server — no need to update every phone |

---

## Try It Yourself: Watch Requests Happen

1. Open **Chrome** or **Edge** and go to any website
2. Press **F12** (or right-click → **Inspect**) to open **Developer Tools**
3. Click the **Network** tab
4. Refresh the page (**F5**)
5. Every row that appears is **one request** your browser sent to a server
6. Click any row:
   - **Headers** → **Request URL** shows where it was sent
   - **Response** shows what the server sent back

A single web page often makes dozens of requests — for text, images, fonts and data.

---

## Quick Recap

- A **client** asks; a **server** answers
- Every exchange is one **request** and one **response**, started by the client
- A server can also be a client of other servers; one that coordinates several services is an **orchestration layer**
- Servers are found by **URL**; on your own computer, by `localhost` and a **port**
- AI calls belong on the server — to keep keys secret and rules in one place

> **Interview tip:** If asked why AI calls should go through a backend instead of directly from an app, say the backend keeps the API key secret, applies validation, logging and cost limits in one place, and lets you change AI providers without updating every client.

---

## What Is Next

A request needs to say **what** the client wants — read something, create something, delete something — and the response needs to say whether it **worked**. The next topic covers **HTTP methods and status codes**.
