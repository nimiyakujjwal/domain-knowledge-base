# Concept: GDPR & CCPA — Data Privacy in Financial Services

> **Domain:** Banking & Finance  
> **Sub-topic:** Regulatory Compliance / Data Privacy  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

Banks and financial services firms sit at the intersection of nearly every major data privacy regulation — they hold some of the most sensitive personal information that exists (financial history, identity documents, transaction behaviour, creditworthiness) and are subject to GDPR in the EU, CCPA/CPRA in California, and a patchwork of US federal and state laws. Privacy compliance is both a regulatory obligation and a business-critical trust issue.

For the full side-by-side comparison of GDPR, CCPA, and HIPAA see [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../cross-domain/data-privacy-gdpr-ccpa-hipaa.md).

---

## GDPR in Financial Services

### What Data Is Covered?

Banks process vast amounts of personal data:
- **Identity data:** name, address, DOB, passport/ID numbers (collected for KYC)
- **Financial data:** account numbers, transaction history, salary, credit score, investment holdings
- **Behavioural data:** app usage, payment patterns, location (via card transactions)
- **Special categories:** health data (for insurance products, payment protection), political opinions (PEP screening), criminal convictions (AML adverse media checks)

### Lawful Bases Most Relevant to Banking

| Processing Activity | Most Applicable Legal Basis |
|---|---|
| KYC / AML customer onboarding | **Legal obligation** (AML Directives, FATF) |
| Account management, payments | **Contract performance** |
| Fraud detection | **Legitimate interests** (or legal obligation) |
| Marketing / cross-sell | **Consent** (or legitimate interests — contested; ICO guidance favours consent for direct marketing) |
| Regulatory reporting (MiFID, EMIR) | **Legal obligation** |
| Credit scoring | **Legitimate interests** / **contract** — must inform customer and allow objection |
| Profiling for behavioural targeting | **Consent** preferred; legitimate interests may apply with strict balancing test |

### AML / KYC Tension with GDPR

A critical conflict: AML/KYC requires retaining customer data for **5 years after the end of a business relationship** (EU AMLD). GDPR's storage limitation principle says data should not be kept longer than necessary.

Resolution: **Legal obligation** (Art. 6(1)(c)) overrides storage limitation for the retention period mandated by AML law. Banks must document this explicitly in their RoPA and retention schedules.

Similarly, GDPR's right to erasure (Art. 17) does **not** apply where processing is required for compliance with a legal obligation — banks can refuse erasure requests for AML-retained data.

### Automated Decisions in Credit

GDPR Article 22 gives individuals the right not to be subject to solely automated decisions that produce significant legal effects (e.g. loan rejection). Credit scoring is the classic example.

Banks using automated credit scoring must:
- Inform customers of the automated decision
- Allow customers to request human review
- Give customers the ability to contest the decision and express their point of view
- Be able to explain the logic of the model (explainability requirement)

This creates regulatory pressure toward **explainable AI** models (logistic regression, decision trees, scorecards) over black-box models — or deploying model explanation techniques (SHAP, LIME) alongside complex models.

### Key GDPR Compliance Obligations for Banks

| Obligation | Detail |
|---|---|
| Records of Processing Activities (RoPA) | Map every processing activity: purpose, legal basis, data categories, retention, third parties |
| Data Protection Impact Assessment (DPIA) | Mandatory before any high-risk processing — profiling at scale, new surveillance systems, large-scale special-category data |
| Data Protection Officer (DPO) | Required for large-scale systematic monitoring (retail banks qualify) — must be independent, cannot be the CCO/General Counsel |
| International Transfers | Transfers outside EEA require safeguards: adequacy decision (UK, Switzerland, Japan), Standard Contractual Clauses (US), or Binding Corporate Rules for intra-group |
| Breach Notification | 72-hour notification to DPA + individual notification if high risk |
| Privacy by Design | GDPR Art. 25: embed privacy controls into systems at design stage, not as an afterthought |

---

## CCPA / CPRA in Financial Services

### Who It Applies To in FS

The **Gramm-Leach-Bliley Act (GLBA)** provides a partial exemption: CCPA does not apply to personal information collected by financial institutions subject to GLBA's privacy provisions **and** covered under GLBA's data categories. In practice:
- **Core banking data** (account info, transaction history) → GLBA exemption likely applies
- **Marketing data, website analytics, advertising cookies** → CCPA likely applies (not GLBA-covered)
- **Employee data** → CPRA extended privacy rights to employees from Jan 2023

This means most large financial institutions maintain a **dual compliance programme**: GLBA for core customer financial data, CCPA/CPRA for digital and marketing data.

### Practical CCPA Obligations That Remain

Even with GLBA partial exemption, banks must:
- Post a **"Do Not Sell or Share My Personal Information"** link if they share any data with advertising networks
- Respond to **consumer requests to know** what data is collected outside GLBA-covered categories
- Honour **opt-out requests** for cross-context behavioural advertising
- Implement **sensitive PI restrictions** for data like precise geolocation, SSN (if not GLBA-covered in context)

### CCPA vs. GDPR: Practical Differences for FS Teams

| Dimension | GDPR | CCPA |
|---|---|---|
| Model | Opt-in (need legal basis first) | Opt-out (can process; consumer can opt out of sale/sharing) |
| Consent for marketing | Explicit consent often required | Opt-out sufficient unless sensitive PI |
| Employee data | Covered from day one | Covered from Jan 2023 (CPRA) |
| B2B / prospect data | Covered | GLBA partial exemption; B2B exemption still debated |
| Right to explanation | Art. 22 explicit right re automated decisions | No equivalent for credit specifically |

---

## US Federal Privacy Laws Relevant to Banking

Beyond CCPA, financial services firms face a federal patchwork:

| Law | Scope |
|---|---|
| **GLBA Privacy Rule** | Annual privacy notices; opt-out of sharing with non-affiliated third parties |
| **GLBA Safeguards Rule (updated 2023)** | Information security programme for customer financial data; now requires encryption, MFA, access controls, incident response |
| **Fair Credit Reporting Act (FCRA)** | Governs use of consumer credit information; adverse action notices; dispute rights |
| **Equal Credit Opportunity Act (ECOA)** | Prohibits discrimination in credit decisions; intersects with AI fairness |
| **Right to Financial Privacy Act** | Restricts government access to customer financial records |
| **Bank Secrecy Act (BSA)** | Requires SAR and CTR filings; record retention for AML |

---

## Key Compliance Architecture Patterns

**Data Inventory / RoPA**  
Build a comprehensive map of all personal data flows: what data, where collected, for what purpose, legal basis, who it's shared with, retention period. Required by GDPR Art. 30; best practice for CCPA too.

**Consent Management Platform (CMP)**  
For digital channels: granular consent collection and storage, preference centre, cookie banner that is GDPR- and CCPA-compliant. Vendors: OneTrust, TrustArc, Cookiebot.

**Privacy-Enhancing Technologies (PETs)**  
- **Tokenisation / Pseudonymisation:** replace direct identifiers with tokens; reduces GDPR risk (pseudonymised data still personal data, but lower-risk)
- **Differential Privacy:** add calibrated statistical noise to aggregate outputs; used by Apple, US Census Bureau
- **Federated Learning:** train ML models on distributed data without centralising it — relevant for multi-party credit analytics

**Data Subject Request (DSR) Fulfilment**  
Automate the intake, routing, and fulfilment of access/deletion/portability requests within mandated timelines. Manual processes fail at scale.

---

## Common Interview Angles

- "How does GDPR affect how a bank can use customer transaction data for marketing?"
- "What is the GLBA–CCPA interaction and where does the exemption end?"
- "How would you handle a customer's right-to-erasure request when AML rules require 5-year retention?"
- "What is the Art. 22 right regarding automated decisions, and what does it mean for credit scoring models?"
- "How would you design a consent management system for a retail bank's mobile app?"

---

## References

- GDPR full text: gdpr-info.eu
- CCPA/CPRA: oag.ca.gov/privacy/ccpa
- FTC GLBA Safeguards Rule (2023): ftc.gov
- ICO Guidance — Financial Services and GDPR: ico.org.uk
- See also: [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../cross-domain/data-privacy-gdpr-ccpa-hipaa.md)
