# Knowing Your Audience

---

The spec is signed off. To keep everyone informed, the team emails the full document to three groups: the principal, the college IT team and the admissions staff.

Three very different replies come back.

The **principal** writes: *"I read the first page. How much will this cost, and how will I know it's working?"*

The **IT team** writes: *"Where will this run? What data does it read, and who can access it? None of that is in here."*

The **admissions staff** don't reply by email at all. One of them stops a team member in the corridor: *"Is this going to replace us?"*

The spec was complete. It answered every question about **what the assistant does**. But each group was reading it for a **different reason** — and the document did not speak to any of them directly.

Before presenting a spec, you need to know who you are presenting to.

---

## Same Facts, Different Questions

Think about a doctor explaining one diagnosis to three people:

- To the **patient**: *"What does this mean for me? Will it hurt? How long until I'm better?"*
- To **another doctor**: test results, medicine names and doses
- To the **insurance company**: the cost and whether the treatment is covered

The facts are the same. What each person needs from them is different. A good doctor does not hand all three the same report.

A spec works the same way. The facts do not change — but **what you emphasise** depends on who is listening.

---

## The Three Audiences for the Admissions Assistant

| | Principal | IT team | Admissions staff |
|---|---|---|---|
| **Role** | Decides and pays | Builds and runs it | Works alongside it every day |
| **Cares about** | Cost, results, the college's reputation | Data, security, hosting, how it connects | Their workload, their jobs, what changes for them |
| **Worried about** | Spending money on something that doesn't work | Data leaks, things breaking at 2 am | Being replaced, or blamed for its mistakes |
| **Wants from you** | A clear decision with numbers | Technical detail and constraints | Honest answers about what changes |
| **Level of detail** | Low — one page | High — every requirement | Medium — the parts that touch their work |

Notice the "Worried about" row. Every audience has a worry, even if they never say it out loud. If your presentation does not answer it, they will not hear anything else you say.

---

## One Requirement, Three Ways

Here is FR-05 from the spec:

```text
FR-05  Never promises or predicts admission.
```

Watch how the same requirement is explained to each audience:

**To the principal:**
*"The assistant will never tell an applicant they'll get in. A wrong promise from an official college assistant could become a complaint — or a news story. This rule protects the college's reputation."*

**To the IT team:**
*"FR-05 is a critical requirement. It needs a clear instruction to the model, examples of tricky questions like 'I got 58%, will I get in?', and acceptance criteria that must pass on every run, in all three languages."*

**To the admissions staff:**
*"If an applicant asks 'Will I get in?', the assistant explains the eligibility rule and sends them to you. You'll still handle those conversations — the assistant won't make promises you then have to take back."*

Same rule. Same facts. Three different reasons for it to matter.

---

## Four Questions to Ask Before You Present

Before preparing any presentation of a spec, answer these four questions about your audience:

**1 — What decision do they need to make?**
The principal decides whether to fund and launch it. The IT team decides how to build it. The admissions staff decide whether to trust it — and whether to work with it or around it.

**2 — What do they already know?**
The IT team knows what an API is. The principal may not. The admissions staff know the questions applicants ask better than anyone on the project team.

**3 — What are they worried about?**
Cost. Data. Jobs. Name it, and answer it early.

**4 — What do you need from them?**
A sign-off from the principal. Hosting and access from IT. From the admissions staff — the list of 20 most-asked questions, and a promise to keep the admissions page up to date.

---

## Don't Forget the Hidden Audience

There is a fourth group who will never see the spec: the **applicants** — and their parents.

They will not attend any presentation. But every decision in the spec affects them. When the principal asks *"Can we make replies shorter to save money?"* or IT asks *"Can we drop Tamil for the first version?"*, someone in the room should ask: **what does this mean for the applicant?**

Often, that someone has to be you.

---

## What the Team Does Differently

Instead of one email to everyone, the team plans three short conversations:

```text
PRINCIPAL         15 minutes · one page
                  Problem in numbers, cost, goals, risks,
                  and the decision needed

IT TEAM           45 minutes · the full spec
                  Requirements, constraints, data, privacy,
                  acceptance criteria, open questions

ADMISSIONS STAFF  30 minutes · the parts that touch their work
                  What the assistant will and won't answer,
                  how handovers work, what changes for them
```

The admissions staff meeting turns out to be the most useful of the three. The staff point out that applicants often ask about **hostel fees** — which are not on the admissions page at all. That becomes a new open question in the spec.

The people closest to the work often know things the spec missed.

---

## Common Slips

**One document for everyone**
It ends up too technical for some and too thin for others.

**Talking about features instead of what matters to them**
The principal does not need to hear about language models. They need to hear about results and risk.

**Ignoring the unspoken worry**
If the admissions staff think they are being replaced, they will not hear anything else.

**Only presenting, never listening**
Every audience can improve the spec — if you give them a chance.

---

## Quick Recap

- The same spec needs to be presented differently to different audiences
- For each audience, know their role, what they care about, what worries them and how much detail they need
- Explain the same requirement in terms of what matters to each listener
- Before presenting, ask: what decision do they make, what do they know, what worries them, and what do you need from them?
- Remember the hidden audience — the end users who will never see the spec
- Presenting is also a chance to listen — the people closest to the work often find gaps

> **Interview tip:** If asked how you communicate a technical spec to non-technical stakeholders, say you start by understanding each audience — the decision they make, what they already know and what they are worried about. Give an example of explaining the same requirement in three ways: business risk for a manager, technical detail for engineers, and what changes day to day for the people who use it. That shows you can make a spec useful to everyone, not just to other engineers.

---

## What Is Next

The team knows who they are presenting to. Now they need to decide **what to say, and in what order**. The next topic covers **structuring the presentation**.
