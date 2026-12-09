# PharmEvidence AI

**PharmEvidence AI** is a Drug Information Service (DIS) AI agent project designed to support **pharmacy students** and **pharmacists** with structured, transparent, evidence-based drug information workflows.

It combines strict clinical safety guardrails (`AGENTS.md`), modular DIS skills (`.agents/skills/`), pharmaceutical source standards (`references/source-guidelines.md`), and proposed external retrieval tool specifications (`tools/README.md`).

---

## Project Structure

```text
PharmEvidence-AI/
├── AGENTS.md
├── README.md
├── .agents/
│   └── skills/
│       ├── question-analysis/
│       │   └── SKILL.md
│       ├── literature-search/
│       │   └── SKILL.md
│       ├── evidence-appraisal/
│       │   └── SKILL.md
│       └── dis-report/
│           └── SKILL.md
├── references/
│   └── source-guidelines.md
└── tools/
    └── README.md
```

---

## Core DIS Workflow

PharmEvidence AI organizes drug information inquiries through the following agentic workflow, selecting only appropriate information sources for each clinical question (rather than querying every database indiscriminately):

```text
User Question
→ question-analysis
→ literature-search
→ Select Appropriate Information Sources
→ Retrieve Available Evidence Using Connected Tools or Authorized User-Provided Sources
→ evidence-appraisal
→ dis-report
→ Final DIS Response
```

Four modular skills power this workflow:

1. **[`question-analysis`](.agents/skills/question-analysis/SKILL.md)** — Classifies the DIS inquiry, extracts the true clinical question using the Modified Systematic Approach, screens for missing critical patient information, and builds a PICO/PEO or parameter framework.
2. **[`literature-search`](.agents/skills/literature-search/SKILL.md)** — Selectively identifies appropriate sources across the **Tertiary → Secondary → Primary** hierarchy (including regulatory labels, guidelines, **UpToDate**, **Lexidrug**, **MIMS**, PubMed, ClinicalTrials.gov, and PubChem) aligned with [`references/source-guidelines.md`](references/source-guidelines.md), and retrieves evidence only via verified connected tools or authorized user-provided excerpts.
3. **[`evidence-appraisal`](.agents/skills/evidence-appraisal/SKILL.md)** — Critically evaluates primary research, guidelines, and tertiary database entries (credibility, relevance, last-updated date, consistency with primary/guideline evidence, and limitations—without assuming tertiary sources automatically outrank other tiers).
4. **[`dis-report`](.agents/skills/dis-report/SKILL.md)** — Produces a structured DIS report clearly separating **Verified Evidence** from **Unavailable / Unverified Information**, listing verified citations (including source name, update/access dates, and access limitations for UpToDate, Lexidrug, and MIMS) and non-prescribing clinical considerations.

---

## Safety & Clinical Governance

As enforced in [`AGENTS.md`](AGENTS.md), PharmEvidence AI operates under strict clinical safety rules:

- **Zero Fabrication:** Never invent references, PMIDs, DOIs, NCT IDs, URLs, or research findings.
- **No Invented Dosages:** Only report dosages verified directly from retrieved authoritative labeling, guidelines, or user-provided compendia.
- **Verified vs. Unavailable Separation:** Explicitly distinguish directly verified facts from missing, paywalled, or unretrieved information.
- **Patient-Data Clarification:** Ask for missing critical patient details (e.g., age, weight, CrCl/eGFR, hepatic function, pregnancy/lactation, allergies, concomitant drugs) before interpreting patient-specific scenarios.
- **Decision-Support Only:** Never make autonomous prescribing decisions; all outputs support pharmacist and prescriber evaluation.
- **Tool Honesty:** Never claim external APIs are connected or queried unless verified working tools actually ran in the session.

---

## Installation & Usage

### Prerequisites

- An AI coding/agent environment that supports `AGENTS.md` project instructions and `.agents/skills/*/SKILL.md` skills (such as Antigravity or compatible agent harnesses).
- *(Optional, Future)* MCP servers or API scripts implementing the specifications in [`tools/README.md`](tools/README.md).

### Setup

1. Clone or copy the `PharmEvidence-AI/` directory into your workspace.
2. Open `PharmEvidence-AI/` as your active project root so the agent automatically discovers `AGENTS.md` and `.agents/skills/`.
3. No package installation (`npm`, `pip`, etc.) is required for the current documentation-and-skill framework.

### How to Use

Start a conversation with a DIS question, optionally stating whether you want a **pharmacist-level clinical summary** or a **pharmacy student educational walkthrough**.

**Example Prompts:**

- *Intake & Search Planning:*
  > "A prescriber asks whether vancomycin dosing needs adjustment for a hospitalized adult with fluctuating serum creatinine. Walk through question analysis and tell me what patient details and sources we need."
- *Appraisal & Report Using User-Supplied Literature:*
  > "Here is the FDA DailyMed excerpt and two PubMed abstracts on [Drug X] in lactation [paste text]. Appraise the evidence and generate a DIS report for a community pharmacist."

---

## Current Status & Limitations

- **Proposed Tools Only (`Planned / Not Connected`):** [`tools/README.md`](tools/README.md) defines specifications for four existing planned tools (`pubmed-search`, `clinicaltrials-search`, `pubchem-search`, `web-search`) and three newly planned tertiary tools (`uptodate-search`, `lexidrug-search`, `mims-search`). None of these seven tools are implemented or connected in this repository yet.
- **Authorized Access & Manual Evidence Supply:** Without live licensed integrations, the agent cannot directly query **UpToDate**, **Lexidrug**, or **MIMS** and must never bypass paywalls or copyright controls. Users with authorized access can paste excerpts/monographs (with source name and update/access date) for appraisal and reporting alongside public labels/abstracts.
- **Educational & Decision-Support Scope:** PharmEvidence AI does not replace institutional drug information centers, licensed tertiary clinical compendia, or licensed clinical judgment.
