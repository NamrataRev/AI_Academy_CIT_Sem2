# Ingestion and Chunking

---

Imagine a library where every book has been torn into single pages and thrown into one big pile. Finding the page about "late submissions" would be hopeless.

Now imagine the opposite: every book is kept whole, and when you ask a question, the librarian hands you an entire 300-page handbook. You'd find the answer eventually — but it's slow, and most of what you're holding is irrelevant.

A good library is in between: books are split into **chapters and sections**, each labelled with the book title, the section name and the edition. You can go straight to the right section — and see exactly where it came from.

RAG needs documents prepared the same way. This happens in two steps:

| Step | Meaning |
|---|---|
| **Ingestion** | Bringing documents into your system — reading, cleaning and labelling them |
| **Chunking** | Splitting each document into small, searchable pieces called **chunks** |

The quality of your chunks decides how well retrieval works — and, as you saw in **Why RAG**, most RAG failures are retrieval failures.

---

## Why Split Documents at All?

When a student asks a question, RAG retrieves a **few chunks** and adds them to the prompt. So each chunk must be:

| A good chunk is… | Because… |
|---|---|
| **Small enough** to be about one thing | A chunk about late penalties **and** hostel timings matches both questions badly |
| **Big enough** to make sense on its own | *"…up to a maximum of 48 hours."* means nothing without the sentence before it |
| **Labelled** with where it came from | So the answer can cite it, and old versions can be found and replaced |

### Chunk size is a trade-off

| Chunks too small | Chunks too large |
|---|---|
| Lose meaning — a rule split from its exception | Mix several topics, so searches match less precisely |
| Need many chunks to answer one question | Waste tokens — and money — on irrelevant text |

A common starting point is **a few hundred words per chunk** — often one section or a few paragraphs. Then measure and adjust, as you'll do in **Retrieval Metrics**.

---

## Common Chunking Strategies

| Strategy | How it works | Good for |
|---|---|---|
| **Fixed size** | Every chunk is, say, 500 characters | Plain text with no structure |
| **Fixed size with overlap** | Each chunk repeats the last part of the previous one | Stops a sentence or rule being cut in half at a boundary |
| **By structure** | Split at headings, sections or paragraphs | Documents with clear headings — handbooks, policies, manuals |
| **Structure + size limit** | Split by section; split long sections by paragraph | Most real documents |

**Overlap** is worth understanding even if you don't use it. With fixed-size chunks, a boundary can fall in the middle of a rule:

```text
Chunk 1: "...Late submissions lose 5% of the marks per day, up to a"
Chunk 2: "maximum of 48 hours. Submissions more than 48 hours late..."
```

Neither chunk has the full rule. Repeating, say, the last 100 characters of chunk 1 at the start of chunk 2 fixes this — at the cost of storing a little more text.

For documents with clear headings — like college handbooks — **structure + size limit** usually works best, because sections are already "about one thing". That's what you'll build.

---

## Step 1 — Set Up the Project

Create a new project folder, **`campus-help`**, the same way as in **Setup and Project Structure** (Week 12): a virtual environment, an `app/` folder with `__init__.py`, a `.gitignore`, and a `.env` file. You'll add libraries as you need them in the coming topics.

Add a **`docs/`** folder for the college documents:

```text
campus-help/
├── .venv/
├── .env
├── .gitignore
├── app/
│   ├── __init__.py
│   └── chunking.py         ← this topic
└── docs/
    ├── academic_handbook.md
    └── hostel_rules.md
```

---

## Step 2 — Add Sample Documents

Create **`docs/academic_handbook.md`**:

```text
# Academic Handbook
Last updated: 1 June 2026

## Attendance
Students must attend at least 75% of classes in each subject. Students below 75% may not be allowed to sit the end-semester exam.

Medical leave must be supported by a certificate submitted within 7 days of returning to college.

## Assignment Submission
Assignments must be submitted through the student portal by 11:59 pm on the due date.

## Late Submissions
Late submissions lose 5% of the marks per day, up to a maximum of 48 hours. Submissions more than 48 hours late receive zero marks unless an extension was approved.

## Extensions
Extensions must be requested before the deadline using the extension request form on the student portal. Requests are approved by the course coordinator.
```

And **`docs/hostel_rules.md`**:

```text
# Hostel Rules
Last updated: 15 May 2026

## Timings
The hostel gates close at 10 pm. Students returning later must inform the warden in advance.

## Visitors
Visitors are allowed in the common room between 4 pm and 7 pm. Visitors are not allowed in student rooms.

## Complaints
Maintenance problems such as water, electricity or furniture should be reported through the campus helpdesk.
```

Notice the format: a **title**, a **"Last updated"** line, and **`##` headings** for each section. Consistent structure makes chunking simple and reliable.

---

## Step 3 — Write the Chunker

Create **`app/chunking.py`**:

```python
from pathlib import Path


def read_document(path: Path) -> tuple[dict, str]:
    lines = path.read_text(encoding="utf-8").splitlines()
    title = lines[0].lstrip("# ").strip()
    updated = ""
    body = []
    for line in lines[1:]:
        if line.startswith("Last updated:"):
            updated = line.replace("Last updated:", "").strip()
        else:
            body.append(line)
    return {"title": title, "updated": updated, "source": path.name}, "\n".join(body)


def split_into_sections(text: str) -> list[tuple[str, str]]:
    sections = []
    heading, lines = "Introduction", []
    for line in text.splitlines():
        if line.startswith("## "):
            if "".join(lines).strip():
                sections.append((heading, "\n".join(lines).strip()))
            heading, lines = line[3:].strip(), []
        else:
            lines.append(line)
    if "".join(lines).strip():
        sections.append((heading, "\n".join(lines).strip()))
    return sections


def split_long_text(text: str, max_chars: int = 800) -> list[str]:
    paragraphs = [p.strip() for p in text.split("\n\n") if p.strip()]
    pieces, current = [], ""
    for paragraph in paragraphs:
        if current and len(current) + len(paragraph) > max_chars:
            pieces.append(current)
            current = paragraph
        else:
            current = f"{current}\n\n{paragraph}" if current else paragraph
    if current:
        pieces.append(current)
    return pieces


def chunk_document(path: Path, max_chars: int = 800) -> list[dict]:
    info, body = read_document(path)
    chunks = []
    for section, section_text in split_into_sections(body):
        for piece in split_long_text(section_text, max_chars):
            chunks.append({
                "id": f"{path.stem}-{len(chunks) + 1}",
                "text": f"{info['title']} — {section}\n{piece}",
                "source": info["source"],
                "section": section,
                "updated": info["updated"],
            })
    return chunks
```

### The four functions

| Function | Job |
|---|---|
| `read_document()` | Reads the file; takes out the **title** and **last-updated date** as labels; returns the rest as the body |
| `split_into_sections()` | Splits the body at every `##` heading → a list of (heading, text) pairs |
| `split_long_text()` | If a section is longer than `max_chars`, splits it at **paragraph** breaks — never mid-sentence |
| `chunk_document()` | Puts it together: one chunk per section (or per piece of a long section), each with its labels |

### Two design choices worth noticing

**The title and section are added to the chunk's text.** A chunk that just says *"Late submissions lose 5% per day…"* is fine — but one that says *"Academic Handbook — Late Submissions"* first is easier to find **and** clearer when the AI reads it.

**Long sections are split at paragraphs, not at a fixed character count.** That keeps each rule whole, without needing overlap.

---

## Step 4 — Chunk Metadata

Each chunk carries **metadata** — labels describing it:

```python
{
    "id": "academic_handbook-3",
    "text": "Academic Handbook — Late Submissions\nLate submissions lose 5% ...",
    "source": "academic_handbook.md",
    "section": "Late Submissions",
    "updated": "1 June 2026",
}
```

| Field | Used for |
|---|---|
| `id` | Finding, updating or deleting this exact chunk |
| `source` | **Citations** — telling the student which document the answer came from; and **re-indexing** when that document changes |
| `section` | More precise citations — *"Academic Handbook, Late Submissions"* |
| `updated` | Showing how current the information is — and spotting out-of-date documents |

Metadata costs almost nothing to add, and it's needed for **citations** (**Retrieve, Augment, Generate**), **keeping the index up to date** (**Indexing Endpoint**) and **filtering** searches (**Retrieval Pipeline**). Always add it at chunking time — it's much harder to add later.

---

## Step 5 — Check the Chunks

Create **`try_chunking.py`** in the project folder:

```python
from pathlib import Path

from app.chunking import chunk_document

for path in sorted(Path("docs").glob("*.md")):
    for chunk in chunk_document(path):
        print(f"[{chunk['id']}] {chunk['source']} › {chunk['section']} ({len(chunk['text'])} chars)")
```

Run `python try_chunking.py`:

```text
[academic_handbook-1] academic_handbook.md › Attendance (259 chars)
[academic_handbook-2] academic_handbook.md › Assignment Submission (127 chars)
[academic_handbook-3] academic_handbook.md › Late Submissions (201 chars)
[academic_handbook-4] academic_handbook.md › Extensions (184 chars)
[hostel_rules-1] hostel_rules.md › Timings (115 chars)
[hostel_rules-2] hostel_rules.md › Visitors (129 chars)
[hostel_rules-3] hostel_rules.md › Complaints (134 chars)
```

Seven chunks — one per section — each labelled with its source and section.

**Always look at your chunks before going further.** Many retrieval problems are visible right here: a rule split in two, an empty chunk, a chunk mixing two topics.

---

## Real Documents Are Messier

Your sample documents are clean. Real ones usually aren't:

| Problem | What to do |
|---|---|
| **PDFs** | Extract the text first, with a library such as `pypdf` — then check it, because tables, columns and headers often come out jumbled |
| **Scanned documents** | Need text recognition (OCR) first — check the quality carefully |
| **Headers, footers, page numbers** | Remove them, or they appear in every chunk |
| **Tables** | Often lose their structure; consider writing important tables as sentences |
| **No headings** | Fall back to paragraphs or fixed-size chunks with overlap |

This is the **data cleaning** from Week 8, applied to documents: **check, clean, then chunk.**

### Check what you're ingesting

Before adding any document, ask the **Data Provenance** questions from Week 8: *Where did it come from? Is it current? Are we allowed to use it?* And check it for **personal data** — a document containing student names, phone numbers or marks will make that information searchable by anyone using the assistant. **If it shouldn't be in an answer, it shouldn't be in the index.**

---

## Quick Recap

- **Ingestion** brings documents into the system; **chunking** splits them into small, searchable pieces
- A good chunk is about one thing, makes sense on its own, and is labelled with its source
- Chunk size is a trade-off: too small loses meaning; too large mixes topics and wastes tokens
- Strategies: fixed size, fixed size with **overlap**, by structure, or structure with a size limit
- For documents with headings, split by **section**, and split long sections at **paragraphs**
- Add **metadata** — id, source, section, last updated — for citations, updates and filtering
- Look at your chunks; clean real documents first; never index personal data that shouldn't appear in answers

> **Interview tip:** If asked how you'd chunk documents for RAG, describe splitting by the document's own structure — sections, then paragraphs with a size limit — so each chunk covers one topic and keeps rules intact, prefixing each chunk with its title and section, and storing metadata like source and last-updated date for citations and re-indexing. Mention that you'd inspect the chunks and measure retrieval before tuning chunk size.

---

## What Is Next

You now have labelled chunks. The next topic shows what happens to them when a student asks a question — the full RAG flow, **retrieve, augment, generate** — including citations, and what to do when no chunk answers the question.
