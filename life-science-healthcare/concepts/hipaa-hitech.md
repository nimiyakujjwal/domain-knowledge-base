# Concept: HIPAA & HITECH — Healthcare Data Privacy

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Regulatory Compliance / Data Privacy  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

HIPAA (Health Insurance Portability and Accountability Act, 1996) is the primary US federal law governing the privacy and security of patient health information. HITECH (Health Information Technology for Economic and Clinical Health Act, 2009) strengthened HIPAA enforcement and extended its obligations to technology vendors handling health data. Together they define how Protected Health Information (PHI) must be protected across the entire healthcare ecosystem.

For full side-by-side comparison with GDPR and CCPA, see [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../../cross-domain/data-privacy-gdpr-ccpa-hipaa.md).

---

## Who Must Comply

**Covered Entities (CEs):**
- Healthcare providers that transmit PHI electronically (hospitals, physicians, pharmacies, labs)
- Health plans (insurance companies, HMOs, Medicare/Medicaid)
- Healthcare clearinghouses (entities processing non-standard health info into standard format)

**Business Associates (BAs):**
Any organisation that creates, receives, maintains, or transmits PHI *on behalf of* a covered entity — including:
- EHR/EMR vendors (Epic, Cerner)
- Cloud and hosting providers (AWS, Azure — when storing ePHI)
- CROs and data analytics firms handling clinical data
- Billing services, legal firms, IT support accessing ePHI

A **Business Associate Agreement (BAA)** is a mandatory contract that binds BAs to HIPAA obligations. Without a BAA, sharing PHI with a vendor is itself a HIPAA violation.

---

## What Is PHI?

PHI is individually identifiable health information — any data that:
1. Relates to past, present, or future physical/mental health, healthcare provision, or payment; **and**
2. Can identify the individual (directly or indirectly)

**The 18 HIPAA identifiers** — if any of these are present alongside health data, it is PHI:

| # | Identifier |
|---|---|
| 1 | Names |
| 2 | Geographic data smaller than state (street, city, zip) |
| 3 | Dates (except year) directly related to an individual — DOB, admission, discharge, death |
| 4 | Phone numbers |
| 5 | Fax numbers |
| 6 | Email addresses |
| 7 | Social Security Numbers |
| 8 | Medical record numbers |
| 9 | Health plan beneficiary numbers |
| 10 | Account numbers |
| 11 | Certificate/license numbers |
| 12 | Vehicle identifiers and serial numbers (incl. licence plates) |
| 13 | Device identifiers and serial numbers |
| 14 | Web URLs |
| 15 | IP addresses |
| 16 | Biometric identifiers (fingerprints, voiceprints) |
| 17 | Full-face photographs and comparable images |
| 18 | Any other unique identifying number or code |

**ePHI** = PHI in electronic form — governed additionally by the Security Rule.

---

## De-identification

De-identified data is **not PHI** and falls outside HIPAA. Two methods:

| Method | Approach |
|---|---|
| **Safe Harbor** | Remove all 18 identifiers. Organisation has no actual knowledge that residual information could re-identify an individual. |
| **Expert Determination** | A qualified statistician applies scientific methods and certifies that re-identification risk is very small. More flexible — some identifiers may be retained if statistical risk is low. |

**Important:** De-identification is irreversible for Safe Harbor purposes. Re-identified data immediately reverts to PHI status.

---

## The Three HIPAA Rules

### 1. Privacy Rule
Governs all forms of PHI (paper, electronic, oral).

**Permitted uses and disclosures without patient authorisation:**
- **TPO** (Treatment, Payment, Healthcare Operations) — the most important exception
- Public health activities (CDC reporting, disease surveillance)
- Research with a proper IRB waiver or limited dataset agreement
- Law enforcement (limited)
- National security and intelligence

**Requires patient written Authorisation for:**
- Marketing communications
- Sale of PHI
- Most research uses where a waiver is not granted
- Psychotherapy notes (stricter than regular PHI)

**Minimum Necessary Standard:**
Covered entities must make reasonable efforts to limit PHI to the minimum necessary to accomplish the purpose — applies to uses, disclosures, and requests. Exception: treatment (clinicians can share what they need).

**Patient Rights under the Privacy Rule:**
- Right to access their own PHI (within 30 days; $6.50 max copying fee under 2021 rule)
- Right to request amendment of inaccurate records
- Right to an accounting of disclosures (when PHI was disclosed outside TPO)
- Right to request restrictions on certain disclosures
- Right to confidential communications (e.g. call on mobile, not home phone)

### 2. Security Rule
Applies only to **ePHI**. Requires covered entities and BAs to implement Administrative, Physical, and Technical safeguards — calibrated to their size and risk profile.

**Required vs. Addressable specifications:**
- **Required:** must implement (e.g. unique user identification, emergency access procedure)
- **Addressable:** must assess, and either implement or document why an alternative is equivalent (e.g. encryption — technically addressable, but in practice expected)

Key required controls:
- **Risk Analysis** — ongoing assessment of ePHI risks and vulnerabilities (most-cited OCR finding when missing)
- **Risk Management** — implement security measures to reduce risks to reasonable/appropriate level
- **Audit Controls** — hardware, software, and procedural mechanisms to record/examine system activity
- **Transmission Security** — protect ePHI in transit; encryption strongly recommended

### 3. Breach Notification Rule
A breach is an impermissible use or disclosure of unsecured PHI, **presumed** to be a breach unless a 4-factor risk assessment shows low probability of compromise:
1. Nature and extent of PHI involved (identifiers present, likelihood of re-identification)
2. Who accessed or could have accessed the information
3. Whether PHI was actually acquired or viewed
4. Extent to which risk has been mitigated

**Notification timelines:**

| Notify | Timeline | Threshold |
|---|---|---|
| Affected individuals | Without unreasonable delay; ≤60 days | All breaches |
| HHS (OCR) | ≤60 days | All breaches |
| HHS Annual Log | By March 1 following year | Breaches affecting <500 individuals |
| Prominent local media | ≤60 days | Breaches affecting >500 residents of a state |

**Safe harbour:** PHI that is encrypted per NIST standards (AES-128+) or destroyed (shredded/purged) is "secured" — breach notification not triggered.

---

## HITECH Additions (2009)

- Directly extended HIPAA obligations to Business Associates (previously only contractual)
- Introduced **tiered civil penalty structure** (negligence → reasonable cause → wilful neglect — corrected vs. uncorrected)
- Maximum annual penalties now $1.9M per violation category
- Created incentive payments for EHR adoption (Meaningful Use programme)
- Strengthened patient right of access; required electronic copies of ePHI

---

## HIPAA in Clinical Research

Research creates unique HIPAA tensions — health data is intrinsically useful for science but strongly protected:

| Mechanism | When Used |
|---|---|
| **Individual Authorisation** | Standard route — patient signs HIPAA auth (often combined with informed consent) |
| **IRB/Privacy Board Waiver** | Granted when obtaining authorisation is impracticable and research poses minimal privacy risk |
| **Limited Data Set (LDS)** | Strip direct identifiers; use with a Data Use Agreement (DUA); dates and geographic data at city/state level permitted |
| **De-identified Data** | No HIPAA restrictions apply; but Safe Harbor removes most research utility |
| **Preparatory to Research** | Covered entity may access PHI to determine research feasibility — no data may leave the facility |

**GDPR interaction:** Multi-national trials must satisfy both HIPAA (for US subjects / US-based handling) and GDPR (for EU subjects). Health data under GDPR is a special category requiring explicit consent or a specific research derogation.

---

## Key Compliance Checklist

- [ ] All PHI flows mapped (who creates, receives, maintains, transmits)
- [ ] BAAs in place with every Business Associate
- [ ] Privacy Notice (Notice of Privacy Practices) accurate and posted
- [ ] Documented Risk Analysis for ePHI
- [ ] Access controls: unique user IDs, role-based access, automatic logoff
- [ ] ePHI encrypted at rest and in transit
- [ ] Workforce training completed and documented
- [ ] Breach response procedure tested and documented
- [ ] Accounting of disclosures mechanism in place

---

## Common Interview Angles

- "What is PHI? Give examples of what makes data PHI vs. de-identified."
- "What is the minimum necessary standard and how would you implement it in a data warehouse?"
- "Walk me through what happens when a healthcare company discovers a data breach."
- "How do you structure a BAA, and which vendors need one?"
- "How does HIPAA interact with GDPR for a US company running EU clinical trials?"

---

## References

- HHS HIPAA for Professionals: hhs.gov/hipaa/for-professionals
- NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule
- HHS Guidance on De-identification: hhs.gov/hipaa/for-professionals/privacy/special-topics/de-identification
- See also: [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../../cross-domain/data-privacy-gdpr-ccpa-hipaa.md)
