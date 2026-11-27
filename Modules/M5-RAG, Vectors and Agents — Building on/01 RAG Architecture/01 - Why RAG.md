# Why RAG

---

Ask an AI model: *"What is the late-submission penalty at our college?"*

It can't know. Your college's rules were never part of what it learned. So it does one of two things:

- Says it doesn't know — honest, but not useful
- **Makes up** a plausible-sounding rule — *"Usually 10% per day"* — which is much worse

You met this exact problem in Week 4, when the FAQ assistant invented a late penalty. In Semester 1, you saw the fix in a no-code tool: give the AI the **right documents** at the moment it answers. That approach is called **RAG**.

This week, you'll build RAG **yourself, in code** — and then go further, to AI **agents** that can take actions.

---

## What Is RAG?

**RAG** stands for **Retrieval-Augmented Generation**:

| Word | Meaning |
|---|---|
| **Retrieval** | Find the pieces of your documents that are relevant to the question |
| **Augmented** | Add those pieces to the prompt |
| **Generation** | The AI writes an answer **using** those pieces |

Think of an **open-book exam**. A student doesn't have to memorise the whole textbook. They need to know **where to look**, find the right page, and write an answer based on it. RAG gives the AI an open book — your documents — and a way to find the right page for each question.

```text
Question: "What is the late-submission penalty?"
      ↓
RETRIEVE   Search the college documents → find the section on late submissions
      ↓
AUGMENT    Put that section into the prompt, with the question
      ↓
GENERATE   The AI answers from that section — and says where it found it
      ↓
"Late submissions lose 5% per day, up to 48 hours. (Academic Handbook, Section 4.3)"
```

---

## The Four Problems RAG Solves

### 1 — The AI doesn't know your private information

Company policies, college rules, product manuals, internal reports — none of these were in the AI's training. RAG brings them in **at the moment of the question**.

### 2 — The AI's knowledge has a cut-off date

A model learns from data up to a certain date. Fees, rules and prices change after that. With RAG, the AI answers from your **current** documents. Update a document, and the next answer uses the new version — no retraining needed.

### 3 — The AI makes things up when it doesn't know

Without the right information, a model may produce a confident guess. With RAG — and the right instructions — it answers from the documents, or says the documents don't cover the question.

### 4 — Nobody can check where an answer came from

A RAG answer can **cite its source**: *"Academic Handbook, Section 4.3."* A student, a teacher or an auditor can open the document and check. This builds trust — and makes mistakes easy to spot.

---

## Why Not Just Paste All the Documents Into the Prompt?

Modern models can read a lot of text in one go — some accept hundreds of thousands of tokens. So why not send **every** document with **every** question?

For a few short documents, that can actually work. But as the collection grows:

| Problem | Why |
|---|---|
| **Cost** | Every token is paid for, on every question (**Tokens and Pricing**, Week 12). Sending 200 pages to answer one question is very expensive |
| **Speed** | More text to read means slower answers |
| **Focus** | With a lot of unrelated text, the answer can be less accurate |
| **Limits** | Large collections — thousands of documents — don't fit at all |

RAG sends only the **few most relevant pieces** — usually a few hundred to a few thousand tokens. You'll compare these options properly in **RAG vs Fine-Tuning vs Larger Context**.

---

## What RAG Can't Do

RAG is powerful, but it's not magic:

| Limitation | Example |
|---|---|
| **It's only as good as the documents** | If the handbook is wrong or out of date, the answer will be too — **garbage in, garbage out** (Week 8) |
| **It depends on finding the right piece** | If the search misses the late-penalty section, the AI can't use it |
| **It doesn't make the AI follow every rule** | The AI can still misread or go beyond the text — so answers still need checking |
| **It doesn't take actions** | RAG answers questions. It doesn't submit a form or book a room — that's what **agents** do, later this week |

Most RAG failures come from **retrieval** — finding the wrong piece, or none — not from the AI model. That's why so much of this week is about chunking, embeddings and search.

---

## Where RAG Is Used

| Use | Documents |
|---|---|
| College or company helpdesk | Handbooks, policies, FAQs |
| Customer support | Product manuals, help articles, order rules |
| Banking and insurance | Policy terms, rate sheets, regulations |
| Healthcare staff support | Clinical guidelines, drug information |
| Developer tools | Code documentation, internal wikis |

Most "chat with your documents" products you've seen are built on RAG.

---

## What You'll Build This Week

You'll build a **Campus Help Assistant**: a backend that answers students' questions from college documents — fees, exams, hostel rules — with sources, and says so when the documents don't cover a question.

Then you'll turn it into an **agent** that can also **take actions** — like raising a complaint through the Complaint Analyser API you built in Weeks 12 and 13.

| Part of the week | What you'll do |
|---|---|
| **RAG Architecture** | Split documents into chunks; understand retrieve, augment, generate in code |
| **Vectors and Retrieval** | Turn text into embeddings; store and search them |
| **Connecting RAG to FastAPI** | An endpoint to add documents, and one to ask questions |
| **Evaluating RAG Quality** | Measure whether the right chunks are found, and whether answers stick to them |
| **RAG vs Fine-Tuning vs Larger Context** | Choose the right approach for a problem |
| **Agents** | Tool calling, the agent loop, memory and domain design |
| **Production AI Patterns** | Patterns and monitoring for systems with many steps |

---

## Quick Recap

- **RAG** — Retrieval-Augmented Generation — finds relevant pieces of your documents and gives them to the AI with the question
- It's like an **open-book exam**: the AI doesn't need to have memorised your documents, just to find the right page
- RAG solves four problems: private information, out-of-date knowledge, made-up answers, and answers nobody can check
- Sending every document with every question costs more, is slower and less focused — RAG sends only the relevant pieces
- RAG is only as good as the documents and the search; it doesn't take actions
- Most RAG failures are **retrieval** failures

> **Interview tip:** If asked what RAG is and why it's used, describe retrieving the most relevant parts of your own documents and adding them to the prompt, so the model answers from current, private information with citations. Then mention its limits: it depends on document quality and on retrieval finding the right content — which is where most RAG problems come from.

---

## What Is Next

Before anything can be retrieved, documents have to be prepared and split into searchable pieces. The next topic covers **ingestion and chunking**.
