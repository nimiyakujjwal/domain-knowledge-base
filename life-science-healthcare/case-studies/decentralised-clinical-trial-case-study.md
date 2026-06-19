# Case Study: Decentralised Clinical Trial (DCT) Implementation

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Clinical Operations / Digital Health / Regulatory  
> **Last updated:** 2026-06-19

---

## Background

A top-10 global pharmaceutical company was running a Phase III cardiovascular outcomes trial — 4,200 patients across 18 countries over a 3-year follow-up period. The trial was site-centric: patients attended clinic visits every 3 months for assessments, an ECG, blood draw, and investigator interview. Site monitoring was conducted by CRO monitors travelling to each site on a 6-weekly schedule.

By mid-trial in 2020, COVID-19 lockdowns simultaneously closed sites across Europe and North America. 68% of scheduled visits were missed in Q2 2020. The sponsor faced a critical decision: halt the trial, or fundamentally redesign the visit model.

---

## Challenge

The trial had three interlocking problems:

1. **Visit compliance collapse:** patients physically couldn't attend clinics; missing primary endpoint assessments would compromise the statistical analysis plan and potentially invalidate the trial.

2. **Site monitoring shutdown:** CRO monitors couldn't travel; source data verification (SDV) was falling behind; GCP compliance risk was accumulating.

3. **Regulatory uncertainty:** the protocol specified in-person visits. Moving to remote/decentralised visits required protocol amendments — but FDA and EMA guidance on DCT regulatory acceptability was still nascent.

---

## Approach

The sponsor formed a rapid-response taskforce combining Clinical Operations, Regulatory Affairs, Biometrics, Data Management, and the CRO's technology team. The team executed in three phases over 90 days:

### Phase 1: Immediate Triage (Weeks 1–4)
- Segmented the 4,200 patients by visit criticality:
  - **Tier 1 (cannot defer):** patients within 30 days of a primary endpoint assessment — priority for telehealth substitution
  - **Tier 2 (deferrable up to 60 days):** routine follow-up — delay with daily phone check-in
  - **Tier 3 (site-dependent assessment):** ECG, blood draw — could not be fully decentralised; home nursing solution pursued
- Issued Protocol Deviation Notices to all sites for missed visits; ensured IRB notification per GCP requirements.

### Phase 2: DCT Infrastructure Build (Weeks 4–10)
Four DCT components were stood up in parallel:

| Component | Solution | Vendor |
|---|---|---|
| Remote site monitoring | Risk-Based Monitoring (RBM) with centralised statistical review; remote SDV via EDC direct access | Medidata Rave + CRO data analytics team |
| Telehealth visits | Investigator-led video visits replacing face-to-face consultations | Veeva Site Connect (validated platform) |
| ePRO / wearable | Electronic patient-reported outcome app pushed to patient smartphones; daily symptom diary | Medidata Rave Relay |
| Home nursing | Network of accredited home health nurses for ECG, phlebotomy | Local home nursing vendor contracted per country |

**Regulatory navigation:**
- Filed protocol amendments in all 18 countries — expedited by invoking COVID-related emergency review pathways where available
- Engaged FDA and EMA proactively; both regulators had issued DCT guidance permitting telehealth substitution under COVID (FDA Guidance March 2020; EMA Q&A April 2020)
- Documented every visit type change in an amendment to the SAP, capturing which assessments were conducted in-person vs. remotely

### Phase 3: Long-Term DCT Hybrid Model (Post-COVID)
After sites reopened, the team analysed patient engagement data and found:
- Patients preferred telehealth for routine follow-up visits (reduced travel burden)
- Remote site monitoring caught data quality issues earlier than calendar-driven SDV
- Home nursing had high patient satisfaction but higher cost per visit vs. site

The protocol was permanently amended to a **hybrid model**: in-person visits for ECG and blood draw; telehealth for symptom assessment and investigator interview.

---

## Outcome

| Metric | Result |
|---|---|
| Visit completion rate | Recovered from 32% (Q2 2020) to 91% by Q4 2020 |
| Protocol deviations | Contained — no critical deviations in primary endpoint data |
| Monitoring coverage | RBM maintained 95% SDV for critical data fields vs. 100% target |
| Timeline impact | 4-month extension to enrolment; primary endpoint data lock delayed 3 months vs. 3-year follow-up — contained |
| Regulatory outcome | FDA and EMA accepted the hybrid model; no 483 observations on DCT procedures |
| Patient retention | 94.2% retention to end of trial — above the 90% assumption in the protocol |

---

## Lessons Learned

### What Worked
1. **Rapid protocol amendment with regulatory alignment first** — teams that waited for full protocol approval before implementing remote visits fell further behind; the sponsor's proactive regulatory engagement avoided this trap.
2. **Risk-Based Monitoring as DCT enabler** — RBM had been in place pre-COVID for a subset of sites. This meant the data analytics infrastructure (Medidata signal detection, centralised queries) could scale to full remote monitoring within weeks rather than months.
3. **ePRO for daily patient contact** — the symptom diary app provided daily data signals, allowing early identification of adverse events that would previously only have been caught at the next in-person visit.

### What Was Hard
1. **Country-by-country regulatory divergence** — some countries (especially LatAm) required in-person investigator signature and could not accept remote visits under any amendment; 4 countries required site visits throughout the pandemic.
2. **Home nursing quality control** — nursing vendors were not accredited to GCP standards in all countries; training and certification took longer than expected.
3. **Data comparability** — ECG measurements taken at home with a consumer patch device were not directly comparable to hospital 12-lead ECGs; the SAP had to pre-specify which assessment types were acceptable for primary endpoint classification.

---

## Interview Angles from This Case Study

- "What are the key regulatory considerations when transitioning a trial to a decentralised model?"
- "How would you approach risk-based monitoring in a DCT?"
- "What is the tension between GCP compliance and the operational flexibility needed in a DCT?"
- "How do you maintain data integrity when assessments are conducted outside of a clinic?"
- "What would you do if a country refused to accept remote visits mid-trial?"

---

## Further Reading

- FDA Guidance: Conduct of Clinical Trials of Medical Products During the COVID-19 Public Health Emergency (2020, updated 2021)
- EMA: Guidance on the management of clinical trials during COVID-19 pandemic
- TransCelerate BioPharma: Decentralised Clinical Trial reference model
- ICH E6(R3): Revised GCP guideline incorporating flexible and remote approaches (in progress as of 2024)
