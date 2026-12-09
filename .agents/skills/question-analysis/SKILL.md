---
name: question-analysis
description: >-
  Analyze and clarify a Drug Information Service (DIS) inquiry using the Modified
  Systematic Approach. Use at the start of any pharmacy student or pharmacist
  drug information request to categorize the question, identify missing critical
  patient parameters, and formulate structured search questions (e.g., PICO/PEO).
---

# Question Analysis (DIS Intake & Clarification)

## Objective

Transform an initial, often broad or incomplete drug information question into a clearly defined, answerable clinical or pharmaceutical inquiry—while identifying missing critical patient information before any literature search or clinical interpretation proceeds.

## Required Input

- **Initial Question / Inquiry:** The raw drug information question from a pharmacy student, pharmacist, or simulated clinical case.
- **Audience Context (if specified):** Whether the requester is a pharmacy student (educational depth) or practicing pharmacist (clinical point-of-care utility), and urgency level (urgent clinical care vs. academic/formulary review).
- **Available Patient & Medication Context:** Any provided demographics, diagnoses, organ function, labs, allergies, pregnancy/lactation status, or concomitant therapy.

## Step-by-step Instructions

1. **Identify the Requestor & Clinical Context**
   - Determine whether the query is patient-specific, general/academic, or formulary/policy-related.
   - Note the intended audience (pharmacy student vs. pharmacist) and urgency.
2. **Classify the DIS Inquiry Category**
   - Assign primary and secondary categories, such as:
     - Dosing / Renal or Hepatic Adjustment
     - Drug-Drug, Drug-Disease, or Drug-Food Interaction
     - Adverse Drug Reaction (ADR) / Toxicology / Contraindication
     - Pregnancy / Lactation / Pediatric / Geriatric Use
     - Pharmacotherapy / Comparative Efficacy / Off-Label Use
     - IV Compatibility / Stability / Compounding / Formulation
     - Pharmacokinetics / Therapeutic Drug Monitoring (TDM)
     - Product Identification / Availability / Regulatory Status
3. **Determine the True Underlying Question**
   - Look beyond surface wording (e.g., *"Can my patient take Drug X?"* often means *"Is Drug X safe and appropriately dosed given the patient's renal impairment and interacting medications?"*).
4. **Screen for Missing Critical Patient Information**
   - If the inquiry is **patient-specific**, check for critical parameters relevant to the category:
     - Age, sex, weight/BMI/BSA
     - Primary indication and severity of condition
     - Renal function (SCr, CrCl, eGFR, dialysis status) and hepatic function (Child-Pugh, transaminases, bilirubin)
     - Pregnancy or lactation status
     - Documented drug allergies / intolerances / pharmacogenomic markers
     - Complete current medication list (Rx, OTC, herbals/supplements) and timing/route
     - Pertinent labs or vital signs (e.g., INR, electrolytes, QTc, drug levels)
   - **Mandatory Safety Gate:** If critical patient data are missing and would materially change dosing, safety, or applicability, explicitly list the missing information and **ask the user** before proceeding to patient-specific recommendations. Do **not** guess or assume patient parameters.
5. **Formulate Structured Search Questions**
   - For comparative efficacy, safety, or therapy questions, construct a **PICO** (Population, Intervention, Comparator, Outcome) or **PEO** (Population, Exposure, Outcome) framework.
   - For factual/monograph questions (e.g., IV compatibility, physicochemical salt form), define exact drug entities, concentrations, diluents, or routes.
6. **Confirm Scope & Hand Off to Literature Search**
   - Summarize the clarified question, priority source types (e.g., whether clinical point-of-care synthesis such as UpToDate, detailed drug/dosing monographs such as Lexidrug or regulatory labels, regional product monographs such as MIMS, or primary/trial databases are most relevant per `references/source-guidelines.md`), and any pending clarification questions.

## Required Resources

- [`AGENTS.md`](../../../AGENTS.md) — Core DIS safety rules, tertiary source governance, and workflow boundaries.
- [`references/source-guidelines.md`](../../../references/source-guidelines.md) — DIS source hierarchy to determine where each question category should be searched first.

## Expected Output

A structured **DIS Question Analysis Brief** containing:
1. **Restated / Clarified Clinical Question**
2. **Requester Profile & Urgency** (Student vs. Pharmacist; General vs. Patient-Specific)
3. **DIS Category** (Primary / Secondary)
4. **Structured Framework** (PICO / PEO or Parameter Matrix)
5. **Known Patient Factors vs. Missing Critical Patient Information** (explicitly phrased questions to ask the user if gaps exist)
6. **Recommended Starting Source Tier & Candidate Databases** (selectively chosen per `references/source-guidelines.md`, e.g., regulatory labels/guidelines, UpToDate, Lexidrug, MIMS, or secondary/primary databases)

## Quality Criteria

- Underlying clinical need is accurately separated from superficial phrasing.
- All missing critical patient parameters are explicitly flagged and requested; zero assumptions are silently filled in.
- No dosages, clinical conclusions, or prescribing decisions are generated during intake.
- PICO/PEO or parameter definitions are specific enough to directly drive [`literature-search`](../literature-search/SKILL.md).
