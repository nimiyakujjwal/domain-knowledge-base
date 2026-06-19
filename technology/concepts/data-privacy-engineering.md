# Concept: Data Privacy Engineering — Building GDPR, CCPA & HIPAA-Compliant Systems

> **Domain:** Technology  
> **Sub-topic:** Data Governance / Security / Compliance  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

Data privacy is an engineering discipline, not just a legal one. Building systems that are compliant with GDPR, CCPA, and HIPAA by design — rather than bolted on after audit findings — requires deliberate architecture decisions at every layer: storage, pipelines, APIs, ML models, and access controls. This concept covers the technical patterns that operationalise privacy regulations.

For the regulatory detail of each law see [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../cross-domain/data-privacy-gdpr-ccpa-hipaa.md).

---

## Privacy by Design (GDPR Art. 25)

GDPR mandates **data protection by design and by default** — privacy controls must be built into systems from the start, not added later. The seven foundational principles (Cavoukian, 1990s, codified in GDPR):

1. **Proactive, not reactive** — anticipate and prevent privacy risks before they materialise
2. **Privacy as the default setting** — the strictest privacy settings apply automatically; users must opt-in to share more
3. **Privacy embedded into design** — not a bolt-on; integral to system architecture
4. **Full functionality** — privacy and functionality are not zero-sum (avoid false trade-offs)
5. **End-to-end security** — data protected throughout its lifecycle, including deletion
6. **Visibility and transparency** — operations remain visible and verifiable
7. **Respect for user privacy** — user-centric design; strong individual rights

In practice this means: minimum data collection, purpose-bound storage, automatic expiry, clear consent flows, and auditable access.

---

## Technical Privacy Patterns

### 1. Pseudonymisation and Tokenisation

**Pseudonymisation:** Replace direct identifiers with a pseudonym (token or hash) while keeping a mapping table that allows re-identification under controlled conditions.  
- GDPR recognises pseudonymised data as lower risk (Art. 25, Recital 26) but it remains personal data.
- Common pattern: store the mapping table in a separate, highly controlled system (e.g. AWS KMS-backed secrets store); analytical systems only see tokens.

**Tokenisation:** Similar to pseudonymisation but typically one-way — tokens are not designed to be reversed. Used for payment card data (PCI DSS), HIPAA identifiers.

```
Raw record:   { name: "Alice Smith", dob: "1985-03-12", diagnosis: "T2D" }
Tokenised:    { patient_id: "tok_a3f9c2", dob_year: 1985, diagnosis_code: "E11" }
Mapping DB:   { tok_a3f9c2 → "Alice Smith", "1985-03-12" }  ← access-controlled vault
```

### 2. Encryption

**At rest:** AES-256 for databases and object storage. Managed via cloud KMS (AWS KMS, Azure Key Vault, GCP Cloud KMS). HIPAA considers encrypted ePHI "secured" — breach notification not required if keys not compromised.

**In transit:** TLS 1.2+ mandatory; TLS 1.3 preferred. Applies to all API calls, database connections, message queues.

**Envelope encryption:** Data encrypted with a data encryption key (DEK); DEK encrypted with a key encryption key (KEK) held in KMS. Rotating the KEK doesn't require re-encrypting all data.

**Field-level encryption:** Encrypt sensitive fields individually (SSN, credit card, DOB) rather than the whole record — allows analytics on non-sensitive fields without decryption.

### 3. Data Minimisation

Collect only what is needed for the stated purpose. Architecture patterns:

- **Schema design:** avoid storing raw identifiers when an opaque ID suffices
- **API design:** return only fields the caller is authorised to receive; server-side filtering, not client-side hiding
- **Feature stores for ML:** store derived features, not raw PII — model never touches name/address/SSN
- **Event streams:** strip PII fields at the Kafka producer level using a schema with field masking (Confluent Schema Registry + field-level encryption)

### 4. Data Retention and Automated Deletion

Every personal data store must have a retention policy. Implement automated enforcement:

- **TTL (Time-To-Live):** supported natively in DynamoDB, Redis, Cassandra, MongoDB — records self-delete at expiry
- **Partitioned tables:** partition by `ingestion_date`; drop old partitions rather than row-level deletes (performant at scale in Snowflake, BigQuery, Delta Lake)
- **Soft delete + hard delete pipeline:** mark records deleted immediately (satisfies right-to-erasure UX); scheduled job performs physical deletion and updates downstream caches/search indexes
- **Immutable systems (data lakes):** right-to-erasure is hard on immutable storage; common pattern: pseudonymise at ingest, delete the mapping record — effective erasure without rewriting immutable files

### 5. Access Controls

**RBAC (Role-Based Access Control):** users assigned roles; roles granted permissions to data assets. Industry standard for warehouse and BI tools.

**ABAC (Attribute-Based Access Control):** finer-grained — access based on attributes of user, resource, and environment. E.g. "users in the EU region may only access EU customer records."

**Column-level security:** supported in Snowflake, BigQuery, Databricks — restrict sensitive columns (SSN, DOB) to specific roles without duplicating tables.

**Dynamic data masking:** return masked values (`***-**-1234`) for users without full access; full values only for authorised roles. Native in Snowflake, Azure SQL.

**Least privilege principle:** every service, pipeline, and analyst account gets minimum permissions. Avoid shared service accounts. Use IAM roles, not static keys.

### 6. Audit Logging

Every access to personal data must be logged for HIPAA (Security Rule: Audit Controls) and is best practice for GDPR accountability:

- Log: who accessed what data, when, from where, for what purpose
- Logs must be tamper-evident; store in append-only system (CloudTrail, immutable S3 bucket, Splunk)
- Retention: HIPAA suggests 6 years for ePHI audit logs; GDPR accountability principle requires demonstrability for duration of processing + limitation period

### 7. Consent Management Architecture

For GDPR (opt-in) and CCPA (opt-out tracking):

```
User consent action
       ↓
Consent Management Platform (CMP)
       ↓
Consent Store (append-only audit log)   ←→  Preference Centre (user self-service)
       ↓
Identity Resolution Layer
       ↓
Downstream systems (CDP, analytics, email) only receive data for consented purposes
```

Key requirements:
- Consent must be **granular** (one consent = one purpose)
- **Withdrawable at any time** — withdrawal must propagate to all downstream systems
- **Timestamped and versioned** — record which privacy policy version was in force when consent was given
- Consent store is the system of record; all other systems query it before processing

### 8. Data Subject Request (DSR) Fulfilment Pipeline

At scale, manual DSR handling is not viable. Automate:

```
DSR Request (portal/email) → Identity Verification → Data Discovery
       ↓
Right: Access → generate report of all personal data across systems
Right: Erasure → trigger deletion jobs across all stores + propagate to processors
Right: Portability → export in machine-readable format (JSON/CSV)
       ↓
Response within 30 days (GDPR) / 45 days (CCPA) → Audit log entry
```

Tooling: OneTrust, Transcend, Osano (specialist); or build on top of a data catalogue (Collibra, Alation) with custom workflow automation.

---

## Privacy-Enhancing Technologies (PETs)

| Technology | What It Does | Use Case |
|---|---|---|
| **Differential Privacy** | Adds calibrated noise to query outputs so individual records can't be inferred | Publishing aggregate statistics; ML training on sensitive data |
| **Federated Learning** | Train ML models on distributed data without centralising it | Multi-hospital ML models; cross-bank fraud models |
+ **Homomorphic Encryption** | Compute on encrypted data without decrypting | Highly experimental; cloud analytics on regulated data |
| **Secure Multi-Party Computation (SMPC)** | Multiple parties jointly compute a function without revealing inputs | Credit scoring across banks without sharing raw customer data |
| **Synthetic Data** | Generate statistically representative but fictitious data | Dev/test environments; ML training without real PHI |

---

## HIPAA Technical Safeguards — Implementation Checklist

| Safeguard | Implementation |
|---|---|
| Unique user identification | No shared accounts; SSO with MFA; service accounts per-system |
| Emergency access procedure | Break-glass process with audit log for emergency PHI access |
| Automatic logoff | Session timeout after inactivity in all ePHI-touching applications |
| Encryption and decryption | AES-256 at rest; TLS 1.2+ in transit; key management via KMS |
| Audit controls | Immutable access logs; SIEM integration for anomaly detection |
| Integrity controls | Hash verification for ePHI files; signed audit trails |
| Transmission security | TLS everywhere; no PHI over unencrypted channels (email → secure message) |

---

## GDPR Architecture Decisions

| Decision | Privacy-safe choice |
|---|---|
| EU user data residency | Deploy EU region + restrict cross-region replication; use `eu-west` not `us-east` for EU data |
| Log aggregation | Strip or mask PII in logs at source before sending to centralised logging (Elastic, Datadog) |
| Analytics | Use pseudonymised or aggregated data in BI tools; raw PII stays in access-controlled source |
| AI/ML training | Train on anonymised or synthetic data where possible; document legal basis if training on real personal data |
| Third-party integrations | Verify all vendors have a DPA/GDPR-compliant sub-processor agreement before sending personal data |

---

## Common Interview Angles

- "How would you design a data platform to support GDPR's right to erasure at scale?"
- "What is pseudonymisation and how is it different from anonymisation under GDPR?"
- "How do you implement column-level security in a data warehouse?"
- "Explain differential privacy. Where would you use it in a healthcare or banking context?"
- "How does HIPAA's encryption requirement affect your cloud architecture choices?"
- "A data scientist wants to use raw customer records to train an ML model. Walk me through the privacy considerations."
- "How would you build a consent management system that supports both GDPR and CCPA requirements?"

---

## References

- GDPR full text: gdpr-info.eu
- NIST SP 800-66 Rev. 2: Implementing the HIPAA Security Rule
- NIST Privacy Framework: nist.gov/privacy-framework
- ENISA: Privacy by Design recommendations (enisa.europa.eu)
- See also: [cross-domain/data-privacy-gdpr-ccpa-hipaa.md](../cross-domain/data-privacy-gdpr-ccpa-hipaa.md)
