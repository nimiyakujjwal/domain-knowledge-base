# Concept: Pharmacovigilance (PV) & Drug Safety

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Regulatory Affairs / Post-Market Safety  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

Pharmacovigilance (PV) is the science and activities relating to the detection, assessment, understanding, and prevention of adverse effects or any other medicine-related problems. It operates across the entire drug lifecycle — from early clinical trials through decades of post-marketing surveillance — and is a core regulatory obligation for every Marketing Authorisation Holder (MAH). Failures in PV have caused some of the most consequential safety crises in pharma history (Vioxx, thalidomide).

---

## Why PV Matters

Clinical trials enrol thousands of patients in controlled settings. When a drug reaches millions of patients in routine care — elderly patients, those with comorbidities, those on multiple medications — new safety signals emerge that trials could not detect:

- **Rare adverse events** (frequency <1 in 10,000 cannot be detected in most trials)
- **Long-term effects** (trials rarely last >2 years)
- **Drug-drug interactions** with common co-medications
- **Off-label use** patterns and outcomes
- **Vulnerable populations** (pregnant women, paediatric, renal impaired)

---

## Core PV Activities

### 1. Individual Case Safety Report (ICSR) Collection & Processing
- **Sources:** spontaneous reports (healthcare professionals, patients, literature), clinical trial SAEs, regulatory authority feedback, social media
- Every suspected adverse drug reaction (ADR) must be assessed for:
  - **Seriousness** (meets SAE criteria: death, hospitalisation, disability, congenital anomaly, life-threatening, medically significant)
  - **Expectedness** (is the reaction listed in the current Reference Safety Information / SmPC?)
  - **Causality** (WHO-UMC or Naranjo algorithm)
- Submission timelines: **15-day expedited reporting** for serious unexpected ADRs; **90-day/periodic** for serious expected and non-serious

### 2. Signal Detection & Management
- A **safety signal** is information suggesting a new causal relationship, or a change in a known relationship, between a drug and an adverse event.
- **Methods:**
  - **Spontaneous reporting databases:** FDA FAERS, EMA EudraVigilance, WHO VigiBase — use disproportionality analysis (PRR, ROR, IC)
  - **Epidemiological studies:** cohort, case-control studies in real-world databases (claims, EHR)
  - **Data mining:** ML models identifying emerging patterns in large PV databases
- **Signal management workflow:** Detection → Validation → Analysis & Assessment → Recommendation → Action (label update, DHPC, withdrawal)

### 3. Periodic Safety Update Reports (PSURs / PBRERs)
- **PSUR** (Periodic Safety Update Report) = **PBRER** (Periodic Benefit-Risk Evaluation Report) in ICH E2C(R2) terminology
- Submitted at defined intervals (every 6 months for 2 years post-approval, then annually, then every 3 years)
- Comprehensive review of all safety data, signal assessments, benefit-risk balance
- Key regulatory submission: FDA = PADER/PSAR; EMA = PSUR
- A negative PSUR can trigger label revisions, risk minimisation measures, or marketing authorisation suspension

### 4. Risk Management Plan (RMP) & REMS
- **EU RMP:** required for all new applications; living document updated with new safety findings; includes:
  - Safety specification (known and potential risks, missing information)
  - Pharmacovigilance plan (routine + additional activities)
  - Risk minimisation measures (routine: SmPC/PIL; additional: educational materials, controlled distribution)
- **US REMS (Risk Evaluation and Mitigation Strategy):** FDA-required for drugs with serious risks. Examples:
  - iPLEDGE for isotretinoin (prevents foetal exposure)
  - TIRF REMS for transmucosal fentanyl (prevents misuse)

### 5. Benefit-Risk Assessment
The core judgement in PV is whether the benefits of a medicine continue to outweigh its risks in the approved population. This is not a static determination — it is re-evaluated continuously as new data emerge.

**Structured approaches:**
- **BRAT (Benefit-Risk Action Team) framework**
- **PrOACT-URL:** Problem, Objectives, Alternatives, Consequences, Trade-offs, Uncertainty, Risk tolerance, Linked decisions
- **MCDA (Multi-Criteria Decision Analysis):** quantitative weighting of benefits and risks

---

## Key Regulatory Requirements by Geography

| Obligation | US (FDA) | EU (EMA) |
|---|---|---|
| ICSRs (expedited serious unexpected) | 15 days | 15 days |
| ICSRs (serious expected / non-serious) | 90 days | 90 days |
| Periodic reports | PADER/PSAR annually | PSUR per EURD list |
| Risk management | REMS (when required) | RMP (mandatory for new applications) |
| Signal management | MedWatch; FAERS | EudraVigilance; PRAC signal evaluations |
| Post-market studies | PMR/PMC (as required) | PASS / PAES (Post-Authorisation Safety/Efficacy Studies) |
| MAH system requirement | CAPA-based safety system | PSMF (Pharmacovigilance System Master File) |

---

## ICH PV Guidelines

| Guideline | Subject |
|---|---|
| ICH E2A | Clinical Safety Data Management: Definitions and Standards for Expedited Reporting |
| ICH E2B(R3) | Electronic Transmission of ICSRs — HL7/ICSR standard |
| ICH E2C(R2) | Periodic Benefit-Risk Evaluation Report (PBRER/PSUR) |
| ICH E2D | Post-Approval Safety Data Management |
| ICH E2E | Pharmacovigilance Planning |
| ICH E2F | Development Safety Update Report (DSUR) |

---

## PV in Clinical Trials

During clinical trials, PV obligations run alongside GCP:

- **SAE reporting:** sites report SAEs to the sponsor within 24 hours; sponsor reports **SUSARs** (Suspected Unexpected Serious Adverse Reactions) to regulators within 7 days (fatal/life-threatening) or 15 days (others)
- **DSUR (Development Safety Update Report):** annual integrated safety update for all ongoing trials with the same investigational product
- **DSMB/DMC:** independent committee reviewing unblinded safety data during the trial; can recommend early termination
- **Protocol deviations with safety implications** must be assessed and reported

---

## Aggregate Safety Review & Signal Examples

| Drug | Safety Signal | Outcome |
|---|---|---|
| Rofecoxib (Vioxx) | Increased cardiovascular risk identified in APPROVe trial | Voluntary withdrawal 2004; $4.85B Merck settlement |
| Rosiglitazone (Avandia) | Meta-analysis showed increased MI risk | EU suspension; FDA restricted use (later eased) |
| Isotretinoin | Severe teratogenicity | REMS programme (iPLEDGE); monthly pregnancy tests required |
| HPV vaccines | Signal of postural tachycardia in adolescents | Signal assessed; causality not established; benefit-risk confirmed positive |

---

## Technology in PV

- **ARISg, Veeva Vault Safety, Oracle Argus Safety:** safety database platforms for ICSR intake, processing, and submission
- **E2B(R3):** XML-based electronic standard for ICSR transmission to regulators
- **AI-assisted signal detection:** NLP models reading medical literature and social media for emerging ADR patterns
- **EudraVigilance (EMA):** EU centralised database; MAHs submit ICSRs directly; public access portal available
- **FAERS (FDA Adverse Event Reporting System):** US public database; >25 million ICSRs

---

## Key Terminology

| Term | Definition |
|---|---|
| ADR | Adverse Drug Reaction — a response to a medicinal product which is noxious and unintended |
| DSUR | Development Safety Update Report — annual safety update during clinical development |
| ICSR | Individual Case Safety Report — record of a single adverse event in a single patient |
| MAH | Marketing Authorisation Holder — entity responsible for the product; owns PV obligations |
| PBRER / PSUR | Periodic Benefit-Risk Evaluation Report / Periodic Safety Update Report |
| PSMF | Pharmacovigilance System Master File — EU document describing the MAH's PV system |
| RMP | Risk Management Plan — EU document describing known/potential risks and how they are minimised |
| REMS | Risk Evaluation and Mitigation Strategy — FDA-required safety programme for high-risk drugs |
| SAE | Serious Adverse Event — death, hospitalisation, disability, life-threatening, congenital anomaly, or medically significant |
| Signal | Information suggesting a new or changed causal relationship between a drug and an adverse event |
| SmPC / PIL | Summary of Product Characteristics / Patient Information Leaflet — the approved product label |
| SUSAR | Suspected Unexpected Serious Adverse Reaction — serious ADR not expected per current Reference Safety Information |

---

## Common Interview Angles

- "What is the difference between an AE, an ADR, and a SAE?"
- "Walk me through the lifecycle of a safety signal — from detection to action."
- "What is a PSUR and why is it important?"
- "What is the difference between an RMP (EU) and a REMS (US)?"
- "What is a SUSAR and what are the reporting timelines?"
- "How does AI change pharmacovigilance?"

---

## Gotchas & Misconceptions

- **"AE = ADR"** — an AE is any undesirable event; an ADR implies causal relationship to the drug. All ADRs are AEs; not all AEs are ADRs.
- **"Serious means severe"** — seriousness is defined by regulatory criteria (hospitalisation, death, etc.), not by intensity. A severe headache is not necessarily serious; an anaphylactic reaction that causes hospitalisation is.
- **"PV is only for post-marketed drugs"** — PV obligations begin during clinical trials (SUSAR reporting, DSUR).
- **"Signal = confirmed safety problem"** — a signal is a hypothesis requiring investigation. Most signals do not result in regulatory action.

---

## References

- ICH E2A / E2C(R2) / E2E: ichguidelines.org
- EMA EudraVigilance: eudravigilance.ema.europa.eu
- FDA FAERS: fda.gov/drugs/questions-and-answers-fdas-adverse-event-reporting-system
- WHO VigiBase: who.int
