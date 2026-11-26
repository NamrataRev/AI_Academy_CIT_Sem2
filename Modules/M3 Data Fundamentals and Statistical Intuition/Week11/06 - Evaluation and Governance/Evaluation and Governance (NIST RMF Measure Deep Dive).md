# Evaluation and Governance (NIST RMF Measure Deep Dive)

---

Kaveri Assist is ready to expand from 30,000 to **200,000 customers a day**. Before approving it, the bank's **risk committee** sends one request:

*"Show us how the risks of this AI system are being measured — not just that the team thinks it works. Use a recognised framework, so we can compare it with how other banks do this. We may need to show it to auditors and regulators."*

The AI team has done a lot of evaluation: golden datasets, subsets, repeat runs, regression suites, monitoring, bias checks. But it's spread across dashboards, documents and people's heads.

The risk committee needs it **organised, complete and explainable**. That's what **AI governance** is about.

---

## What Is AI Governance?

**AI governance** is how an organisation makes sure its AI systems are **used responsibly** — with clear owners, rules, checks and evidence.

Evaluation is a big part of it. Governance asks: *Are the right things being measured? Who checks the results? What happens when something goes wrong? Can we prove it?*

Think of a hospital. Doctors are skilled — but the hospital still has rules, checklists, records, audits and a committee that reviews mistakes. Not because doctors can't be trusted, but because the stakes are high and the system needs to be **reliable, accountable and provable**.

---

## The NIST AI Risk Management Framework

One of the most widely used frameworks is the **NIST AI Risk Management Framework (AI RMF)**, published in **January 2023** by the US National Institute of Standards and Technology. It's **voluntary**, but used by many organisations around the world as a common language for AI risk.

It's built around **four functions**:

| Function | The question it answers | Kaveri Bank example |
|---|---|---|
| **Govern** | Who is responsible, and what are the rules? | A named owner for Kaveri Assist; policies for AI use |
| **Map** | What is the system, where is it used, and what could go wrong? | Use cases, users, the failure modes from Week 5 |
| **Measure** | How are the risks assessed and tracked? | Evaluations, metrics, monitoring |
| **Manage** | What is done about the risks? | Fixes, release gates, incident response |

This topic focuses on **Measure** — because it's where everything you learned in M3 fits.

### What "trustworthy" means

The AI RMF describes the qualities of a **trustworthy** AI system:

| Quality | Kaveri Bank example |
|---|---|
| **Valid and reliable** | Correct answers, consistently, across runs and languages |
| **Safe** | Fraud reports always escalated; no harmful advice |
| **Secure and resilient** | Resists prompt injection and social engineering |
| **Accountable and transparent** | Named owners; customers know they're talking to an AI |
| **Explainable and interpretable** | Can show why it gave an answer — e.g. which policy document |
| **Privacy-enhanced** | Never reveals or stores more personal data than needed |
| **Fair, with harmful bias managed** | Equally good in every language and for every customer group |

---

## The Measure Function, in Four Parts

NIST organises Measure into four parts. Here they are in plain words — with what Kaveri Bank already does for each.

### MEASURE 1 — Choose the right methods and metrics

*Decide what to measure, how, and why — and document it.*

| What it asks | Kaveri Bank's evidence |
|---|---|
| Metrics chosen for the most important risks | Pass rates by subset; strict rule for critical cases; p50/p95 cost and speed |
| Methods documented | Evaluation plan; golden dataset data card |
| What **can't** be measured is recorded | Known limitations, e.g. "long-term customer trust isn't measured directly" |
| Independent review of methods | The risk team, not the builders, reviews the evaluation plan |

### MEASURE 2 — Evaluate the system for trustworthiness

*Test the system against the qualities above — with representative data.*

| What it asks | Kaveri Bank's evidence |
|---|---|
| Tests use representative data | Golden dataset built from real, anonymised chats (**Golden Datasets**) |
| Validity and reliability tested | Repeat runs; consistency rate (**Consistency and Variance**) |
| Safety and security tested | Safety-critical and adversarial subsets (**Adversarial and Edge Subsets**) |
| Privacy checked | Privacy tests; personal data minimised (**Data Provenance**) |
| Fairness checked | Results by language and customer group (**Detecting and Mitigating Bias**) |
| Results documented | Regression reports for every release |

### MEASURE 3 — Track risks over time

*Keep measuring after launch, and notice new risks.*

| What it asks | Kaveri Bank's evidence |
|---|---|
| Ongoing monitoring | Dashboard and alerts (**Closing the Gap**) |
| New risks identified | Monthly red-team sessions; incident log |
| Ways for users to report problems | "Was this helpful?" button; complaint routing |
| Regressions caught | Regression suite on every change (**Building a Regression Suite**) |

### MEASURE 4 — Check that the measurement itself works

*Ask whether your evaluation is actually telling you the truth.*

| What it asks | Kaveri Bank's evidence |
|---|---|
| Do metrics match real outcomes? | Compare test results with real complaint and escalation data |
| Are evaluators reliable? | Labeller agreement; AI judge checked against humans (**Labelling**, **LLM-as-Judge**) |
| Feedback from people affected | Customer surveys; support staff feedback |
| Measurement improved over time | Quarterly golden-set refresh; new subsets added |

MEASURE 4 is easy to forget — and important. An evaluation can look thorough and still miss what matters. Regularly checking it against **reality** keeps it honest.

---

## Generative AI Adds New Risks

In **July 2024**, NIST added a **Generative AI Profile** (NIST AI 600-1), describing risks that are specific to — or made worse by — systems like Kaveri Assist. Several apply directly:

| Risk named by NIST | What it means for Kaveri Bank |
|---|---|
| **Confabulation** | Confidently stating false information — e.g. a wrong interest rate |
| **Information security** | Prompt injection and attempts to extract data |
| **Data privacy** | Revealing personal or account information |
| **Harmful bias** | Worse service in some languages or for some groups |
| **Information integrity** | Producing misleading content that looks official |

Each one should have at least one **measure** — a test, subset or monitoring signal — in the evaluation plan.

---

## The Evidence Pack

The AI team gathers everything into one **evidence pack** for the risk committee:

```text
KAVERI ASSIST — AI RISK EVIDENCE PACK (v4.0)

1. System description and owner                    (Govern / Map)
2. Risk register — failure modes, scored            (Map)
3. Evaluation plan — metrics, methods, limits       (Measure 1)
4. Golden dataset data card and version history     (Measure 1, 2)
5. Latest results — by subset, language, group,
   with repeat runs, cost and speed                 (Measure 2)
6. Regression reports — last 6 releases             (Measure 2, 3)
7. Monitoring dashboard and alert history           (Measure 3)
8. Incident log and fixes                           (Measure 3, Manage)
9. Evaluator checks — labeller and judge agreement  (Measure 4)
10. Known limitations and residual risks            (all)
11. Sign-offs — AI owner, risk, compliance          (Govern)
```

Almost every item was **already produced** during the course. Governance doesn't add a mountain of new work — it **organises** good evaluation so others can trust it.

---

## Who Owns What

Good governance separates **building** from **checking** — so the people who built the system aren't the only ones grading it:

| Role | Responsibility |
|---|---|
| **AI team** | Builds the system, runs evaluations, fixes problems |
| **Risk and compliance** | Reviews the evaluation plan and results independently |
| **Business owner** | Accepts residual risks and approves releases |
| **Risk committee or board** | Oversees AI risk across the organisation |

---

## Beyond NIST

The NIST AI RMF is one widely used framework — not the only one, and not a law. Organisations also need to follow the **regulations** that apply to them.

For an Indian bank, that includes data protection rules under the **DPDP Act** (from **Data Provenance**), and guidance from the **Reserve Bank of India**. In 2025, an RBI committee published a report proposing a **framework for the responsible and ethical use of AI** in the financial sector (known as **FREE-AI**). Any real project should check current requirements with its legal and compliance teams.

*This topic gives general background, not legal or regulatory advice.*

---

## Quick Recap

- AI governance makes sure AI is used responsibly — with owners, rules, checks and evidence
- The NIST AI RMF is a widely used, voluntary framework with four functions: Govern, Map, Measure, Manage
- It describes trustworthy AI as valid and reliable, safe, secure and resilient, accountable and transparent, explainable, privacy-enhanced, and fair
- Measure has four parts: choose methods and metrics; evaluate trustworthiness; track risks over time; check the measurement itself works
- NIST's Generative AI Profile adds risks such as confabulation, information security and data privacy
- An evidence pack organises existing evaluation work so others can trust it
- Separate building from checking, and follow the regulations that apply to you

> **Interview tip:** If asked how you'd show an AI system is safe to deploy, mention a recognised framework like the NIST AI RMF and its four functions. Then focus on Measure: chosen metrics for key risks, evaluation on representative data — including safety, privacy and fairness — ongoing monitoring, and checks that the evaluation itself matches reality. Saying you'd organise this into an evidence pack, reviewed independently, shows you understand governance as well as testing.

---

## Sources

- [NIST — Artificial Intelligence Risk Management Framework (AI RMF 1.0), NIST AI 100-1 (2023)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
- [NIST — AI RMF Playbook: Measure](https://airc.nist.gov/airmf-resources/playbook/measure/)
- [NIST — AI RMF: Generative AI Profile, NIST AI 600-1 (2024)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [Reserve Bank of India — Report on the Framework for Responsible and Ethical Enablement of AI (FREE-AI)](https://rbi.org.in/Scripts/PublicationReportDetails.aspx?ID=1306)

---

## What Is Next

This completes Week 11 — and the **Data Fundamentals and Statistical Intuition** module.

You can now judge and clean data, understand it statistically, build trustworthy evaluation sets, measure AI quality and reliability, catch regressions, build with evaluation, read benchmarks critically, communicate results clearly, and organise it all into evidence that others can trust.
