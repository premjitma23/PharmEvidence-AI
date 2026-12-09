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

1. **Verify Live Tool Availability (Mandatory Pre-Check)**
   - Inspect available tools in the current runtime and consult [`tools/README.md`](../../../tools/README.md).
   - Recognize that the PubMed, ClinicalTrials.gov, PubChem, and Web Search specifications in `tools/README.md` are **proposed only** unless live, working equivalents are explicitly present and verified in your active toolset.
   - **Never claim** an API or database was searched if no working tool executed the query.
2. **Plan the Hierarchical Search Path**
   - Follow [`references/source-guidelines.md`](../../../references/source-guidelines.md):
     - **Step A — Tertiary Sources:** Identify the appropriate official regulatory label (FDA DailyMed / EMA SmPC), clinical practice guidelines, and standard compendia (e.g., LactMed, AHFS, Lexicomp/Micromedex/BNF noting subscription requirements if applicable).
     - **Step B — Secondary Sources:** Map concepts to PubMed/MEDLINE (MeSH terms + free-text `[Title/Abstract]`), Cochrane Library, ClinicalTrials.gov, and PubChem (for chemical/salt/physicochemical queries only).
     - **Step C — Primary Literature:** Define study-design filters aligned with the question (e.g., RCTs for efficacy, cohort/case-control/pharmacovigilance for rare ADRs, PK studies for organ impairment or DDIs).
3. **Construct Transparent Search Queries**
   - Build explicit Boolean queries (`AND`, `OR`, parentheses, truncation where appropriate) pairing controlled vocabulary (e.g., MeSH headings clearly labeled as *proposed MeSH terms to verify* if PubMed is not connected) and keywords/synonyms (generic name, salt forms, drug class).
   - Specify inclusion/exclusion criteria (population, date window, language, publication types).
4. **Execute or Delegate Retrieval Honestly**
   - **If verified search tools ARE connected in runtime:** Execute the searches, log exact queries, dates, and result counts, and capture only directly observed records (PMIDs, NCT IDs, URLs, abstracts/labels).
   - **If live search tools are NOT connected (current default in this repo):**
     - State clearly: *"Live external search tools (PubMed, ClinicalTrials.gov, PubChem, Web Search) are not connected in this environment."*
     - Provide the ready-to-run search strings and target sources for the user.
     - Analyze any source text, abstracts, or full-text documents the user pastes or places in the workspace.
5. **Document Search Audit Trail & Gaps**
   - Record what was searched or reviewed, what sources remain inaccessible (e.g., paywalled compendia or missing full texts), and distinguish **verified retrieved records** from **unsearched/unavailable sources**.

## Required Resources

- [`AGENTS.md`](../../../AGENTS.md) — Rules on tool honesty, zero fabrication, and verified vs. unavailable distinction.
- [`references/source-guidelines.md`](../../../references/source-guidelines.md) — Source hierarchy and database selection rules.
- [`tools/README.md`](../../../tools/README.md) — Current status (proposed/not connected) and intended interfaces of search tools.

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
