# Concept: Medical Devices & Regulatory Pathways

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Medical Devices & Diagnostics  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

Medical devices range from simple wound dressings to complex implantable cardiac devices and AI-powered diagnostic software. Unlike drugs, their regulatory approval is based primarily on demonstrating **safety and substantial equivalence** (US) or a **conformity assessment** (EU) rather than requiring randomised controlled trial evidence in all cases. Understanding device classification, approval pathways, and quality systems is essential for device, medtech, and digital health roles.

---

## Device Classification (US — FDA)

FDA classifies devices into three classes based on risk:

| Class | Risk | Regulatory Control | Examples |
|---|---|---|---|
| Class I | Low | General controls only (labelling, GMP) | Bandages, tongue depressors, gloves |
| Class II | Moderate | General + special controls (performance standards, post-market surveillance) | Infusion pumps, X-ray machines, most IVDs |
| Class III | High | Premarket Approval (PMA) required | Implantable defibrillators, cochlear implants, class III IVDs |

~47% of devices are Class I; ~43% Class II; ~10% Class III.

---

## FDA Approval Pathways

### 510(k) Premarket Notification (Class II — most common)
- Device is **substantially equivalent** to a legally marketed predicate device.
- Does NOT require clinical trials in most cases — comparison to predicate is sufficient.
- FDA has 90 days to review (de facto average ~180 days).
- ~3,000–4,000 510(k) clearances per year.
- **Key concept:** the predicate chain — each 510(k) traces equivalence back to a pre-1976 device or a cleared device. If the predicate is recalled, devices cleared through it may be at risk (the "predicament" problem).

### PMA — Premarket Approval (Class III)
- Required for high-risk devices with no predicate or novel mechanism.
- Clinical trial evidence is **required**.
- FDA has 180 days; in practice 1–3 years with iterative review.
- ~50–70 PMAs approved per year.
- Supplements required for any design or labelling changes post-approval.

### De Novo (Class I or II — novel low/moderate risk)
- Used when no predicate exists but the device is low-to-moderate risk.
- Creates a new regulatory classification and can itself become a predicate for future 510(k)s.
- Introduced by FDAMA 1997; significantly expanded by FDASIA 2012.

### HDE — Humanitarian Device Exemption
- For devices treating/diagnosing diseases affecting <8,000 individuals/year in the US.
- No effectiveness requirement — only safety and probable benefit.
- Analogous to Orphan Drug Designation for devices.

### Breakthrough Device Program
- Expedited review for devices providing more effective diagnosis/treatment of serious conditions.
- Involves more frequent FDA interaction and prioritised review.

---

## EU Medical Device Regulation (MDR / IVDR)

**MDR (EU) 2017/745** replaced the old MDD in May 2021 (fully applicable). **IVDR (EU) 2017/746** fully applicable from May 2022 (extended timelines for some devices).

### EU Classification (MDR)
Risk-based, four classes: **Class I, IIa, IIb, III**

| Class | Examples |
|---|---|
| I | Non-sterile, non-measuring (bandages, spectacle frames, hospital beds) |
| IIa | Short-term invasive or active therapeutic (surgical instruments, hearing aids) |
| IIb | Higher-risk active devices (ventilators, infusion pumps with critical function) |
| III | Life-supporting, CNS-adjacent, high-risk implantables (cardiac stents, neural implants) |

### Conformity Assessment
- Class I (non-sterile/non-measuring): self-certification by manufacturer
- Class IIa, IIb, III: assessment by a **Notified Body** (e.g. BSI, TÜV SÜD, SGS)
- Result: **CE Mark** — allows sale throughout the EU/EEA
- Post-MDR requirements are significantly stricter: clinical evaluation, PMCF (Post-Market Clinical Follow-up), UDI (Unique Device Identifier), EUDAMED registration

### Key MDR Changes vs. Old MDD
- Stricter clinical evidence requirements — literature review alone often insufficient
- Post-market surveillance: Periodic Safety Update Reports (PSURs) and Trend Reports
- QMS requirements aligned with ISO 13485
- Implant card required for patients
- Scrutiny procedure for certain Class III devices

---

## IVD (In-Vitro Diagnostics) — Separate Regulatory Track

IVDs (tests performed on patient samples outside the body) have their own classification and pathways:

**US (FDA):**
- Class I: general controls; Class II: 510(k); Class III: PMA
- Laboratory Developed Tests (LDTs): historically exempt; FDA has moved to regulate under DOGE-era rule clarifications
- EUA (Emergency Use Authorisation): expedited pathway during public health emergencies (e.g. COVID-19 tests)

**EU (IVDR):**
- Four classes: A (lowest), B, C, D (highest — e.g. HIV, blood grouping)
- Classes B, C, D require Notified Body involvement

---

## Software as a Medical Device (SaMD)

SaMD is software that performs a medical purpose without being part of a hardware device. This is the fastest-growing segment and the most complex regulatory area.

**FDA SaMD framework (based on IMDRF guidance):**
- Risk classification based on: (1) significance of information provided (treat/diagnose vs. inform) × (2) healthcare situation (critical/serious/non-serious)
- **Software predicate (De Novo/510k):** most SaMD cleared via 510(k) citing a software predicate or De Novo
- **AI/ML-based SaMD:** FDA's Predetermined Change Control Plan (PCCP) allows post-market model updates without a new submission — a major regulatory innovation

**EU:**
- SaMD classified under MDR or IVDR depending on its intended purpose
- MDCG 2019-11 guidance on qualification and classification of software

**Key SaMD examples:**
- ECG interpretation algorithms (e.g. Apple Watch AFib detection — De Novo cleared)
- AI radiology tools (e.g. chest X-ray triage — 510(k) or De Novo)
- Clinical decision support (CDS) — if it overrides clinician judgement, likely a device; if informational only, may be exempt

---

## Quality Management Systems

Both FDA and EU require a Quality Management System (QMS):

| Requirement | US | EU/Global |
|---|---|---|
| Standard | 21 CFR Part 820 (QSR) → transitioning to ISO 13485:2016 | ISO 13485:2016 (mandatory under MDR) |
| Design Controls | Required under 21 CFR 820.30 | Design & Development under ISO 13485 §7.3 |
| CAPA | Corrective & Preventive Actions — required | Required |
| Document Control | Full audit trail of all design and change records | Required |
| Complaint handling | MDRs (Medical Device Reports) to FDA for serious incidents | Serious Incident reports to Competent Authority |

**21 CFR Part 11:** Electronic records and signatures — required for all computerised systems supporting regulated device activities.

---

## Post-Market Requirements

**US:**
- **MDR (Medical Device Reporting):** mandatory reporting of deaths, serious injuries, and malfunctions to FDA (510(k) and PMA devices)
- **MDEP / MedSun:** voluntary adverse event networks
- **PMA Post-Approval Studies:** may be required as condition of PMA approval

**EU (MDR):**
- **Serious Incident Reporting** to the national Competent Authority (e.g. MHRA in UK, BfArM in Germany)
- **PSUR** (Periodic Safety Update Report): annual for Class IIa/IIb; biennial for Class III
- **PMCF (Post-Market Clinical Follow-up):** plan and report required — ongoing clinical evidence collection
- **Trend Reporting:** statistically significant increase in non-serious incidents

---

## Key Terminology

| Term | Definition |
|---|---|
| 510(k) | FDA premarket notification pathway for Class II devices via substantial equivalence |
| PMA | Premarket Approval — FDA's most stringent device review pathway (Class III) |
| CE Mark | EU conformity marking indicating MDR/IVDR compliance |
| CDS | Clinical Decision Support software — regulatory status depends on whether it overrides clinician |
| EUDAMED | EU database of medical devices |
| IVD | In-Vitro Diagnostic — test performed on patient sample outside the body |
| LDT | Laboratory Developed Test — test designed and used within a single laboratory |
| Notified Body | EU-accredited third party assessing conformity of Class IIa/IIb/III devices |
| PCCP | Predetermined Change Control Plan (FDA) — allows SaMD model updates without new submission |
| PMCF | Post-Market Clinical Follow-up (EU MDR) — ongoing clinical evidence collection post-CE Mark |
| Predicate | A legally marketed device used to establish substantial equivalence in a 510(k) |
| SaMD | Software as a Medical Device |
| UDI | Unique Device Identifier — traceability system for all devices (FDA and EU) |

---

## Common Interview Angles

- "What is the difference between a 510(k) and a PMA? When would you use each?"
- "How does the EU MDR differ from the old Medical Device Directive?"
- "What makes software a medical device? Give examples of SaMD that are regulated vs. exempt."
- "How would you approach regulatory strategy for a novel AI diagnostic tool?"
- "What is a Notified Body and what role do they play in EU market access?"
- "What is UDI and why was it introduced?"

---

## Gotchas & Misconceptions

- **"510(k) means no clinical data required"** — mostly true but not always. FDA can request clinical data for Class II devices; "special controls" may include performance testing with clinical samples.
- **"CE Mark = EU approval"** — CE Mark is a conformity marking, not an approval. It means the manufacturer has met the requirements; it does not mean a regulator has reviewed and approved.
- **"SaMD that only informs clinicians is always exempt"** — not always. If the software drives clinical management in a serious condition context, it may be classified as a device even if the clinician makes the final decision.
- **MDR transition:** many legacy devices that were CE marked under MDD needed full MDR re-certification by May 2024 (extended for some categories). This created a significant market disruption.

---

## References

- FDA: Device Classification: fda.gov/medical-devices/classify-your-medical-device
- FDA: Predetermined Change Control Plan guidance (2023)
- IMDRF: Software as a Medical Device framework
- EU MDR 2017/745 full text: eur-lex.europa.eu
- ISO 13485:2016 — Medical devices QMS
