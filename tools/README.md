# PharmEvidence AI — Proposed Tools Specification

> **IMPORTANT STATUS NOTICE:**
> The tools described in this document are **PROPOSED SPECIFICATIONS ONLY**.
> No live API clients, MCP servers, or executable search scripts are currently implemented or connected in this repository.
>
> **Agent Rule:** Do **not** claim that any of these tools are connected, executed, or returning live data unless an active tool in the current runtime environment actually performs the query and returns verifiable output.

---

## Overview

To automate evidence retrieval within the Drug Information Service (DIS) workflow, PharmEvidence AI proposes four external integration tools aligned with [`references/source-guidelines.md`](../references/source-guidelines.md). Until these tools are built and connected, the agent must either rely on user-supplied documents/text or provide structured search queries for the user to run manually.

---

## 1. PubMed Search & Retrieval Tool (Proposed)

- **Status:** `Planned / Not Connected`
- **Target Service:** NCBI Entrez Programming Utilities (E-utilities: `esearch`, `efetch`, `esummary`) and PubMed Central (PMC) Open Access subset where available.
- **Purpose:** Search peer-reviewed biomedical literature using MeSH terms, keywords, field tags (`[Title/Abstract]`, `[MeSH Terms]`), and publication-type filters; retrieve structured metadata (PMID, DOI, authors, journal, publication year) and abstracts/full-text XML when open access.
- **Proposed Inputs:**
  - `query` (string): Boolean search string with MeSH/keywords.
  - `max_results` (integer): Maximum records to return.
  - `filters` (object, optional): Date range, article types (e.g., Randomized Controlled Trial, Systematic Review, Practice Guideline), language.
- **Proposed Outputs:**
  - List of article records containing `pmid`, `doi`, `title`, `authors`, `journal`, `pub_date`, `publication_types`, `abstract`, and `pmc_fulltext_available` flag.
- **DIS Use Cases:** Primary literature identification, systematic review discovery, ADR case report retrieval.
- **Implementation & Safety Notes:**
  - Respect NCBI rate limits (3 requests/sec without API key; 10 requests/sec with API key).
  - Clearly distinguish abstract-only retrieval from full-text inspection.

---

## 2. ClinicalTrials.gov Tool (Proposed)

- **Status:** `Planned / Not Connected`
- **Target Service:** ClinicalTrials.gov REST API v2 (`/api/v2/studies`, `/api/v2/studies/{nctId}`).
- **Purpose:** Retrieve registered clinical trial protocols, recruitment status, study design, eligibility criteria, interventions, primary/secondary outcomes, and posted results.
- **Proposed Inputs:**
  - `condition` / `intervention` / `query` (strings)
  - `nct_id` (string, optional): Direct lookup by NCT identifier.
  - `status` (array, optional): e.g., `RECRUITING`, `COMPLETED`, `TERMINATED`.
  - `phase` (array, optional): e.g., `PHASE2`, `PHASE3`, `PHASE4`.
- **Proposed Outputs:**
  - Trial records including `nct_id`, `brief_title`, `overall_status`, `phase`, `study_type`, `eligibility_criteria`, `interventions`, `primary_outcomes`, `has_results`, and `results_summary` (if posted).
- **DIS Use Cases:** Checking pipeline/investigational therapies, verifying ongoing trials for off-label indications, identifying unpublished or terminated trials (publication bias check).
- **Implementation & Safety Notes:**
  - Registry entries without posted peer-reviewed outcomes must be labeled as ongoing/unverified efficacy data.

---

## 3. PubChem Tool (Proposed)

- **Status:** `Planned / Not Connected`
- **Target Service:** NCBI PubChem PUG-REST API (`/rest/pug/...`) and PUG-View API for structured annotations.
- **Purpose:** Retrieve verified chemical identifiers, molecular formula/weight, physicochemical properties (e.g., logP, pKa where annotated, solubility), salt forms, and links to pharmacology/toxicology/regulatory records.
- **Proposed Inputs:**
  - `identifier` (string): Drug name (generic/brand synonym), CID, SMILES, or InChIKey.
  - `namespace` (enum): `name`, `cid`, `inchikey`.
- **Proposed Outputs:**
  - `cid`, `iupac_name`, `molecular_formula`, `molecular_weight`, `canonical_smiles`, `inchikey`, `synonyms`, and curated PUG-View property/safety sections.
- **DIS Use Cases:** Verifying salt forms and molecular weights, checking chemical/physicochemical properties relevant to formulation/compounding or stability inquiries, disambiguating drug synonyms.
- **Implementation & Safety Notes:**
  - PubChem is a chemical/bioactivity resource, **not** a clinical dosing reference; never derive clinical dosing from PubChem records.

---

## 4. Web Search Tool (Proposed)

- **Status:** `Planned / Not Connected`
- **Target Service:** Domain-scoped web search and page fetcher (prioritizing authoritative regulatory and clinical guideline domains such as `dailymed.nlm.nih.gov`, `accessdata.fda.gov`, `ema.europa.eu`, `ncbi.nlm.nih.gov/books/NBK501922/` [LactMed], `who.int`, and recognized clinical society domains).
- **Purpose:** Locate official regulatory drug labels (FDA Prescribing Information, EMA SmPC), regulatory safety communications (FDA Drug Safety Communications, MHRA alerts), and publicly accessible clinical practice guidelines.
- **Proposed Inputs:**
  - `query` (string): Focused search query.
  - `allowed_domains` (array, optional): Whitelist of trusted regulatory/guideline domains.
- **Proposed Outputs:**
  - Ranked URLs, titles, retrieval timestamps, and extracted text snippets or full page text for direct verification.
- **DIS Use Cases:** Checking current boxed warnings, REMS requirements, official approved dosing/renal adjustments in DailyMed/SmPC, and recently published society guidelines.
- **Implementation & Safety Notes:**
  - Restrict or prioritize authoritative medical/regulatory domains to avoid unvetted consumer blogs or promotional material.
  - Always capture retrieval date/version for dynamic web documents.

---

## Current Workaround (Without Live Tools)

While these tools remain unimplemented:
1. **Use `literature-search`** to build transparent, ready-to-run search strings (for PubMed, ClinicalTrials.gov, DailyMed, etc.).
2. **Ask the user** to paste relevant label sections, abstracts, full-text excerpts, or guidelines into the workspace or chat.
3. **Analyze and appraise** only the verified information provided, explicitly documenting what could not be retrieved or verified.
