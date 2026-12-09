# Pharmaceutical Information Source Guidelines

This document defines the reliability hierarchy, evaluation criteria, and verification rules for pharmaceutical information used by **PharmEvidence AI**.

---

## 1. The Traditional DIS Source Hierarchy

In Drug Information Services (DIS), information retrieval follows a structured **Tertiary → Secondary → Primary** progression to balance efficiency, clinical consensus, and evidentiary depth.

### 1.1 Tertiary Sources (Background, Consensus & Standard Labeling)

Tertiary sources synthesize, condense, and organize primary literature and clinical standards. Start here for established facts, standard pharmacokinetics, approved indications, and guideline-directed therapy.

- **Official Regulatory Drug Labeling**
  - **FDA DailyMed / Prescribing Information (US):** Official product labeling, boxed warnings, approved indications, dosing, contraindications, and clinical pharmacology.
  - **EMA Summary of Product Characteristics (SmPC) (EU) / Local National Formularies:** Regional regulatory labeling and safety updates.
- **Clinical Practice Guidelines**
  - Peer-reviewed guidelines from recognized professional bodies (e.g., IDSA, ACC/AHA, ADA, KDIGO, ESC, GOLD, NCCN).
- **Authoritative Drug Compendia & Reference Texts** *(Note: many require institutional subscriptions)*
  - **Clinical Pharmacology & Drug Monographs:** Lexicomp (UpToDate Lexidrug), Micromedex, AHFS Drug Information, British National Formulary (BNF), Martindale.
  - **Specialty References:** LactMed (drugs and lactation; freely accessible via NCBI), Briggs *Drugs in Pregnancy and Lactation*, Trissel's / King Guide (IV compatibility and stability), Stockley's Drug Interactions, Dipiro's *Pharmacotherapy: A Pathophysiologic Approach*.

### 1.2 Secondary Sources (Indexing, Abstracting & Trial Registries)

Secondary sources index primary literature and clinical studies so you can locate recent, specific, or emerging evidence not yet reflected in tertiary references.

- **PubMed / MEDLINE (NCBI):** Primary biomedical bibliographic database for peer-reviewed articles, systematic reviews, and MeSH-indexed literature.
- **Cochrane Library:** High-rigor systematic reviews and meta-analyses (CDSR) and controlled trials register (CENTRAL).
- **ClinicalTrials.gov:** Public registry of ongoing, completed, and terminated clinical trials, study protocols, eligibility criteria, and posted summary results.
- **Embase / Scopus / Web of Science:** Broad biomedical and pharmacological indexing *(subscription-based; useful when searching European journals or broader conference abstracts)*.
- **PubChem (NCBI):** Open chemical and pharmacological database for molecular structures, identifiers (CID, InChIKey), physicochemical properties, and linked bioactivity/safety annotations.

### 1.3 Primary Sources (Original Research & Case Reports)

Primary literature reports original research data and must be critically appraised before clinical application.

- **Experimental Studies:** Randomized Controlled Trials (RCTs) — highest standard for therapeutic efficacy comparisons (parallel, crossover, non-inferiority, equivalence).
- **Observational Studies:** Prospective/retrospective cohort studies, case-control studies, cross-sectional studies, pharmacovigilance database analyses — essential for long-term safety, rare adverse events, and real-world effectiveness.
- **Pharmacokinetic / Pharmacodynamic (PK/PD) Studies:** Dose-finding, bioequivalence, organ-impairment, and drug-drug interaction (DDI) studies.
- **Descriptive Reports:** Case series and case reports — hypothesis-generating, useful for rare adverse drug reactions (ADRs), overdose presentations, or off-label observations, but insufficient alone to establish causality or efficacy.

> **Note on Systematic Reviews & Meta-Analyses:** While sometimes grouped with secondary literature because they synthesize existing studies, they are frequently retrieved alongside primary studies during database searches. Always appraise their search completeness, inclusion criteria, heterogeneity ($I^2$), and risk of bias of included primary trials.

---

## 2. Source Evaluation Criteria

Before relying on any source in a DIS response, evaluate:

1. **Authority & Provenance:** Is it published by a recognized regulatory agency, peer-reviewed journal, or established clinical society? Are author affiliations and funding/conflicts of interest disclosed?
2. **Currency (Publication & Update Date):** When was the guideline, monograph, or study published or last revised? Has newer evidence or a regulatory safety alert superseded it?
3. **Peer Review & Publication Status:** Is it a peer-reviewed publication, an official label, an abstract-only conference proceeding, or an unrefereed preprint? (Always flag preprints and abstracts-only as preliminary/unverified full data.)
4. **Methodological Quality:** For primary studies, assess randomization, blinding, allocation concealment, sample size/power, appropriateness of comparator and endpoints (clinical vs. surrogate), intention-to-treat vs. per-protocol analysis, and statistical validity.
5. **External Validity & Local Applicability:** Does the studied population (age, comorbidities, organ function, formulation, regional resistance patterns, approved local dosing) match the patient or clinical question?

---

## 3. Verification & Citation Rules for PharmEvidence AI

- **Strict Grounding:** Never cite a source, guideline, label, PMID, DOI, or NCT number from memory alone unless it is directly verified in a retrieved tool output or user-provided document in the current session.
- **Full-Text vs. Abstract Transparency:** Clearly indicate whether conclusions are drawn from a full-text review, an abstract only, a trial registry entry, or a secondary summary.
- **Explicit Gap Reporting:** When no reliable evidence exists (e.g., lack of pediatric dosing trials or pregnancy data), state *"No verified evidence identified in accessible sources"* rather than extrapolating.
- **Dose Verification Rule:** Drug dosages, titration schedules, and renal/hepatic adjustments must be verified directly against an accessible authoritative label, guideline, or user-provided compendium—never guessed or approximated.
