# Data Governance — Cross-Domain Reference

> **Domains:** All  
> **Last updated:** 2026-06-19

---

## Summary

Data governance is the set of policies, processes, roles, and standards that ensure data is accurate, consistent, secure, and used appropriately across an organisation. It appears in every domain — with different regulatory drivers but the same underlying disciplines.

---

## Core Components

| Component | Description |
|---|---|
| Data Ownership | Business or domain team accountable for data quality and definitions |
| Data Stewardship | Operational role enforcing standards day-to-day |
| Data Catalogue | Inventory of datasets with metadata, lineage, and classifications (Collibra, Alation) |
| Data Quality | Rules and metrics (completeness, accuracy, timeliness, uniqueness) — enforced via dbt tests, Great Expectations |
| Master Data Management (MDM) | Single authoritative source for shared entities (customer, product, organisation) |
| Data Lineage | End-to-end traceability from source to consumption — critical for regulatory reporting |
| Data Classification | Labelling by sensitivity (PII, confidential, public) to drive access controls |
| Access Control | RBAC / ABAC policies; principle of least privilege |

---

## Domain-Specific Drivers

| Domain | Key Governance Driver | Relevant Standard / Regulation |
|---|---|---|
| Life Science & Healthcare | Patient data privacy, clinical data integrity | HIPAA, GDPR, ALCOA+, 21 CFR Part 11 |
| Banking & Finance | Regulatory reporting accuracy, AML/KYC records | BCBS 239, GDPR, MiFID II transaction reporting |
| Technology | Cloud data residency, AI model governance | GDPR, EU AI Act, ISO 27001 |
| Insurance | Actuarial data integrity, claims records | Solvency II, GDPR |

---

## BCBS 239 — Risk Data Aggregation (Banking-specific)

BCBS 239 is the Basel Committee principle for risk data aggregation and reporting. It requires G-SIBs to:
- Maintain data accuracy and integrity for risk reports
- Ensure data can be aggregated quickly (e.g. within hours in a stress scenario)
- Provide clear metadata and lineage for every risk metric

Widely regarded as the most demanding data governance standard in financial services.

---

## Common Interview Angles

- "How would you set up a data governance framework for a new data platform?"
- "What is the difference between a data owner and a data steward?"
- "How does GDPR affect your data architecture decisions?"
- "How do you ensure regulatory reporting data is accurate and auditable?"

---

## References

- DAMA DMBOK (Data Management Body of Knowledge)
- BCBS 239: Principles for effective risk data aggregation (bis.org)
- GDPR: regulation (EU) 2016/679
