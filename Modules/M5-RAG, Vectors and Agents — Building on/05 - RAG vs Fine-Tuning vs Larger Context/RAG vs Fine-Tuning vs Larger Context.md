# RAG vs Fine-Tuning vs Larger Context

---

There are three main ways to get an AI model to answer using **your** information:

| Approach | Idea | Like… |
|---|---|---|
| **RAG** | Find the relevant pieces and add them to the prompt for each question | An **open-book exam**: look up the right page each time |
| **Larger context** | Put **all** the documents in the prompt, every time | Handing the student **the whole book** with every question |
| **Fine-tuning** | **Train** the model further on your own examples, so it changes how it behaves | **Coaching** a student until habits become automatic |

People often ask *"which is best?"* There's no single answer. Each one is good at different things. This topic helps you choose, and explain your choice.

---

## Larger Context: Just Send Everything

Modern models can read a lot. Claude Haiku 5.5 accepts up to **1 million tokens** in one prompt, which is roughly 555,000 words. A whole college handbook fits easily.

### When it's the right choice

Your three sample documents total **well under 1,000 tokens**. For a collection that small, sending everything with every question is genuinely **simpler** than RAG: no chunking, no embeddings, no vector database, no retrieval misses. If your documents are small and rarely change, start here.

### When it stops working

Imagine the college's full set of documents is about **300 pages**, roughly **216,000 tokens**. Compare the cost of one question with Claude Haiku 5.5:

| Approach | Input tokens per question | Approximate cost per question | Per 1,000 questions |
|---|---|---|---|
| **Larger context** | ~216,000 | ~$0.11 | **~$108** |
| **Larger context + prompt caching** | ~216,000 (mostly cached) | ~$0.011 | **~$11** |
| **RAG** (3 chunks) | ~800 | ~$0.00013 | **~$0.13** |

*Prices from Anthropic's Haiku 5.5 page: prompts over 100,000 tokens cost $0.50 per million input tokens, five times the normal $0.10 rate; cache reads cost 10% of the input price. Check current prices before relying on these numbers.*

RAG is **hundreds of times cheaper** here. Other limits also grow with size:

| Limit | Why |
|---|---|
| **Speed** | Reading 216,000 tokens takes much longer than reading 800 |
| **Focus** | With lots of unrelated text, the model may miss or mix up the one rule that matters |
| **Access control** | If the staff guide is in the prompt, it's **in the prompt**. You can't hide part of the context from a student |
| **Size** | Large organisations have far more than 1 million tokens of documents |

### Prompt caching, briefly

**Prompt caching** lets the API reuse the processed start of a prompt that's **identical** across requests. Cached tokens cost about **10%** of the normal input price. The cache lasts **5 minutes** by default, refreshed each time it's used, with a 1-hour option. It needs the beginning of the prompt to be **exactly** the same every time, so put fixed content (instructions, documents) first, and the changing question last.

Caching is useful **with RAG too**: your system prompt is the same on every call.

---

## Fine-Tuning: Change the Model Itself

**Fine-tuning** means training an existing model further on **hundreds or thousands of examples** of inputs and the outputs you want. The result is a new, private version of the model.

### What fine-tuning is good at

Fine-tuning changes **behaviour**: **how** the model responds, not **what facts** it can look up.

| Good for | Example |
|---|---|
| A consistent **format or style** | Always replying in the college's tone, in a fixed structure |
| A narrow, repeated **task** | Classifying thousands of complaints into the college's own categories |
| Making a **smaller, cheaper** model do one specific job as well as a bigger one | High-volume tasks where every fraction of a cent matters |

### Why it's a poor fit for "know our documents"

| Problem | Why it matters for Campus Help |
|---|---|
| **Facts change** | The gate time changed from 10 pm to 10:30 pm. With RAG, you update one document. With fine-tuning, you **re-train** |
| **No sources** | A fine-tuned model can't cite *"Academic Handbook, Late Submissions"*. The knowledge is blended into the model |
| **It can still make things up** | Training doesn't guarantee the model remembers each rule exactly. It may produce a confident mix of rules |
| **No access control** | Everything it was trained on is **inside** the model. You can't stop it revealing staff-only content to a student |
| **Needs data and skills** | Hundreds of good examples, training runs and evaluation, repeated for each change |
| **Availability** | For Claude, fine-tuning has been offered only for an older model (Claude 3 Haiku, through Amazon Bedrock). Teams that fine-tune often use open-source models instead. Check what your provider offers today |

**Fine-tuning teaches skills. RAG provides knowledge.**

---

## Side by Side

| | **RAG** | **Larger context** | **Fine-tuning** |
|---|---|---|---|
| Best for | Large or changing knowledge, with sources | Small, stable collections | Style, format, narrow repeated tasks |
| Keeping it up to date | Update one document (**Indexing Endpoint**) | Update the documents in the prompt | Re-train |
| Cites sources | ✓ Yes | Possible, but harder to check | ✗ No |
| Access control | ✓ Filter what's retrieved | ✗ Everything is in the prompt | ✗ Everything is in the model |
| Cost per question | **Low** | High for large collections (less with caching) | Low per question, but training costs up front |
| Effort to build | Medium: chunking, embeddings, retrieval, evaluation | **Lowest** | Highest: data, training, evaluation |
| Main way it fails | Retrieval misses the right chunk | Model overlooks the right part | Model misremembers or blends facts |

---

## How to Choose

Ask these questions, in order:

```text
1. Is the information small (say, under ~50 pages) and does it rarely change,
   with no access restrictions?
      → Yes: LARGER CONTEXT. Simplest. Add prompt caching if traffic is high.

2. Does the system need facts that are large, changing, restricted by role,
   or need citations?
      → Yes: RAG.

3. Is the problem HOW the model responds (format, tone, a narrow task)
   rather than WHAT it knows, and have prompting and examples already failed?
      → Yes: consider FINE-TUNING, with enough data and a way to evaluate it.
```

Always start with the simplest option that could work, measure it, and only add complexity when the numbers show a need. This is the same thinking as **AI Call as Design Decision** (Week 12).

### They can be combined

These aren't either-or choices:

- **RAG + prompt caching**: retrieve the right chunks, and cache the long, fixed system prompt
- **RAG + larger context**: retrieve more chunks, say 20 instead of 3, when questions need information from many places
- **Fine-tuning + RAG**: a model fine-tuned to answer in the college's format, given facts through RAG

### For Campus Help

| Need | Choice |
|---|---|
| Rules that change, like the gate time | **RAG**: update one document |
| Citations with dates | **RAG** |
| Staff-only documents | **RAG**, with access filtering |
| Hundreds of pages, thousands of questions | **RAG**: hundreds of times cheaper |
| Students asking in Hindi or Tamil | **RAG** with a multilingual embedding model |

---

## Quick Recap

- **Larger context**: send all documents every time. Simplest for small, stable, unrestricted collections; expensive, slower and impossible to restrict as collections grow
- **Prompt caching** cuts the cost of repeated identical prompt beginnings to about 10%, and helps RAG too
- **Fine-tuning** changes **behaviour** (format, style, narrow tasks), not reliable **knowledge**. It can't cite, can't restrict access, and must be re-trained when facts change
- **RAG** suits large, changing, restricted knowledge that needs citations, at a low cost per question
- Start simple, measure, and combine approaches when it helps

> **Interview tip:** If asked when you'd use RAG versus fine-tuning versus a long context window, say fine-tuning is for changing behaviour such as format, tone or a narrow task, not for knowledge that changes; long context is simplest for small, stable document sets; and RAG suits large or frequently updated knowledge that needs citations and per-user access control. Back it up with cost: sending a few retrieved chunks instead of hundreds of pages can make each question hundreds of times cheaper.

---

## What Is Next

So far, the assistant only **answers** questions. The next part of the week goes further: an AI that can **take actions**, like checking a complaint's status or raising a helpdesk ticket. That starts with **tool calling**.

---

**Sources**

- [Anthropic: Claude Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview) — 1M-token context window, pricing including prompts over 100,000 tokens
- [Anthropic: Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — cache lifetime and pricing
- [AWS: Fine-tuning for Claude 3 Haiku in Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2024/11/fine-tuning-anthropics-claude-3-haiku-amazon-bedrock)
