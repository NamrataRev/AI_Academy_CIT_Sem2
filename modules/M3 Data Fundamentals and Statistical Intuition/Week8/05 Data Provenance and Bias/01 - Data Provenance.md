# Data Provenance

---

The Sunrise College AI is working well. Then two ideas come up in the same week.

**Idea 1:** A team member finds a file online — *"50,000 student records from colleges across India, free to download."* It has marks, attendance, family income, phone numbers and home addresses. *"If we train the AI on this too, it'll be much smarter."*

**Idea 2:** Another team member wants to paste the whole Sunrise student spreadsheet into a free online AI chat tool, to ask it questions about the data.

Both ideas sound helpful. Before going further, the team asks a few simple questions about the downloaded file:

- *Who collected this data?* — Nobody knows.
- *Did the students agree to it being shared?* — Almost certainly not.
- *Why does it have phone numbers and home addresses?* — It looks like a **leak**.

Using it could break the law, harm 50,000 students whose details were exposed — and teach the AI from data nobody can check.

And the second idea has the same problem in reverse: pasting Sunrise's records into an outside tool means sharing 1,158 students' details with a company they never agreed to.

Before you use any data, you need to know **where it came from** and **whether you're allowed to use it**.

---

## What Is Data Provenance?

**Data provenance** is the story of a dataset: **where it came from, how it was collected, and what has happened to it since.**

Think of buying medicine. You check the brand, the batch number and the expiry date. If a tablet came from an unlabelled packet found on the street, you wouldn't take it — no matter how useful it claims to be.

Data is the same. If you don't know where it came from, you can't trust it — or legally use it.

---

## Six Questions to Ask About Any Dataset

| Question | Why it matters | Sunrise's own data | The downloaded file |
|---|---|---|---|
| **Who collected it?** | Tells you whether to trust it | The college's exam office | Unknown |
| **How was it collected?** | Reveals gaps and errors | Teachers' registers and mark sheets | Unknown |
| **When?** | Old data may be out of date | This semester | Unknown |
| **What has been changed?** | Cleaning can change meaning | Recorded in the cleaning log | Unknown |
| **Are we allowed to use it?** | Legal and ethical permission | Yes, for supporting students | No |
| **Does it contain personal data?** | Personal data needs extra care | Yes — handled carefully | Yes — exposed |

If you can't answer these questions, **don't use the data**.

---

## Personal Data: Extra Care

**Personal data** is any information that can identify a person — directly or when combined with other details.

| Clearly personal | Personal when combined |
|---|---|
| Name, phone number, email, home address | Roll number + class + birthday |
| Aadhaar or ID numbers | Photo + college name |
| Photos and voice recordings | Marks + section + gender, in a small class |

Some personal data is especially **sensitive** — like health, family income, religion or caste — because it can be used to treat people unfairly.

### What the law expects

In India, personal data is protected by the **Digital Personal Data Protection Act, 2023 (DPDP Act)**. The Rules that put it into practice were notified in **November 2025**, with duties coming into force in phases. Other places have similar laws, like the **GDPR** in Europe.

The details are for legal experts. But a few core ideas appear in almost every data protection law:

| Idea | What it means | Sunrise College example |
|---|---|---|
| **Consent** | People should agree to how their data is used | Students are told their records are used to offer support |
| **Purpose** | Use data only for the reason it was collected | Marks collected for teaching can't be sold to a coaching centre |
| **Only what's needed** | Collect and use the minimum data | The AI doesn't need phone numbers — so it doesn't get them |
| **Keep it safe** | Protect data from leaks | No pasting student records into outside tools |
| **Don't keep it forever** | Delete data when it's no longer needed | Records of students who left are removed after the set period |

This is why the pipeline in **Pipeline Stages** removes personal details the AI doesn't need — **every time**.

*This topic gives general background, not legal advice. Real projects should check with the organisation's legal or data protection team.*

---

## Keep a Provenance Record

Every dataset you use should come with a short record — often called a **datasheet** or **data card**:

```text
DATASET: Sunrise College student data — March
Source:        College exam office and class registers
Collected:     1–31 March, by class teachers
Changes:       See cleaning log, March (duplicates, types,
               missing values, personal data removed)
Permission:    For identifying students who need support only
Personal data: Names and roll numbers kept; phone, address and
               parent names removed. Stored on college systems only.
Owner:         Exam office
```

When someone asks *"Where did this number come from?"* — months from now — the answer is written down.

---

## What the Team Decides

| Idea | Decision |
|---|---|
| Use the downloaded file | **No.** Unknown source, no permission, leaked personal data. It is deleted. |
| Paste student data into a free online AI tool | **No.** Use only tools the college has approved for student data — and never with personal details. |

The team also writes one more line into their spec: **"The AI uses only data with a provenance record."**

---

## Quick Recap

- Data provenance is the story of a dataset: where it came from, how it was collected and what has changed since
- Ask six questions: who, how, when, what changed, are we allowed, and is there personal data?
- If you can't answer them, don't use the data
- Personal data can identify someone directly or in combination; sensitive data needs even more care
- India's DPDP Act and laws like the GDPR share core ideas: consent, purpose, only what's needed, keep it safe, don't keep it forever
- Never paste personal data into tools that aren't approved for it
- Keep a short provenance record for every dataset

> **Interview tip:** If asked how you'd decide whether a dataset can be used, talk about provenance — who collected it, how, when, what's changed, and whether you have permission. Mention personal data and data protection principles like purpose limitation and data minimisation. Refusing a "free" dataset with unknown origin shows good judgement.

---

## Sources

- [Bar & Bench — MeitY notifies final Digital Personal Data Protection Rules, 2025](https://www.barandbench.com/view-point/meity-notifies-final-digital-personal-data-protection-rules-2025)
- [Takshashila Institution — MeitY notifies DPDP Rules 2025](https://takshashila.org.in/content/blogs/20251114-meity-notifies-dpdp-rules-2025.html)

---

## What Is Next

Provenance tells you where data came from. But even data from a trusted source can be **unfair** — like the hiring tool trained on real CVs. The next topic covers **sources of bias**.
