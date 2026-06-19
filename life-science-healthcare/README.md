# Life Science & Healthcare — Overview

> **Status:** Active  
> **Last updated:** 2026-06-19

---

## What This Domain Covers

Life Science & Healthcare spans pharmaceutical R&D, medical devices, clinical research, hospital operations, health insurance (payer), and digital health. Key players include pharma companies, CROs (contract research organisations), hospital systems, payers (insurers), regulators (FDA, EMA, MHRA), and increasingly healthtech / AI-in-health startups.

---

## Core Sub-domains

| Sub-domain | Description |
|---|---|
| Pharmaceutical & Biotech | Drug discovery, preclinical/clinical development, manufacturing (GMP), commercial launch |
| Medical Devices & Diagnostics | Hardware/software devices, IVDs, SaMD, regulatory clearance (510k / PMA / CE Mark / MDR) |
| Clinical Research & Trials | Phase I–IV trial design, CRO management, DCT, data integrity, ICH-GCP |
| Pharmacovigilance & Drug Safety | Adverse event collection, signal detection, PSUR, RMP/REMS, benefit-risk |
| Payer & Health Insurance | Plan design, utilisation management, claims adjudication, value-based care |
| Provider / Hospital Operations | EHR systems, care coordination, revenue cycle management, population health |
| HTA & Market Access | HEOR, cost-effectiveness modelling, NICE/AMNOG/ICER, pricing & reimbursement |
| Digital Health & HealthTech | Telehealth, wearables, AI diagnostics, health data platforms, DTx |
| Regulatory Affairs | Submissions, labelling, post-market surveillance, pharmacovigilance |

---

## Key Stakeholders / Personas

- **Sponsor** — pharma or biotech company funding a clinical trial
- **CRO (Contract Research Organisation)** — outsourced trial operations (e.g. IQVIA, PPD, Covance)
- **Investigator / Site** — clinician and hospital running the trial
- **IRB / Ethics Committee** — reviews and approves trial protocols
- **Payer** — insurance company or government body reimbursing treatments
- **Provider** — hospital, clinic, or physician delivering care
- **Patient / Subject** — end recipient of care or trial participant
- **Regulator** — FDA (US), EMA (EU), MHRA (UK), PMDA (Japan)

---

## Regulatory & Compliance Landscape

- **FDA (US):** 21 CFR Parts 11 (electronic records), 210/211 (GMP), 312 (IND), 314 (NDA), 820 (QSR devices)
- **ICH Guidelines:** E6 (GCP), E8 (clinical study design), E9 (statistical principles), Q10 (pharma quality system)
- **HIPAA / HITECH:** US patient data privacy and security
- **GDPR:** EU data privacy — critical for multi-country trials
- **EMA:** Centralised procedure for EU marketing authorisation
- **ISO 13485:** Quality management for medical devices

---

## Industry Trends (current)

- **Decentralised Clinical Trials (DCT):** remote monitoring, ePRO, home nursing reducing site burden — accelerated by COVID-19 (see [case-studies/decentralised-clinical-trial-case-study.md](case-studies/decentralised-clinical-trial-case-study.md))
- **AI-assisted Drug Discovery:** ML models for target identification, molecule generation, trial simulation
- **Real-World Evidence (RWE):** using claims, EHR, and wearable data to supplement or replace traditional trials
- **Value-Based Care:** shift from fee-for-service to outcomes-based reimbursement (ACOs, bundled payments, capitation)
- **Digital Therapeutics (DTx):** software-as-a-medical-device (SaMD) with clinical evidence requirements; PCCP enabling live ML updates
- **AI in Medical Devices:** FDA's Predetermined Change Control Plan (PCCP) enabling adaptive SaMD
- **EU HTA Regulation:** Joint Clinical Assessment mandatory from Jan 2025 for oncology/ATMPs — single EU-level clinical assessment replaces 27 national reviews
- **Gene & Cell Therapies:** curative one-time treatments creating new pricing and HTA challenges (outcomes-based contracts, amortised payments)

---

## Technology Stack Patterns

- **EDC (Electronic Data Capture):** Medidata Rave, Veeva Vault CDMS, Oracle Siebel CTMS
- **EHR/EMR:** Epic, Cerner, Allscripts
- **LIMS (Laboratory Information Management):** LabVantage, STARLIMS
- **Regulatory submissions:** eCTD format, Veeva Vault RIM
- **Data platforms:** SAS (gold standard in stats), R, Python; increasingly Databricks, Snowflake

---

## Quick-Reference Glossary

See [glossary.md](glossary.md) for the full list.

| Acronym | Meaning |
|---|---|
| IND | Investigational New Drug (FDA application to begin trials) |
| NDA / BLA | New Drug Application / Biologics License Application |
| GCP | Good Clinical Practice |
| GMP | Good Manufacturing Practice |
| EDC | Electronic Data Capture |
| CRF | Case Report Form |
| SAE | Serious Adverse Event |
| IRB | Institutional Review Board |
| PK/PD | Pharmacokinetics / Pharmacodynamics |
| RWE | Real-World Evidence |
| HTA | Health Technology Assessment |
| ACO | Accountable Care Organisation |

---

## Domain Map

```
Life Science & Healthcare
├── Pharmaceutical & Biotech
│   ├── Drug Discovery & Preclinical          → concepts/drug-discovery-development.md
│   ├── Clinical Development (Phase I–IV)     → concepts/clinical-trial-phases.md
│   ├── Regulatory Affairs & Submissions
│   └── Commercial & Market Access            → concepts/health-technology-assessment.md
├── Medical Devices & Diagnostics
│   ├── Hardware Devices & IVDs               → concepts/medical-devices-regulatory.md
│   ├── SaMD / Digital Health Tools           → concepts/medical-devices-regulatory.md
│   └── Post-Market Surveillance
├── Pharmacovigilance & Drug Safety           → concepts/pharmacovigilance.md
├── Payer
│   ├── Underwriting & Plan Design            → concepts/payer-provider-value-based-care.md
│   ├── Utilisation Management
│   └── Claims & Reimbursement
├── Provider
│   ├── Hospital Operations
│   ├── Revenue Cycle Management              → concepts/payer-provider-value-based-care.md
│   └── Population Health Management
├── HTA & Market Access                       → concepts/health-technology-assessment.md
└── Digital Health
    ├── Telehealth & DCT                      → case-studies/decentralised-clinical-trial-case-study.md
    ├── AI & Diagnostics
    └── Health Data Platforms
```

---

## Where to Go Next

- [Concepts](concepts/)
- [Glossary](glossary.md)
- [Interview Q&A](interview-qa/)
- [Case Studies](case-studies/)
