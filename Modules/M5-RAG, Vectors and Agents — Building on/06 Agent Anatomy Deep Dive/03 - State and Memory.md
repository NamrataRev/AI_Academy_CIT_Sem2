# State and Memory

---

A student chats with Campus Help:

```text
Student:  The fan in room 214 has stopped working again. Please report it.
Agent:    I've drafted ticket D-001: "Fan not working in room 214". Press Confirm to submit it.
Student:  Which room was that for?
```

To answer the last question, the agent must **remember** the first one. But it can't, on its own.

### The AI model remembers nothing

Every API call is **completely separate**. The model doesn't keep anything between calls. It only knows what's in the **messages you send this time**. If it seems to remember, that's because your code sent the earlier conversation again.

So "memory" isn't something the model has. It's something **your code builds**: deciding **what** to send back, **how much**, and **for how long**.

---

## Three Kinds of Memory

| Kind | Lasts for | Example | Where it lives |
|---|---|---|---|
| **Working memory** | One task | The tool results gathered during one agent loop | The `messages` list inside `run_agent()` (**Implementing the Loop**) |
| **Conversation memory** | One chat session | *"Which room was that for?"* | A **session store**: this topic |
| **Long-term memory** | Across sessions | *"This student prefers answers in Hindi"* | A database, with the user's permission |

This topic builds **conversation memory**, and explains the limits that apply to all three.

---

## Step 1 — A Session Store

A **session** is one conversation. Each gets a random **session id**, which the app sends back with every follow-up question.

Create **`app/sessions.py`**:

```python
import time
import uuid

MAX_TURNS = 6                 # remember the last 6 questions and answers
SESSION_TTL_SECONDS = 30 * 60  # forget a conversation after 30 minutes without use

SESSIONS = {}


def new_session(student_id: str) -> str:
    session_id = str(uuid.uuid4())
    SESSIONS[session_id] = {"student_id": student_id, "turns": [], "last_used": time.time()}
    return session_id


def get_session(session_id: str, student_id: str) -> dict | None:
    session = SESSIONS.get(session_id)
    if session is None or session["student_id"] != student_id:
        return None
    if time.time() - session["last_used"] > SESSION_TTL_SECONDS:
        del SESSIONS[session_id]
        return None
    return session


def build_messages(session: dict, question: str) -> list[dict]:
    messages = []
    for old_question, old_answer in session["turns"]:
        messages.append({"role": "user", "content": old_question})
        messages.append({"role": "assistant", "content": old_answer})
    messages.append({"role": "user", "content": question})
    return messages


def save_turn(session: dict, question: str, answer: str) -> None:
    session["turns"].append((question, answer))
    session["turns"] = session["turns"][-MAX_TURNS:]
    session["last_used"] = time.time()
```

| Function | Job |
|---|---|
| `new_session()` | Starts a conversation, **owned by one student** |
| `get_session()` | Finds a conversation, but only for **its owner**, and only if it hasn't **expired** |
| `build_messages()` | Turns the remembered turns into messages, followed by the new question |
| `save_turn()` | Remembers a question and answer, keeping only the **last 6** |

For the follow-up question, the AI receives:

```text
user:       The fan in room 214 has stopped working again. Please report it.
assistant:  I've drafted ticket D-001: "Fan not working in room 214". Press Confirm to submit it.
user:       Which room was that for?
```

Now it can answer: *"Room 214."*

---

## Four Design Choices

### 1 — Remember answers, not the working steps

`save_turn()` stores only the **question** and the **final answer**. It doesn't keep the tool requests and tool results from inside the loop.

| Keeping everything | Keeping only question and answer |
|---|---|
| Handbook sections, complaint details and tool ids from every past turn | Just what was said |
| Grows quickly: each search adds hundreds of tokens | Stays small |
| Old tool results may be **out of date** | If the agent needs current data, it uses a tool **again** |

The last point matters. If a student asks *"what's my complaint status?"* now and again in 10 minutes, the status may have changed. Memory should never replace **checking again**.

### 2 — Keep a limited number of turns

Every remembered turn is sent with **every** new question, and paid for every time. If each turn adds about 400 tokens, then by turn 20, **every** call carries about 8,000 tokens of history, and costs grow with each question.

Claude Haiku 5.5 can read up to **1 million tokens**, so the limit isn't usually space. It's **cost**, **speed** and **focus**: a long history full of old topics can distract the AI from the current question. `MAX_TURNS = 6` keeps only recent turns.

For long conversations, a common alternative is **summarising**: replace older turns with a short AI-written summary (*"Student reported a broken fan in room 214; draft D-001 created"*). It costs an extra AI call, but keeps the key facts without the length.

### 3 — Forget after a while

A session expires after **30 minutes** without use. Old conversations aren't useful, and every stored conversation is **data you're responsible for**. Students may mention health issues, family problems or room numbers. Keep it only as long as it's useful. This is the same principle as deleting old logs in Week 13.

### 4 — Each conversation belongs to one student

`get_session()` checks the session's `student_id`. Even if someone gets another student's session id, they can't read that conversation. Notice `get_session()` returns the same `None` for "doesn't exist", "not yours" and "expired". It never tells someone that another student's session exists.

---

## Where Should Sessions Live?

`SESSIONS` is a Python dictionary, kept in the server's memory. That's fine for learning, but in a real system:

| Problem | Why |
|---|---|
| **Restarting the server forgets everything** | Memory isn't saved to disk |
| **Several servers don't share it** | A follow-up question might reach a different server, which has never seen the conversation |
| **It grows without limit** | Expired sessions are only removed when someone tries to use them |

Real systems store sessions in a shared, fast store like **Redis**, or a database, with automatic expiry. The **design** stays the same: an owner, a turn limit and an expiry time.

---

## What Not to Put in Memory

| Don't remember | Instead |
|---|---|
| **Current data**, like complaint status or today's rules | Look it up again with a tool |
| **Who the user is**, taken from the conversation (*"I'm a staff member"*) | Take identity from login, every time (**Retrieval Pipeline**) |
| **Personal details**, longer than needed | Expire sessions; don't log conversation text |
| **Long-term preferences**, without asking | Only with the user's permission, and let them see and delete it |

Also remember: anything stored in memory gets **sent back to the AI**. If a past message contained a prompt injection, keeping it in memory means sending it again and again. Short memory limits that risk too.

---

## Quick Recap

- The AI model **remembers nothing** between calls. Memory is built by **your code**, by sending earlier messages again
- **Working memory**: inside one task. **Conversation memory**: one session. **Long-term memory**: across sessions, with permission
- A **session store** keeps recent turns per conversation, with an **owner**, a **turn limit** and an **expiry time**
- Store **questions and answers**, not every tool result. Look up current data **again**, rather than trusting memory
- More history means more **cost**, slower answers and less focus, even when it fits in the context window. Trim it, or summarise older turns
- In production, keep sessions in a shared store, like Redis or a database, not in one server's memory

> **Interview tip:** If asked how an LLM agent remembers a conversation, explain that the model is stateless, so the application stores the conversation and resends the relevant part each time. Then describe the design: sessions owned by an authenticated user, a limit on turns or a summary of older ones to control cost and focus, expiry for privacy, storing final answers rather than stale tool results, and a shared store such as Redis when running more than one server.

---

## What Is Next

You have all the parts of an agent: tools, a loop and memory. The final agent topic puts them together for the college, deciding what the agent **should** and **shouldn't** be allowed to do, and how to keep a human in control: **agent design for a domain**.

---

**Sources**

- [Anthropic: Claude Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview) — 1M-token context window
