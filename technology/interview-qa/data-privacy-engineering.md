# Interview Q&A — Data Privacy Engineering

> **Domain:** Technology  
> **Sub-topic:** GDPR, CCPA, HIPAA — Engineering & Architecture  
> **Difficulty:** Intermediate–Advanced  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. How would you design a data platform to support GDPR's right to erasure at scale?

**What the interviewer is testing:** System design applied to privacy; awareness of the tension between immutable storage and deletion obligations.

**Model Answer:**

Right to erasure (GDPR Art. 17) is one of the hardest requirements to implement in a modern data platform because many storage systems are designed to be append-only or immutable. The key is designing for erasure from the start, not retrofitting it.

**The core strategy: pseudonymise at ingest, delete the mapping.**

```
Ingestion  →  Replace PII with opaque token (tok_abc123)
               store token ↔ real identity in a controlled Identity Vault
               all downstream stores only see the token

Erasure request  →  delete the token from the Identity Vault
                    the downstream data remains, but is now effectively anonymised
                    (no path from token back to real person)
```

This avoids rewriting immutable data (Parquet files in S3, Delta Lake, BigQuery tables) — which is expensive and brittle.

**For mutable stores (databases, data warehouses):**
- Implement a **soft-delete + hard-delete pipeline**: set `deleted_at` immediately (satisfies UX); a scheduled job performs physical deletion across all tables 24–48 hours later.
- Use **partitioned tables** by date — dropping a partition is far more efficient than row-level deletes across billions of rows.
- **Cascade** to all downstream stores: caches (Redis), search indexes (Elasticsearch), data copies sent to processors, backups.

**Backup caveat:** GDPR doesn't require you to restore and re-delete backups in real time — but deleted data must be purged when the backup is next accessed or rotated. Document this in your data retention policy.

**Data Subject Request pipeline:**
Track every erasure request with a job that verifies completion across all registered data stores. Build on your data catalogue (Collibra, Alation) or a purpose-built DSR tool (Transcend, OneTrust). Alert on any store that misses the deadline.

**Key Points to Hit:**
- Pseudonymisation-at-ingest is the most scalable approach
- Partition-based deletion over row-level deletes
- Backup handling (policy-based, not real-time)
- Propagation to processors

**Follow-up Questions to Expect:**
- "What if the data is in a data lake with Parquet files?"
- "How would you handle an immutable audit log that contains PII?"

---

### Q2. What is pseudonymisation, and how is it different from anonymisation under GDPR?

**What the interviewer is testing:** GDPR definitions; practical architecture implications.

**Model Answer:**

**Anonymisation** removes personal data from GDPR's scope entirely. The standard is high: the data must not be re-identifiable by any means reasonably likely to be used by the controller or any third party. The WP29/EDPB have consistently said this is difficult to achieve in practice for large datasets.

**Pseudonymisation** (GDPR Art. 4(5)) replaces identifying fields with an artificial identifier (pseudonym) so the data can no longer be attributed to a specific person **without the use of additional information** — and that additional information is kept separately with appropriate controls.

| Dimension | Anonymisation | Pseudonymisation |
|---|---|---|
| GDPR scope | Outside GDPR — no longer personal data | Still personal data — GDPR applies |
| Reversibility | Irreversible by design | Reversible with the mapping key |
| Risk reduction | Eliminates privacy risk | Reduces privacy risk; mitigating factor |
| GDPR benefit | No obligations apply | Enables processing under legitimate interests; Art. 89 research exemptions; lower DPA enforcement risk |
| Common confusion | Often claimed; rarely achieved | Practical and widely applicable |

**Engineering implication:**
- Pseudonymised data in your analytics warehouse is still subject to GDPR obligations (access controls, retention, DSR fulfilment) — you cannot treat it as "safe" just because names are replaced with tokens.
- The **mapping table** (token ↔ real identity) is itself highly sensitive PII and must be stored in a separate, access-controlled vault with strict need-to-know access.
- Deleting the mapping record is "effective erasure" — the canonical approach for immutable data stores.

**Key Points to Hit:**
- Pseudonymised data is still personal data under GDPR (this is commonly misunderstood)
- Anonymisation is the only way to exit GDPR scope — and the bar is high
- Mapping table is the critical control point

---

### Q3. How would you implement a consent management system that satisfies both GDPR and CCPA?

**What the interviewer is testing:** Cross-regulation architecture; consent lifecycle; practical engineering.

**Model Answer:**

GDPR and CCPA take different approaches to consent, but a unified architecture can satisfy both:

| Dimension | GDPR | CCPA |
|---|---|---|
| Model | Opt-in (need consent before processing for most purposes) | Opt-out (can process until consumer opts out of sale/sharing) |
| Granularity | Per purpose (analytics, marketing, profiling — separate consents) | Per data use category (sale, sharing, sensitive PI) |
| Evidence | Timestamp, policy version, channel of capture required | Opt-out preference recorded + honoured |

**Architecture:**

```
User-facing layer
├── Cookie banner / preference centre (web)  → GDPR: opt-in per purpose
│                                             CCPA: "Do Not Sell or Share" link
└── In-app consent screens                   → mobile SDK

Consent Management Platform (CMP)
├── Consent Store (append-only audit log)    ← source of truth
│   Record: { userId, purpose, status (granted/denied/withdrawn),
│             timestamp, policyVersion, channel }
└── Preference Centre API                   ← self-service for users

Identity Resolution Layer
└── Map anonymous cookie IDs → authenticated user IDs on login

Downstream enforcement
├── CDP / Marketing Platform                 → only receives IDs with granted consent for that purpose
├── Analytics Platform                       → queries consent store before processing
├── Ad Network integration                   → suppression list fed from CCPA opt-outs
└── Email / SMS platform                     → consent gate before every send
```

**Key requirements:**
- **Granularity:** one consent record per purpose, not a single "accept all" blob.
- **Withdrawability:** withdrawal must propagate to all downstream systems within the SLO. This is an engineering problem — use an event-driven architecture (Kafka consent events) so downstream systems update in near-real-time.
- **Versioning:** when the privacy policy changes, existing consents referencing the old version may need to be refreshed — track policy version on every consent record.
- **Proof:** the consent store is the system of record. It must be tamper-evident (append-only, or cryptographically signed).
- **CCPA:** maintain a suppression list of opted-out California users; export it to any system that might "sell or share" their data; review quarterly.

**Key Points to Hit:**
- GDPR opt-in vs. CCPA opt-out — different models, unified store
- Event-driven propagation (not batch) for withdrawal
- Append-only audit log as the legal system of record

---

### Q4. How does HIPAA's Security Rule affect cloud architecture choices?

**What the interviewer is testing:** HIPAA technical safeguards mapped to cloud; practical security engineering.

**Model Answer:**

HIPAA's Security Rule requires covered entities and BAs to implement administrative, physical, and technical safeguards for ePHI. In a cloud environment, this shapes several architecture decisions:

**1. Choose HIPAA-eligible services and sign a BAA.**
AWS, Azure, and GCP all offer HIPAA-eligible service portfolios and provide BAAs. You must identify which services in your architecture process ePHI and confirm each is on the HIPAA-eligible list. Non-eligible services (e.g. some AI/ML preview features) cannot touch ePHI without a specific exemption or data transformation first.

**2. Encryption at rest and in transit.**
- All ePHI at rest must be encrypted — AES-256 via the cloud provider's managed KMS (AWS KMS, Azure Key Vault, GCP CMEK). Use customer-managed keys (CMEK) where possible for stronger control.
- All ePHI in transit must use TLS 1.2+. Disable older protocols.
- Encryption is technically "addressable" under HIPAA, but OCR expects it in virtually all circumstances — treat it as required.

**3. Access controls.**
- Unique user identification: no shared accounts; enforce MFA via SSO (Okta, Azure AD, AWS SSO).
- Role-based access: IAM roles with least privilege; service accounts per-workload (not shared keys).
- Automatic logoff: configure session timeouts on all ePHI-touching applications and management consoles.

**4. Audit controls.**
- Enable CloudTrail (AWS) / Activity Log (Azure) / Cloud Audit Logs (GCP) for all ePHI stores.
- Ship logs to an immutable, access-controlled SIEM. Retain for minimum 6 years (HIPAA documentation retention requirement).
- Alert on anomalous access patterns (unusual volume, off-hours access, access from new IPs).

**5. Emergency access / contingency planning.**
HIPAA requires a contingency plan including: data backup, disaster recovery, emergency mode operation, and testing. In cloud: multi-AZ deployment + cross-region backup for ePHI stores; documented runbooks for emergency PHI access.

**6. Network segmentation.**
ePHI workloads in a dedicated VPC / subnet with strict security group rules. No ePHI data in shared development environments. Separate accounts for production ePHI (AWS Control Tower / Azure Landing Zones pattern).

**Key Points to Hit:**
- BAA requirement for cloud vendors — mention AWS/Azure/GCP all offer them
- Encryption: both at rest (KMS/CMEK) and in transit (TLS) — treat as required, not optional
- IAM / least privilege + MFA as technical safeguard implementations
- Audit logs: immutable, retained 6 years, SIEM integration

---

## Tips for This Topic

- For data engineering roles: always connect privacy regulations to concrete patterns — pseudonymisation, column-level security, partition-based deletion, consent propagation. Vague answers about "following GDPR" don't demonstrate engineering competence.
- For architecture/solutions roles: DPIA and Privacy by Design (Art. 25) show strategic awareness — mention them for design-heavy questions.
- Know the **BAA** requirement cold for any cloud/healthtech context — interviewers frequently use it as a litmus test for HIPAA familiarity.
- On CCPA: showing awareness of the GLBA exemption and the gap it leaves (marketing/digital data) signals depth beyond surface-level knowledge.
