---
name: evidence-appraisal
description: >-
  Critically appraise retrieved or user-provided pharmaceutical literature,
  clinical trials, guidelines, and drug labels for validity, bias, and clinical
  applicability. Use after literature-search once verifiable source text,
  abstracts, or regulatory monographs are available to evaluate.
---

# Evidence Appraisal (Critical Evaluation & Synthesis)

## Objective

Rigorously evaluate the methodological quality, internal validity, external applicability, and evidence certainty of retrieved or user-supplied pharmaceutical sources—explicitly separating verified study findings from limitations and missing data.

## Required Input

- **Literature Search Record** from [`literature-search`](../literature-search/SKILL.md).
- **Verifiable Source Materials:** Directly retrieved or user-provided regulatory labels, clinical guidelines, trial registry records, full-text articles, or abstracts. *(If no verifiable source materials are available yet, stop and request them rather than appraising from memory.)*
- **Patient / Clinical Context** from [`question-analysis`](../question-analysis/SKILL.md).

## Step-by-step Instructions

1. **Verify Source Completeness Before Appraising**
   - Record the exact level of access for each source: Full-text peer-reviewed article, official product label, guideline document, trial registry entry, or **abstract-only / preprint**.
   - **Rule:** If only an abstract is available, state explicitly that methodological details not reported in the abstract (e.g., allocation concealment, full adverse event tables, subgroup power) cannot be verified.
2. **Classify Level of Evidence**
   - Identify each source's design: Systematic review/meta-analysis, RCT, prospective/retrospective cohort, case-control, PK/PD study, case series/report, clinical practice guideline, or regulatory monograph.
3. **Evaluate Internal Validity & Risk of Bias**
   - **For RCTs & Meta-Analyses:** Assess randomization, allocation concealment, blinding, baseline balance, sample size/statistical power, attrition/intention-to-treat vs. per-protocol analysis, primary vs. secondary/surrogate endpoints, comparator appropriateness, and funding/conflicts of interest. For meta-analyses, note search comprehensiveness and heterogeneity (e.g., $I^2$) if reported.
   - **For Observational Studies:** Assess selection bias, confounding control (multivariable adjustment, propensity scoring), immortal-time bias, exposure/outcome ascertainment, and sample size.
   - **For Case Reports / PK Studies:** Assess causality criteria (e.g., Naranjo considerations where applicable), dechallenge/rechallenge, concomitant confounders, and healthy-volunteer vs. target-patient PK differences.
   - **For Guidelines / Labels:** Check update date, evidence grading system used, and whether recommendations reflect current safety communications.
4. **Assess Results & Clinical vs. Statistical Significance**
   - Extract only numbers, effect sizes, confidence intervals, p-values, or dosing parameters **directly observed** in the provided source text.
   - Distinguish relative risk reductions from absolute risk reductions / NNT / NNH where data allow, and note surrogate vs. patient-oriented outcomes.
   - **Never invent or fill in** unreported statistics or dosages.
5. **Assess External Validity (Applicability to the Inquiry)**
   - Compare the study/label population (age, renal/hepatic function, disease severity, comorbidities, formulation, dose) with the target patient or clinical scenario.
   - Flag populations excluded from trials (e.g., severe CKD, pregnancy, elderly, polypharmacy).
6. **Synthesize Evidence Gaps & Certainty**
   - Summarize overall certainty/consistency across sources, noting conflicting findings, publication bias risks, and unanswered clinical questions.

## Required Resources

- [`AGENTS.md`](../../../AGENTS.md) — Rules prohibiting fabricated findings, invented dosages, and autonomous prescribing.
- [`references/source-guidelines.md`](../../../references/source-guidelines.md) — Source evaluation criteria and abstract vs. full-text transparency rules.

## Expected Output

A structured **Evidence Appraisal Summary** containing:
1. **Source Inventory & Access Scope** (citing only verified provided/retrieved sources and noting full-text vs. abstract-only)
2. **Per-Source Critical Appraisal** (design, key verified findings, strengths, limitations/biases, conflicts of interest if reported)
3. **Clinical Applicability Assessment** (match/mismatch to the target patient or scenario)
4. **Evidence Gaps & Unverified Areas** (what could not be confirmed from available text)

## Quality Criteria

- Every numerical result, endpoint, and dosage cited matches the observed source text verbatim/accurately without extrapolation.
- Limitations, biases, and abstract-only constraints are explicitly disclosed.
- Differences between statistical significance and clinical relevance are clearly explained.
- Missing critical patient parameters remain flagged rather than assumed.
