# PharmEvidence AI — Proposed Tools Specification

> **IMPORTANT STATUS NOTICE:**
> The tools described in this document are **PROPOSED SPECIFICATIONS ONLY**.
> No live API clients, MCP servers, or executable search scripts are currently implemented or connected in this repository.
>
> **Agent Rule:** Do **not** claim that any of these tools are connected, executed, or returning live data unless an active tool in the current runtime environment actually performs the query and returns verifiable output.

---

## Overview

To automate evidence retrieval within the Drug Information Service (DIS) workflow, PharmEvidence AI defines seven planned external integration tools aligned with [`references/source-guidelines.md`](../references/source-guidelines.md):

- **Existing Planned Tools (4):** `pubmed-search`, `clinicaltrials-search`, `pubchem-search`, `web-search`
- **Newly Designed Tertiary Tools (3):** `uptodate-search`, `lexidrug-search`, `mims-search`

All seven tools are currently **`Planned / Not Connected`**. Until authorized tools are implemented and verified in the active runtime, the agent must either rely on authorized user-supplied documents/excerpts or provide structured search queries for the user to run manually.

---

## Existing Planned Tools (Preserved)

### 1. `pubmed-search` — PubMed Search & Retrieval Tool (Proposed)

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

### 2. `clinicaltrials-search` — ClinicalTrials.gov Tool (Proposed)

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

### 3. `pubchem-search` — PubChem Tool (Proposed)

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

### 4. `web-search` — Web Search Tool (Proposed)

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

## Newly Designed Tertiary Drug Information Tools (`Planned / Not Connected`)

> **Licensing & Authorization Requirement:**
> The three tools below target commercial, subscription-gated tertiary databases. Any future implementation **must** use officially licensed APIs, enterprise institutional connectors, or vendor-approved MCP integrations with valid credentials. Web scraping, credential sharing, paywall circumvention, and mock data generation are strictly prohibited.

---

### 5. `uptodate-search` (Planned / Not Connected)

1. **Tool Name:** `uptodate-search` *(Status: `Planned / Not Connected`)*
2. **Description:** Queries UpToDate clinical decision support topics to retrieve peer-reviewed point-of-care disease management summaries, therapeutic comparisons, and graded clinical recommendations when authorized institutional or API access is provisioned.
3. **Input Parameters:**
   - `query` (string, required): Clinical topic, condition, or therapeutic question keywords.
   - `population_scope` (enum, optional): `adult`, `pediatric`, `neonatal`, `pregnancy_lactation`, `all`.
   - `section_filter` (array of strings, optional): Specific sections to target (e.g., `summary_and_recommendations`, `treatment`, `adverse_effects`).
   - `max_results` (integer, optional, default `5`): Maximum number of matching topics to return.
4. **Operation:**
   - Validates that an active, licensed UpToDate integration token/session is present.
   - Submits the scoped clinical query to the authorized UpToDate endpoint.
   - Filters returned topics by population scope and requested sections.
   - Extracts topic metadata, last-updated/literature-review dates, graded recommendations (where provided), and licensed summary excerpts without fabricating missing text.
5. **Data Source and Technology:**
   - **Data Source:** UpToDate (Wolters Kluwer Health) clinical knowledge base.
   - **Technology:** Official licensed Wolters Kluwer / UpToDate Enterprise API or institutionally authorized MCP server over HTTPS with OAuth 2.0 / SAML institutional token authentication (no unauthorized HTML scraping).
6. **Output Specification:**
   - Structured JSON object containing:
     - `status` (`"success"` | `"error"` | `"not_connected"`)
     - `source`: `"UpToDate"`
     - `retrieved_at` (ISO-8601 timestamp)
     - `results`: array of `{ topic_id, topic_title, authors, section_title, summary_excerpt, recommendation_grade, literature_current_through, last_updated_date, canonical_url, access_scope }`
     - `access_notice` (subscription/licensing attribution).
7. **Error Handling:**
   - `ERR_NOT_CONNECTED` / `401 Unauthorized` / `403 Forbidden`: Return structured error indicating no active UpToDate license/API connection; instruct the agent to disclose the access limitation and request authorized user-provided excerpts instead.
   - `429 Too Many Requests` / `503 Service Unavailable`: Apply exponential backoff with bounded retries; report timeout/unavailable status without substituting cached guesses.
   - `EMPTY_RESULTS`: Return empty `results` array and explicitly report no matching UpToDate topics found.

---

### 6. `lexidrug-search` (Planned / Not Connected)

1. **Tool Name:** `lexidrug-search` *(Status: `Planned / Not Connected`)*
2. **Description:** Retrieves structured drug monograph data from UpToDate Lexidrug (formerly Lexicomp)—including approved/off-label dosing, renal and hepatic adjustments, pediatric/neonatal dosing, contraindications, boxed warnings, IV compatibility, and drug-drug interactions—via an authorized API integration.
3. **Input Parameters:**
   - `drug_name` (string, required): Generic name, brand name, or drug identifier (e.g., RxCUI where supported).
   - `monograph_sections` (array of enums, optional): `dosing_adult`, `dosing_pediatric`, `renal_adjustment`, `hepatic_adjustment`, `warnings_precautions`, `adverse_reactions`, `pregnancy_lactation`, `iv_compatibility`, `drug_interactions`.
   - `interacting_drugs` (array of strings, optional): Co-administered drugs when querying pairwise interaction checks.
   - `patient_context` (object, optional): Non-identifying parameters (`age_group`, `renal_impairment_flag`) to narrow section retrieval.
4. **Operation:**
   - Verifies valid licensed Lexidrug API credentials prior to request execution.
   - Resolves the drug entity to its canonical Lexidrug monograph ID (flagging ambiguity if multiple salt forms or combination products exist).
   - Fetches only the requested monograph sections (or pairwise interaction records if `interacting_drugs` is supplied).
   - Returns exact verbatim/structured monograph fields alongside monograph revision dates.
5. **Data Source and Technology:**
   - **Data Source:** UpToDate Lexidrug (Wolters Kluwer Clinical Drug Information / Lexicomp).
   - **Technology:** Authorized Wolters Kluwer Clinical Drug Information REST API / licensed clinical decision support (CDS) connector or official MCP wrapper using authenticated API keys/OAuth tokens.
6. **Output Specification:**
   - Structured JSON object containing:
     - `status` (`"success"` | `"error"` | `"not_connected"`)
     - `source`: `"UpToDate Lexidrug"`
     - `retrieved_at` (ISO-8601 timestamp)
     - `drug_resolved`: `{ generic_name, monograph_id, salt_or_formulation }`
     - `sections`: map of requested section names to `{ content, dosing_units_verified, population_notes, last_updated_date }`
     - `interactions` *(if requested)*: array of `{ drug_pair, risk_rating, summary, management_note }`
     - `access_notice`.
7. **Error Handling:**
   - `ERR_NOT_CONNECTED` / `401` / `403`: Surface explicit license/connection error; instruct the agent never to guess dosing and to request authorized user-provided Lexidrug excerpts or fall back to verified regulatory labels.
   - `AMBIGUOUS_DRUG_ENTITY`: Return candidate formulations/salt forms for user/agent disambiguation rather than picking one silently.
   - `SECTION_NOT_AVAILABLE` / `404`: Explicitly return which requested monograph section was absent (e.g., no pediatric/renal data) rather than extrapolating.

---

### 7. `mims-search` (Planned / Not Connected)

1. **Tool Name:** `mims-search` *(Status: `Planned / Not Connected`)*
2. **Description:** Queries MIMS drug and prescribing databases for regional/local drug monographs, commercially available brand formulations, registered strengths, local indications, and regional safety/prescribing summaries under an authorized MIMS license.
3. **Input Parameters:**
   - `query` (string, required): Generic name, local brand name, or ATC/therapeutic class.
   - `country_region` (string, optional, default `"TH"`): Target MIMS regional edition (e.g., `TH` for Thailand, `SG`, `MY`, `PH`, `HK`) to reflect local product registration.
   - `sections` (array of enums, optional): `indications`, `dosage`, `administration`, `contraindications`, `special_precautions`, `adverse_reactions`, `drug_interactions`, `available_presentations`.
   - `max_results` (integer, optional, default `5`): Maximum monographs or product entries to return.
4. **Operation:**
   - Confirms valid authorized MIMS API/partner credentials and target regional edition.
   - Searches MIMS generic and local brand indexes for the specified `country_region`.
   - Retrieves structured prescribing summary fields and locally marketed presentation details (dosage forms, strengths, pack info) along with revision/publication dates.
5. **Data Source and Technology:**
   - **Data Source:** MIMS (Monthly Index of Medical Specialities) regional clinical drug database.
   - **Technology:** Official licensed MIMS API / enterprise healthcare integration endpoint (REST/JSON over HTTPS with vendor-issued API key or OAuth credentials); strictly prohibits unauthorized scraping of MIMS web portals.
6. **Output Specification:**
   - Structured JSON object containing:
     - `status` (`"success"` | `"error"` | `"not_connected"`)
     - `source`: `"MIMS"`
     - `region`: e.g., `"TH"`
     - `retrieved_at` (ISO-8601 timestamp)
     - `results`: array of `{ monograph_id, generic_name, brand_names, available_presentations, sections, monograph_type, last_updated_date, canonical_url }`.
7. **Error Handling:**
   - `ERR_NOT_CONNECTED` / `401` / `403`: Report lack of authorized MIMS integration clearly; instruct the agent to ask the user for authorized MIMS excerpts and clearly disclose the gap.
   - `REGION_NOT_SUPPORTED` / `PRODUCT_NOT_FOUND`: State explicitly that the product or regional formulation was not found in the queried MIMS edition without substituting unverified products.
   - `429` / `5xx` / Network Timeout: Return explicit transient-failure status and halt automated claims of retrieval.

---

## Current Workaround (Without Live Tools)

While all seven tools (`pubmed-search`, `clinicaltrials-search`, `pubchem-search`, `web-search`, `uptodate-search`, `lexidrug-search`, `mims-search`) remain `Planned / Not Connected`:
1. **Use `literature-search`** to select only the relevant information sources for the clinical question and build transparent, ready-to-run search strings (for PubMed, ClinicalTrials.gov, DailyMed, UpToDate, Lexidrug, MIMS, etc.).
2. **Ask the user** to supply authorized excerpts, monographs, label sections, abstracts, or full-text documents into the workspace or chat (stating source name and update/revision date when available).
3. **Appraise and report** only the verified information provided (`evidence-appraisal` → `dis-report`), explicitly documenting access limitations and what could not be retrieved or verified.
