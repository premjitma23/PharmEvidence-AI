---
name: literature-search
description: >-
  Design and execute transparent, hierarchical pharmaceutical literature searches
  across tertiary, secondary, and primary sources. Use after question-analysis to
  build reproducible search strategies (PubMed, ClinicalTrials.gov, PubChem,
  official drug labels/guidelines) while strictly verifying which tools are
  actually connected.
---

# Literature Search (DIS Evidence Retrieval Strategy)

## Objective

Develop and, where verified tools are available, execute a systematic, reproducible search following the **Tertiary → Secondary → Primary** DIS hierarchy—while maintaining complete transparency about tool connectivity and never fabricating search results or references.

## Required Input

- **Clarified Question Analysis Brief** from [`question-analysis`](../question-analysis/SKILL.md) (including DIS category, PICO/PEO or drug parameters, and patient context).
- **User-Provided Sources (optional):** Any drug labels, abstracts, PDFs, or excerpts supplied directly by the user.
- **Runtime Tool Inventory:** Verified awareness of which external search tools (if any) are actually connected in the active environment.

## Step-by-step Instructions

1. **Verify Live Tool Availability & Access Rights (Mandatory Pre-Check)**
   - Inspect available tools in the current runtime and consult [`tools/README.md`](../../../tools/README.md).
   - Recognize that the existing tools (`pubmed-search`, `clinicaltrials-search`, `pubchem-search`, `web-search`) and the newly designed tertiary tools (`uptodate-search`, `lexidrug-search`, `mims-search`) in `tools/README.md` are **Planned / Not Connected** unless live, authorized, working equivalents are explicitly verified in your active toolset.
   - **Authorized Access Rule:** Do **not** claim direct access to UpToDate, Lexidrug, MIMS, PubMed, ClinicalTrials.gov, or PubChem if no verified connected tool executed the query, and never attempt to bypass subscription paywalls or licensing restrictions.
2. **Select Appropriate Information Sources (Selective Routing)**
   - Following [`references/source-guidelines.md`](../../../references/source-guidelines.md), select only the sources appropriate to the specific question—do **not** search every database indiscriminately in every case:
     - **Step A — Tertiary Sources:**
       - **Official Regulatory Labels & Clinical Practice Guidelines:** FDA DailyMed, EMA SmPC, and recognized society guidelines for approved dosing, boxed warnings, and standard-of-care recommendations.
       - **UpToDate** *(requires authorized access or user-provided excerpt)*: Use for disease/clinical management synthesis, therapeutic comparisons, and graded clinical guidance.
       - **Lexidrug (UpToDate Lexidrug)** *(requires authorized access or user-provided excerpt)*: Use for detailed drug monographs, renal/hepatic dose adjustments, pediatric/geriatric dosing, IV compatibility, and drug-drug interactions.
       - **MIMS** *(requires authorized access or user-provided excerpt)*: Use for regional/APAC and Thailand product availability, registered dosage forms/strengths, and local prescribing summaries.
       - Other specialty references (e.g., LactMed) when applicable.
     - **Step B — Secondary Sources:** Map concepts to PubMed/MEDLINE (MeSH terms + free-text `[Title/Abstract]`), Cochrane Library, ClinicalTrials.gov, and PubChem (for chemical/salt/physicochemical queries only).
     - **Step C — Primary Literature:** Define study-design filters aligned with the question (e.g., RCTs for efficacy, cohort/case-control/pharmacovigilance for rare ADRs, PK studies for organ impairment or DDIs).
3. **Construct Transparent Search Queries**
   - Build explicit search terms or Boolean queries (`AND`, `OR`, parentheses, truncation where appropriate) pairing controlled vocabulary (e.g., MeSH headings clearly labeled as *proposed MeSH terms to verify* if PubMed is not connected) and keywords/synonyms (generic name, salt forms, drug class, topic/monograph keywords).
   - Specify inclusion/exclusion criteria (population, date window, language, publication types).
4. **Retrieve Available Evidence Honestly (Connected Tools or Authorized User-Provided Sources)**
   - **If verified, authorized tools ARE connected in runtime:** Execute the targeted searches, log exact queries, access dates, topic/monograph revision dates, and result counts, and capture only directly observed records (PMIDs, NCT IDs, URLs, abstracts/labels/authorized tertiary excerpts).
   - **If live direct access is NOT available (current default for `Planned / Not Connected` tools):**
     - State clearly which tools/databases are not connected (e.g., *"Direct access/API tools for UpToDate, Lexidrug, MIMS, PubMed, ClinicalTrials.gov, and PubChem are not connected in this environment"*).
     - Provide ready-to-run search strategies/terms for the user to execute in their licensed or public databases.
     - **Accept Authorized User-Provided Data:** Invite the user to paste or provide authorized excerpts/monographs from **UpToDate**, **Lexidrug**, **MIMS**, regulatory labels, or PubMed abstracts/full texts, and analyze only what is explicitly provided—recording the exact source name and any stated update/revision date.
5. **Document Search Audit Trail & Access Gaps**
   - Record which sources were selected and why, what was actually retrieved or user-supplied, what remains inaccessible due to lack of subscription/tool connection, and distinguish **verified retrieved/user-provided records** from **unsearched/unavailable sources**.

## Required Resources

- **Core Governance & Tool Specs:**
  - [`AGENTS.md`](../../../AGENTS.md) — Rules on tool honesty, authorized tertiary access, zero fabrication, and verified vs. unavailable distinction.
  - [`references/source-guidelines.md`](../../../references/source-guidelines.md) — Source hierarchy and database selection rules.
  - [`tools/README.md`](../../../tools/README.md) — Current status (`Planned / Not Connected`) and specifications for `pubmed-search`, `clinicaltrials-search`, `pubchem-search`, `web-search`, `uptodate-search`, `lexidrug-search`, and `mims-search`.
- **Tertiary Sources (Subscription / Authorized Access or User-Provided Excerpts):**
  - **UpToDate** — Point-of-care clinical topic synthesis and treatment recommendations.
  - **Lexidrug** — Comprehensive drug monographs, dosing, renal/hepatic adjustments, DDIs, and IV compatibility.
  - **MIMS** — Regional/local drug monographs, registered formulations/strengths, and prescribing information.
  - Official Regulatory Labels & Guidelines (e.g., FDA DailyMed, EMA SmPC, IDSA/WHO/specialty guidelines) and specialty references (e.g., LactMed).

## Expected Output

A **Literature Search Record** containing:
1. **Tool & Access Status Statement** (explicitly confirming which sources were actually queried vs. not connected)
2. **Targeted Tertiary Sources** (recommended or reviewed labels, guidelines, compendia)
3. **Reproducible Secondary/Primary Search Strategy** (exact Boolean strings, keywords, filters, inclusion/exclusion criteria)
4. **Verified Retrieved / User-Supplied Evidence Log** (exact citations, identifiers, and retrieval scope: full-text vs. abstract vs. none retrieved yet)
5. **Access Gaps & Next Steps** (requests for full-text/user-provided sources if live retrieval is unavailable)

## Quality Criteria

- Zero fabricated PMIDs, DOIs, NCT numbers, URLs, or study titles.
- Zero false claims of API connectivity or executed live searches.
- Search logic follows the Tertiary → Secondary → Primary progression from `references/source-guidelines.md`.
- Boolean queries and filters accurately reflect the PICO/PEO from `question-analysis` and are immediately usable by a pharmacist or pharmacy student.
