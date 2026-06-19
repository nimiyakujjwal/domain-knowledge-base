# Data Privacy — GDPR, CCPA & HIPAA

> **Domains:** Life Science & Healthcare, Banking & Finance, Technology, All  
> **Last updated:** 2026-06-19

---

## Summary

GDPR, CCPA, and HIPAA are the three most consequential data privacy regulations in the world. They share a common goal — giving individuals control over their personal data — but differ in scope, mechanism, enforcement, and the type of data they prioritise. Any role touching data strategy, architecture, compliance, or product in a regulated industry must understand all three.

---

## Side-by-Side Comparison

| Dimension | GDPR | CCPA / CPRA | HIPAA |
|---|---|---|---|
| Full name | General Data Protection Regulation | California Consumer Privacy Act / California Privacy Rights Act | Health Insurance Portability and Accountability Act |
| Jurisdiction | EU + EEA; applies globally if processing EU residents' data | California, USA; applies globally if thresholds met | USA only |
| Enacted | May 2018 | CCPA: Jan 2020; CPRA amendments: Jan 2023 | 1996 (Privacy Rule: 2003; Security Rule: 2005) |
| Regulator | National Data Protection Authorities (DPAs); coordinated by EDPB | California Privacy Protection Agency (CPPA) + CA AG | HHS Office for Civil Rights (OCR) |
| Data covered | All personal data of EU residents | Personal information of CA residents | Protected Health Information (PHI) of US patients |
| Who must comply | Any organisation processing EU residents' data | For-profit businesses meeting size/revenue thresholds | Covered entities (providers, payers, clearinghouses) + Business Associates |
| Max penalty | €20M or 4% of global annual turnover (whichever higher) | Up to $7,500 per intentional violation | $100–$50,000 per violation; up to $1.9M per category per year |
| Individual rights | Access, rectification, erasure, portability, objection, restriction, no automated decisions | Know, delete, opt-out of sale/sharing, correct, limit sensitive data use, non-discrimination | Access, amendment, accounting of disclosures, restrictions |
| Legal basis for processing | Consent, contract, legal obligation, vital interests, public task, legitimate interests | Opt-out model (not opt-in); sensitive data requires opt-in | Permitted uses / minimum necessary standard — not consent-based |
| Data breach notification | 72 hours to DPA; individuals if high risk | 30 days to AG if >500 CA residents affected | 60 days to HHS + individuals; media if >500 in a state |

---

## GDPR — Deep Dive

### Scope
Applies to any organisation (regardless of location) that processes personal data of people in the EU/EEA — whether offering goods/services to them or monitoring their behaviour. UK GDPR (post-Brexit) is near-identical.

### Key Definitions
- **Personal Data:** any information relating to an identified or identifiable natural person ("data subject")
- **Special Categories:** health data, genetic data, biometric data, racial/ethnic origin, religion, political opinions, sexual orientation — require explicit consent or specific legal basis
- **Processing:** any operation on personal data — collection, storage, use, disclosure, deletion
- **Controller:** determines the purpose and means of processing (primary liability)
- **Processor:** processes data on behalf of a controller (bound by contract — DPA/Article 28)
- **Data Protection Officer (DPO):** mandatory for public bodies and high-risk processors; independent role

### Seven Principles (Article 5)
1. **Lawfulness, fairness, and transparency** — processing must have a legal basis; individuals must be informed
2. **Purpose limitation** — collected for specified, explicit, legitimate purposes; no incompatible further use
3. **Data minimisation** — adequate, relevant, limited to what is necessary
4. **Accuracy** — kept up to date; inaccuracies erased or corrected promptly
5. **Storage limitation** — not kept longer than necessary for the purpose
6. **Integrity and confidentiality** — appropriate security against unauthorised access, loss, or destruction
7. **Accountability** — the controller is responsible and must be able to demonstrate compliance

### Six Legal Bases for Processing (Article 6)
1. **Consent** — freely given, specific, informed, unambiguous; withdrawable at any time
2. **Contract** — processing necessary to perform or enter a contract
3. **Legal obligation** — required by law
4. **Vital interests** — to protect life (rare)
5. **Public task** — official authority functions
6. **Legitimate interests** — controller's interests, balanced against data subject rights (most flexible, often misapplied)

### Individual Rights
| Right | What It Means |
|---|---|
| Right of access (Art. 15) | Obtain confirmation of processing + copy of data; respond within 1 month |
| Right to rectification (Art. 16) | Correct inaccurate data |
| Right to erasure / "right to be forgotten" (Art. 17) | Delete data when purpose lapses, consent withdrawn, or unlawful processing |
| Right to restriction (Art. 18) | Pause processing while a dispute is resolved |
| Right to data portability (Art. 20) | Receive data in machine-readable format; transfer to another controller |
| Right to object (Art. 21) | Object to processing based on legitimate interests or for direct marketing |
| Rights re automated decisions (Art. 22) | Not be subject to solely automated decisions with significant effects |

### Key Compliance Mechanisms
- **Privacy Notice** — clear, plain-language notice at point of collection
- **Records of Processing Activities (RoPA)** — internal register of all processing activities (Art. 30)
- **Data Protection Impact Assessment (DPIA)** — mandatory before high-risk processing (Art. 35)
- **Data Processing Agreement (DPA / Art. 28)** — contract binding every processor
- **International Transfers** — data leaving EEA requires adequate protection: adequacy decision, SCCs (Standard Contractual Clauses), BCRs (Binding Corporate Rules)
- **Breach Notification** — 72 hours to supervisory authority; individuals if high risk to their rights

### Enforcement Highlights
- Meta: €1.2B (2023) — unlawful US data transfers
- Amazon: €746M (2021) — targeted advertising without valid consent
- Google (France): €150M (2022) — difficult cookie rejection

---

## CCPA / CPRA — Deep Dive

### Scope
Applies to for-profit businesses that do business in California AND meet **any one** of:
- Annual gross revenue > $25M
- Buys, sells, or receives for commercial purposes personal information of ≥100,000 CA residents/households per year
- Derives ≥50% of annual revenues from selling/sharing personal information

### Key Definitions
- **Personal Information (PI):** broad — name, email, IP address, browsing history, purchase history, geolocation, inferences about preferences. Explicitly includes household-level data.
- **Sensitive Personal Information (SPI):** SSN, financial account credentials, health data, precise geolocation, race, religion, sexual orientation — requires opt-in and right to limit use
- **Sale:** broadly defined to include sharing data for cross-context behavioural advertising (even without money changing hands)
- **Service Provider:** equivalent to GDPR processor — receives data under contract, restricted use
- **Contractor:** new CPRA category for data shared (not sold) for business purposes

### Individual Rights
| Right | Detail |
|---|---|
| Right to know | What PI is collected, the sources, business purpose, and third parties it's shared with |
| Right to delete | Delete PI held by the business and direct service providers to delete |
| Right to opt-out of sale/sharing | "Do Not Sell or Share My Personal Information" link required on homepage |
| Right to correct | Correct inaccurate PI (added by CPRA) |
| Right to limit use of SPI | Restrict use of sensitive PI to necessary purposes (added by CPRA) |
| Right to non-discrimination | Cannot be penalised for exercising privacy rights |
| Right to opt-in (for minors) | Under 16 must affirmatively opt-in to sale/sharing |

### CCPA vs. GDPR Key Differences
| Dimension | GDPR | CCPA/CPRA |
|---|---|---|
| Model | Opt-in (requires legal basis before processing) | Opt-out (can process until consumer objects to sale/sharing) |
| Scope trigger | Any processing of EU resident data | Business size/revenue thresholds |
| B2B data | Covered | Largely exempt (employee/B2B data exemptions largely retained under CPRA) |
| Health data | Covered as special category | Overlaps with HIPAA; HIPAA-covered entities largely exempt from CCPA for PHI |
| DPA/DPO requirement | Yes | No formal DPO requirement; CPRA creates California Privacy Protection Agency (CPPA) |

---

## HIPAA — Deep Dive

### Scope
Applies to **Covered Entities** and their **Business Associates** in the US:
- **Covered Entities:** healthcare providers (hospitals, physicians, pharmacies), health plans (insurers, HMOs), healthcare clearinghouses
- **Business Associates (BAs):** any third party that creates, receives, maintains, or transmits PHI on behalf of a covered entity — EHR vendors, cloud providers, analytics companies, billing services
- **BA Agreement (BAA):** mandatory contract binding BAs to HIPAA obligations

### Protected Health Information (PHI)
PHI is individually identifiable health information held or transmitted in any form (electronic = ePHI) that relates to:
- Past, present, or future physical or mental health condition
- Provision of healthcare
- Payment for healthcare

**18 HIPAA identifiers** that make health data PHI (if linked to health info) include: name, address, dates (except year), phone, fax, email, SSN, MRN, account numbers, certificate/license numbers, URLs, IP addresses, biometric identifiers, full-face photographs, geographic subdivisions smaller than state.

**De-identification methods:**
- **Safe Harbor:** remove all 18 identifiers + no actual knowledge residual risk
- **Expert Determination:** statistical/scientific methods certifying very small re-identification risk

### Three HIPAA Rules

**1. Privacy Rule (45 CFR Parts 160, 164 Subparts A & E)**
- Establishes permitted uses and disclosures of PHI
- Core principle: **Minimum Necessary** — use, disclose, or request only the minimum PHI needed for the purpose
- Permitted uses without authorisation: Treatment, Payment, Operations (TPO); public health; research with IRB waiver; law enforcement; limited data sets
- Requires patient **Authorisation** for other uses (marketing, sale of PHI, psychotherapy notes)
- Patient rights: access, amendment, accounting of disclosures, restriction requests, confidential communications

**2. Security Rule (45 CFR Parts 160, 164 Subparts A & C)**
- Applies specifically to **ePHI**
- Requires implementation of **Administrative, Physical, and Technical Safeguards**

| Safeguard Type | Examples |
|---|---|
| Administrative | Security officer, risk analysis, workforce training, access management policies, contingency planning |
| Physical | Facility access controls, workstation use policies, device and media controls |
| Technical | Access controls (unique user IDs, automatic logoff), audit controls, integrity controls, transmission security (encryption) |

- Safeguards are **scalable** — appropriate to size, complexity, and capabilities of the covered entity
- Risk Analysis is mandatory and must be documented; this is the most-cited finding in OCR audits

**3. Breach Notification Rule (45 CFR Parts 160, 164 Subparts A & D)**
- A **breach** is an impermissible use/disclosure of unsecured PHI, presumed unless the CE can demonstrate low probability of compromise (4-factor risk assessment)
- Notification timelines:
  - **Individuals:** without unreasonable delay, within 60 days of discovery
  - **HHS:** within 60 days; breaches affecting <500 individuals → annual log submission
  - **Media (prominent local media):** required if >500 residents of a state/jurisdiction affected
- Safe harbour: PHI that is encrypted per NIST standards or destroyed is "secured" — breach notification not required

### HITECH Act (2009)
- Strengthened HIPAA enforcement; introduced tiered civil penalty structure
- Extended HIPAA obligations directly to Business Associates (previously only contractual)
- Created the Breach Notification Rule (incorporated into HIPAA regulations in 2013 Omnibus Rule)
- Increased maximum penalties to $1.9M per violation category per year

### Common OCR Audit Findings
1. Failure to conduct or document a **risk analysis**
2. Insufficient **access controls** — users with more access than their role requires
3. Lack of **Business Associate Agreements** with vendors handling ePHI
4. Missing or outdated **workforce training**
5. No **encryption** of ePHI on portable devices

---

## GDPR × HIPAA Interaction (Multi-national Clinical Trials)

When a US pharma company runs a clinical trial collecting health data from EU participants:
- GDPR applies to EU subjects' data (health data = special category → explicit consent or research derogation required)
- HIPAA applies if a US covered entity or BA handles the data
- Both sets of rights must be honoured simultaneously
- Key tension: GDPR's right to erasure vs. GCP requirement to retain trial data for 15+ years — resolved by Art. 17(3)(d): erasure doesn't apply where processing is necessary for archiving/research in the public interest

---

## Common Interview Angles

- "What are the main differences between GDPR, CCPA, and HIPAA?"
- "What is PHI under HIPAA? How is it de-identified?"
- "Under GDPR, what are the six lawful bases for processing personal data?"
- "What does 'minimum necessary' mean under HIPAA, and how do you implement it in a data platform?"
- "How would you design a data architecture to support GDPR's right to erasure at scale?"
- "A vendor wants to use patient data for AI model training. What privacy considerations apply?"
- "What is a DPIA and when is one required?"
- "How does CCPA differ from GDPR in its approach to consent?"

---

## References

- GDPR full text: gdpr-info.eu
- EDPB guidelines: edpb.europa.eu
- CCPA/CPRA text: oag.ca.gov/privacy/ccpa
- HHS HIPAA homepage: hhs.gov/hipaa
- HHS Guidance on De-identification: hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification
- NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule
