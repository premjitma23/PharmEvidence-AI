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

PharmEvidence AI organizes every drug information inquiry into four sequential skills:

1. **[`question-analysis`](.agents/skills/question-analysis/SKILL.md)** — Classifies the DIS inquiry, extracts the true clinical question using the Modified Systematic Approach, screens for missing critical patient information, and builds a PICO/PEO or parameter framework.
2. **[`literature-search`](.agents/skills/literature-search/SKILL.md)** — Designs (and executes only when live tools are connected) a hierarchical **Tertiary → Secondary → Primary** search strategy aligned with [`references/source-guidelines.md`](references/source-guidelines.md).
3. **[`evidence-appraisal`](.agents/skills/evidence-appraisal/SKILL.md)** — Critically evaluates study design, bias, internal/external validity, statistical vs. clinical significance, and evidence gaps on directly retrieved or user-supplied materials.
4. **[`dis-report`](.agents/skills/dis-report/SKILL.md)** — Produces a structured DIS report clearly separating **Verified Evidence** from **Unavailable / Unverified Information**, listing verified citations and non-prescribing clinical considerations.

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

- **Proposed Tools Only:** [`tools/README.md`](tools/README.md) describes planned integrations for **PubMed**, **ClinicalTrials.gov**, **PubChem**, and **Web Search**, which are **not yet implemented or connected** in this repository.
- **Manual Evidence Supply Required Without Live Tools:** Until external tools or MCP servers are connected in your runtime, the agent will construct reproducible search strategies and ask you to paste relevant labels, abstracts, or full-text excerpts for appraisal and reporting.
- **Educational & Decision-Support Scope:** PharmEvidence AI does not replace institutional drug information centers, subscription tertiary compendia (e.g., Lexicomp, Micromedex), or licensed clinical judgment.
