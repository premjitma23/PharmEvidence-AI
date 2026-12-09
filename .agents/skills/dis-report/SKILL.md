---
name: dis-report
description: >-
  Compile a formal, structured Drug Information Service (DIS) response report
  from verified question analysis, literature search, and critical appraisal.
  Use as the final stage of the DIS workflow to present evidence-graded answers,
  unavailable information, clinical caveats, and verified references.
---

# DIS Report (Structured Drug Information Response)

## Objective

Deliver a clear, clinically responsible, and well-referenced Drug Information Service (DIS) report tailored to pharmacy students or pharmacists—strictly separating verified evidence from unavailable information and avoiding autonomous prescribing decisions.

## Required Input

- **Question Analysis Brief** from [`question-analysis`](../question-analysis/SKILL.md).
- **Literature Search Record** from [`literature-search`](../literature-search/SKILL.md).
- **Evidence Appraisal Summary** from [`evidence-appraisal`](../evidence-appraisal/SKILL.md).
- **Audience Preference:** Pharmacist (concise clinical synthesis) or Pharmacy Student (includes methodological/educational rationale).

## Step-by-step Instructions

1. **Perform Pre-Report Safety & Verification Audit**
   - Confirm that **every** reference, statistic, and dosage in the draft comes directly from verified tool output or user-provided sources in the session.
   - Confirm that **no** unverified APIs or search runs are claimed.
   - Confirm whether critical patient parameters are still missing; if so, place them prominently under **Missing Critical Patient Information** and withhold patient-specific dosing or therapy conclusions that depend on them.
2. **Draft the Executive Summary / Direct Answer**
   - Provide a concise, evidence-bound answer to the clarified DIS question.
   - If evidence is insufficient, conflicting, or unretrieved due to missing tools/sources, state that plainly up front rather than guessing.
3. **Structure the Body of the DIS Report**
   - **Clarified Question & Patient Context:** Restate the clinical question, DIS category, and known vs. missing patient factors.
   - **Search Strategy & Source Status:** Summarize the search approach (`Tertiary → Secondary → Primary`), explicitly noting whether tools were live or if the report relies on user-supplied sources.
   - **Verified Evidence Synthesis:** Summarize findings directly supported by retrieved/provided sources, organized by source tier or clinical theme. Include exact dosing/PK data *only* when directly verified, naming the exact source and population.
   - **Critical Appraisal & Limitations:** Summarize key strengths, biases, sample/endpoint constraints, abstract-only limitations, and external validity caveats.
   - **Unavailable / Unverified Information:** Explicitly list clinical details, full texts, subscription compendia, or patient-specific data that could not be verified.
4. **Add Clinical Considerations (Non-Prescribing Framing)**
   - Outline monitoring parameters, safety considerations, or discussion points for the healthcare team.
   - Use decision-support framing (e.g., *"Evidence supports considering...", "Requires verification of renal function and prescriber/pharmacist evaluation before any regimen change"*). Never issue autonomous prescribing directives.
   - For **pharmacy students**, include a brief educational note explaining *why* specific source tiers or appraisal criteria drove the conclusion.
5. **Compile Verified References (Including UpToDate, Lexidrug, and MIMS Rules)**
   - List **only** sources actually inspected via verified connected tools or explicitly provided by the user in the session.
   - For **UpToDate**, **Lexidrug**, and **MIMS**, always include:
     - **Exact Source Name** (e.g., `UpToDate`, `UpToDate Lexidrug`, `MIMS`) and topic/monograph title if present in the source material.
     - **Date of Access and/or Last-Updated Date** whenever available in the retrieved or user-supplied material (explicitly note *"Update date not provided"* if absent—never guess a date).
     - **Access & Retrieval Scope / Limitations** (e.g., *Authorized user-provided excerpt; no direct API connection available in runtime*).
   - For primary/secondary/regulatory sources, clearly mark retrieval scope (e.g., *Abstract only*, *Official label text reviewed*, *User-provided excerpt*).
   - **Never fabricate** bibliographic metadata, authors, topic revision dates, URLs, PMIDs, DOIs, or citations.

## Required Resources

- [`AGENTS.md`](../../../AGENTS.md) — Core safety rules, tertiary source governance, non-prescribing stance, and reporting standards.
- [`references/source-guidelines.md`](../../../references/source-guidelines.md) — Citation and verification rules.
- [`tools/README.md`](../../../tools/README.md) — Tool status disclosure alignment.

## Expected Output

A complete **PharmEvidence AI DIS Report** with the following sections:
1. **Header & Metadata** (Clarified Question, DIS Category, Target Audience, Report Status: Complete vs. Pending Missing Data/Sources)
2. **Executive Summary**
3. **Patient Context & Missing Critical Information** *(if applicable)*
4. **Search & Source Transparency Statement** *(including selected sources and access limitations for UpToDate, Lexidrug, MIMS, or unconnected APIs)*
5. **Verified Evidence & Critical Appraisal**
6. **Unavailable / Unverified Information & Limitations**
7. **Clinical Considerations & Next Steps** *(decision-support only; no autonomous prescribing)*
8. **Verified References** *(with source name, update/access date when available, and access limitations)*

## Quality Criteria

- Zero fabricated citations, bibliographic details, topic revision dates, PMIDs, DOIs, NCT numbers, URLs, or dosages.
- UpToDate, Lexidrug, and MIMS citations accurately reflect source name, available update/access dates, and access limitations without claiming unauthorized/unconnected direct access.
- Explicit visual separation between **Verified Evidence** and **Unavailable / Unverified Information**.
- Missing critical patient data are clearly requested when relevant.
- Language strictly reflects decision-support for pharmacists/students rather than autonomous prescribing.
- Tool limitations (e.g., `Planned / Not Connected` tools in `tools/README.md`) are accurately disclosed if no live search ran.
