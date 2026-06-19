# Interview Q&A — HIPAA & Data Privacy

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** HIPAA, HITECH, Patient Data Privacy  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. What is PHI under HIPAA, and how do you de-identify it?

**What the interviewer is testing:** Core HIPAA knowledge; ability to make practical data classification decisions.

**Model Answer:**

PHI (Protected Health Information) is individually identifiable health information that relates to a person's past, present, or future physical or mental health, healthcare provision, or payment — held or transmitted in any form.

The key word is *individually identifiable*. Health data becomes PHI when it can be linked to an individual via any of the **18 HIPAA identifiers**, including name, dates (other than year), geographic data below state level, email, SSN, MRN, IP address, and device identifiers.

**De-identification removes HIPAA obligations** and is achieved through two methods:

- **Safe Harbor:** Remove all 18 identifiers from the dataset. The organisation must have no actual knowledge that residual information can identify anyone. This is operationally simple but strips a lot of research utility (e.g. exact dates become year-only, zip codes truncated to 3 digits).
- **Expert Determination:** A qualified statistician certifies, using statistical or scientific methods, that the re-identification risk is very small. More flexible — some identifiers can be retained if the risk assessment supports it.

Important caveat: de-identification is not anonymisation under GDPR — the two standards differ. A dataset that is de-identified under HIPAA Safe Harbor may still contain personal data under GDPR if EU subjects are involved.

**Key Points to Hit:**
- 18 identifiers (demonstrate you know the list; mention the non-obvious ones: URLs, IP addresses)
- Two methods: Safe Harbor vs. Expert Determination, with trade-offs
- De-identified ≠ anonymised under GDPR

**Follow-up Questions to Expect:**
- "What is a Limited Data Set and how does it differ from full de-identification?"
- "Can you re-identify de-identified data? What are the legal implications?"

---

### Q2. What is the Minimum Necessary Standard and how would you implement it in a data platform?

**What the interviewer is testing:** Practical application of HIPAA principles to data architecture; technical depth.

**Model Answer:**

The Minimum Necessary Standard (45 CFR §164.502(b)) requires covered entities to make reasonable efforts to limit PHI to the minimum amount needed to accomplish the intended purpose — for any use, disclosure, or request.

The exception is **treatment**: clinicians may access the full patient record because limiting access could harm care.

**Implementation in a data platform:**

1. **Role-based access control (RBAC):** define data access roles mapped to job functions. A billing analyst needs claim amounts and diagnosis codes — not clinical notes or medication history. Implement column-level security in the warehouse (Snowflake, BigQuery support this natively).

2. **Dynamic data masking:** return masked values (e.g. `***-**-1234` for SSN) by default; unmask only for roles with explicit access. No data duplication required.

3. **Purpose-bound data products:** data products (dbt models, views, APIs) are built for specific use cases. A dashboard for revenue cycle management surfaces only billing-relevant PHI — it doesn't join to clinical notes tables.

4. **API response filtering:** services return only the fields requested and authorised — server-side enforcement, not client-side filtering. A mobile app showing appointment history shouldn't receive the full clinical record from the API.

5. **Audit logging:** every PHI access is logged with user, timestamp, record accessed, and stated purpose — supports the accountability obligation and enables anomaly detection.

**Key Points to Hit:**
- Treatment exception is important to mention
- Column-level security and dynamic masking as technical implementations
- Access log as the enforcement mechanism

---

### Q3. A vendor wants to integrate with your EHR to run analytics on patient data. What HIPAA obligations arise?

**What the interviewer is testing:** Business Associate and BAA knowledge; vendor management.

**Model Answer:**

Any vendor that creates, receives, maintains, or transmits PHI on behalf of a covered entity is a **Business Associate (BA)** under HIPAA. Before sharing any PHI, you must have a **Business Associate Agreement (BAA)** in place.

The BAA must require the vendor to:
- Use PHI only for the agreed purposes
- Implement appropriate safeguards (Privacy and Security Rules apply to BAs directly under HITECH)
- Report breaches to the covered entity
- Not subcontract to further sub-BAs without a BAA in place with them
- Return or destroy PHI at contract termination

**Practical steps:**
1. Determine if the vendor qualifies as a BA — if they could access PHI during integration, they do.
2. Review their BAA (many vendors offer standard BAAs — AWS, Google Cloud, Microsoft Azure all offer BAAs for their HIPAA-eligible services).
3. Validate their security programme: SOC 2 Type II report, penetration test results, HIPAA Security Rule risk analysis.
4. Limit the data they receive to the Minimum Necessary for their stated purpose — don't give them a full PHI feed if aggregate statistics will suffice.
5. Define breach notification timelines in the BAA (HIPAA requires the BA to notify the CE without unreasonable delay; the CE then has 60 days to notify HHS and individuals).

Without a BAA, sharing PHI with the vendor is itself a HIPAA violation, regardless of whether a breach occurs.

**Key Points to Hit:**
- BA definition and BAA as the legal gate
- HITECH extended HIPAA obligations directly to BAs
- Minimum necessary applies to what data you share with the BA

---

### Q4. Your company discovers that a laptop containing unencrypted patient records was stolen. Walk me through the HIPAA breach response.

**What the interviewer is testing:** Breach notification rule; incident response process; practical judgement.

**Model Answer:**

**Step 1 — Determine if a breach occurred.**
A breach is an impermissible acquisition, access, use, or disclosure of unsecured PHI. The laptop contained **unencrypted** records, so the data is "unsecured" — there is no encryption safe harbour. We proceed to a **4-factor risk assessment** to determine the probability of compromise:
1. Nature and extent of PHI (what identifiers, what volume, how sensitive)
2. Who likely accessed or could access (targeted theft vs. opportunistic)
3. Whether PHI was actually viewed
4. Any mitigations (e.g. hard drive password — weak; full-disk encryption — would have been a safe harbour)

Unless the risk assessment yields a documented low-probability conclusion, we treat this as a reportable breach.

**Step 2 — Notify affected individuals.**
Without unreasonable delay, within **60 days** of discovering the breach. Notification must include: description of the incident, types of PHI involved, steps individuals should take to protect themselves (credit monitoring, etc.), steps we are taking, and contact info.

**Step 3 — Notify HHS.**
Within **60 days**. If <500 individuals affected: add to the annual log submitted to HHS by March 1 of the following year. If >500 individuals: submit to HHS within 60 days and post on the HHS "Wall of Shame" (public breach portal).

**Step 4 — Media notification (if >500 in a state).**
Notify prominent local media in the affected state within 60 days.

**Step 5 — Document everything.**
Document the risk assessment, notification decisions, and all remediation steps. OCR will request this documentation in any investigation.

**Remediation:** Implement full-disk encryption on all endpoints (this would have triggered the safe harbour). Review BYOD and remote work policies.

**Key Points to Hit:**
- Encryption safe harbour — and that it wasn't applicable here
- 4-factor risk assessment (not automatic reportability)
- 60-day timeline; annual log for <500; immediate HHS + media for >500
- Remediation (shows forward-thinking)

---

## Tips for This Topic

- HIPAA questions in interviews often probe your ability to **apply the law** to a scenario — not just recite it. Practice working through breach scenarios and de-identification decisions out loud.
- For technology-adjacent roles, connect HIPAA requirements to engineering solutions (encryption, RBAC, audit logs) — this signals you can translate compliance into systems.
- Know the **BAA requirement** cold — it comes up in nearly every interview involving third-party data sharing in healthcare.
