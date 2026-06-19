# Concept: Payer, Provider & Value-Based Care

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Payer / Provider Operations  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

The payer-provider relationship sits at the heart of healthcare economics. Payers (insurers, government programmes) fund care; providers (hospitals, physicians, integrated systems) deliver it. The dominant model for decades was **fee-for-service** — pay for every test and visit regardless of outcome. The industry is now in a structural shift toward **value-based care (VBC)**: pay for outcomes, not activity. Understanding this shift is essential for anyone in healthcare strategy, consulting, digital health, or pharma market access.

---

## The Payer Landscape

### US Payers
| Payer Type | Description | Scale |
|---|---|---|
| **Medicare** | Federal programme for 65+; administered by CMS | ~67M beneficiaries |
| **Medicaid** | Federal-state programme for low-income; administered by states | ~90M beneficiaries |
| **Commercial / Private** | Employer-sponsored or individual market (UnitedHealth, Anthem/Elevance, Aetna/CVS, Cigna, Humana) | ~180M covered lives |
| **Medicare Advantage (MA)** | Private plans administering Medicare benefits (capitated) | ~33M beneficiaries (~50% of Medicare) |
| **Self-Insured Employers (ASO)** | Large employers self-fund claims; hire insurers as administrators (ASO = Administrative Services Only) | ~65% of covered workers |

### EU / UK Payers
- **NHS (UK):** Single national payer; government-funded; NICE makes coverage recommendations
- **GKV (Germany):** Statutory health insurance; ~110 funds; near-universal; negotiated with GBA (drug benefit assessment body)
- **CNAM (France):** National health insurance; Haute Autorité de Santé (HAS) for assessment; CEPS for pricing
- **Other EU:** mix of social insurance (Netherlands, Belgium) and tax-funded systems (Scandinavia, Italy, Spain)

---

## How Payers Work: Revenue & Risk Model

```
Premium / Tax Revenue
        ↓
Claims (medical costs paid to providers)
        ↓
Medical Loss Ratio (MLR) = Claims / Premiums
        ↓  (ACA requires MLR ≥ 80% individual, ≥ 85% group — excess returned as rebates)
Operating expenses + profit margin
```

**Medical Loss Ratio (MLR):** the share of premiums spent on medical claims. ACA mandates minimum MLR thresholds — insurers spending too little on care must rebate members.

**Utilisation Management (UM):** key mechanism payers use to control costs:
- **Prior Authorisation:** physician must obtain approval before certain procedures/prescriptions are covered
- **Step Therapy:** patient must try lower-cost/generic treatment before costlier option is approved
- **Care Management / Disease Management:** proactive outreach to high-risk members to prevent costly acute episodes

---

## Fee-for-Service vs. Value-Based Care

### Fee-for-Service (FFS)
- Provider paid a fee for each service rendered (visit, test, procedure, admission)
- Incentive: more volume = more revenue
- Problem: no incentive for prevention; fragmented care; perverse incentive to over-treat

### Value-Based Care (VBC) Models

A spectrum from pure FFS to full capitation:

| Model | Risk Transfer | Description |
|---|---|---|
| **Pay for Performance (P4P)** | Low | Bonus/penalty based on quality metrics (HEDIS scores, readmission rates) |
| **Bundled Payments (BPCI)** | Moderate | Single payment for an episode of care (e.g. hip replacement, 90-day window); provider absorbs variance |
| **Shared Savings (ACO)** | Moderate | Provider group manages a population; shares savings if costs < benchmark (and quality met) |
| **Shared Risk (Two-sided)** | Higher | Provider shares both savings AND losses vs. benchmark |
| **Global Capitation / Full Risk** | Highest | Fixed PMPM (per member per month) payment regardless of utilisation; provider bears all risk |

### Accountable Care Organisations (ACOs)
- Groups of providers (physicians, hospitals, post-acute) jointly responsible for cost and quality of a defined patient population
- **MSSP (Medicare Shared Savings Program):** CMS's main ACO model; two tracks (savings-only and two-sided)
- **ACO REACH:** successor to GPDC model; Direct Contracting Entity takes on full risk for Medicare population
- Requires robust population health management infrastructure: risk stratification, care gaps, care management workflows

---

## Revenue Cycle Management (RCM)

The provider's financial operations — from patient registration through to payment collection:

```
Patient Registration & Insurance Verification
         ↓
Service Delivery + Charge Capture (CDM — Charge Description Master)
         ↓
Medical Coding (ICD-10-CM diagnoses, CPT/HCPCS procedures)
         ↓
Claims Submission (CMS-1500 for professional; UB-04 for institutional)
         ↓
Payer Adjudication (accept, deny, pend)
         ↓
Remittance Advice (EOB — Explanation of Benefits)
         ↓
Denial Management → Appeal → Write-off
         ↓
Patient Billing → Collections → Bad Debt
```

**Key RCM metrics:**
- **Net Collection Rate:** cash collected / expected collectible amount
- **Days in AR:** average days outstanding on accounts receivable
- **Denial Rate:** % of claims denied first pass; industry benchmark <5%
- **Clean Claim Rate:** % of claims accepted on first submission

---

## Hospital Operations: Key Concepts

### DRG (Diagnosis-Related Group)
Medicare pays hospitals a fixed amount per inpatient admission based on the DRG — a classification of the principal diagnosis and any comorbidities/procedures. The hospital profits if it treats the patient for less than the DRG payment; loses money if costs exceed it. This creates strong incentive for discharge planning and length of stay management.

### Quality Metrics & Value-Based Purchasing
CMS's **Hospital Value-Based Purchasing (VBP)** programme adjusts Medicare payments based on quality performance:
- **HCAHPS:** patient satisfaction survey
- **Readmission Reduction Programme:** penalises hospitals for excess 30-day readmissions (AMI, heart failure, COPD, pneumonia, CABG, HHRS)
- **Hospital-Acquired Conditions (HAC):** penalties for preventable infections and injuries

### Staffing & Nursing Ratios
- Nurse-to-patient ratios significantly affect quality outcomes; California is the only US state with mandated ratios (1:5 on med-surg, 1:2 in ICU)
- Nursing labour shortages are one of the top operational challenges post-COVID; travel nurses at 3× standard cost drove significant margin compression

---

## Population Health Management

Managing the health outcomes of a defined population proactively — preventing acute episodes rather than just treating them:

1. **Risk Stratification:** segment patients by health risk (e.g. Johns Hopkins ACG, Optum HCC model). High-risk patients (top 5% account for ~50% of costs) get intensive outreach.
2. **Care Gap Identification:** surface patients overdue for preventive care (mammograms, A1C tests, colonoscopies) — drives HEDIS quality scores
3. **Chronic Disease Management:** structured programmes for diabetes, CHF, COPD — reduce exacerbations and hospitalisations
4. **Social Determinants of Health (SDOH):** housing, food security, transportation — addressing non-clinical barriers to health. Increasingly integrated into care management workflows.

---

## Pharmacy Benefit Management (PBM)

PBMs (CVS Caremark, Express Scripts/Cigna, OptumRx/UnitedHealth) sit between payers and pharma manufacturers:
- Administer prescription drug benefits for payers (formulary management, prior auth, mail-order)
- Negotiate **rebates** from pharma manufacturers in exchange for formulary placement
- Rebate system has drawn intense scrutiny — there is limited transparency on how much of the rebate reaches the patient at point of sale
- **DIR fees (Direct and Indirect Remuneration):** fees charged back to pharmacies post-adjudication — a major controversy in Medicare Part D

---

## Key Terminology

| Term | Definition |
|---|---|
| ACO | Accountable Care Organisation — provider group jointly responsible for population cost and quality |
| ASO | Administrative Services Only — self-insured employer contracts an insurer for admin only |
| BPCI | Bundled Payments for Care Improvement — CMS bundled payment programme |
| CPT | Current Procedural Terminology — standardised codes for medical procedures and services |
| DRG | Diagnosis-Related Group — inpatient payment classification used by CMS and most payers |
| HCAHPS | Hospital Consumer Assessment of Healthcare Providers and Systems — patient satisfaction survey |
| HEDIS | Healthcare Effectiveness Data and Information Set — quality measures used in managed care |
| HCC | Hierarchical Condition Category — CMS risk-adjustment model for Medicare Advantage |
| ICD-10-CM | International Classification of Diseases, 10th revision — diagnosis coding standard |
| MLR | Medical Loss Ratio — claims paid / premiums collected |
| PMPM | Per Member Per Month — capitation payment unit |
| PBM | Pharmacy Benefit Manager — intermediary managing pharmacy benefits |
| SDOH | Social Determinants of Health — non-clinical factors affecting health outcomes |
| VBC | Value-Based Care — payment and delivery models linking reimbursement to outcomes |

---

## Common Interview Angles

- "Explain the difference between fee-for-service and value-based care. Why is the industry shifting?"
- "What is an ACO and how does the shared savings model work?"
- "What is a DRG and how does it affect hospital behaviour?"
- "How do payers use prior authorisation to manage costs, and what are the criticisms?"
- "What are SDOH and how are they becoming relevant in care management?"
- "What does a PBM do and why is their role controversial?"

---

## Gotchas & Misconceptions

- **"Value-based care = lower quality"** — the argument for VBC is that removing FFS perverse incentives will *improve* quality by rewarding outcomes, not volume.
- **"Medicare = Medicaid"** — Medicare is federal, primarily for 65+; Medicaid is federal-state, primarily for low-income. Very different governance, benefits, and reimbursement.
- **"Medicare Advantage is government-run"** — MA plans are private plans receiving CMS capitation; the government sets the rules but private insurers administer the plans.
- **"DRGs cover all care"** — DRGs are for inpatient only. Outpatient is paid under APCs (Ambulatory Payment Classifications); physician services under the MPFS (Medicare Physician Fee Schedule).

---

## References

- CMS: Value-Based Programs overview (cms.gov)
- NEJM Catalyst: Value-Based Care overview
- NCQA HEDIS measures: ncqa.org
- KFF: Health Insurance Coverage in the United States (kff.org)
