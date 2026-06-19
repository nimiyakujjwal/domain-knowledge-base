# Interview Q&A — GDPR, CCPA & Data Privacy

> **Domain:** Banking & Finance  
> **Sub-topic:** GDPR, CCPA, Customer Data Privacy  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. How does GDPR affect how a bank can use customer transaction data for marketing?

**What the interviewer is testing:** Practical GDPR knowledge; lawful basis identification; marketing compliance.

**Model Answer:**

Transaction data is personal data and its use for marketing is a non-trivial GDPR question.

**The core issue is lawful basis.** For marketing, the two candidates are:
- **Consent (Art. 6(1)(a)):** explicit, granular, withdrawable. The gold standard for direct marketing — and required if using email/SMS under ePrivacy Directive (PECR in the UK).
- **Legitimate interests (Art. 6(1)(f)):** the bank has a commercial interest in cross-selling; this must be balanced against the customer's reasonable expectation. Regulators and courts have scrutinised this heavily; the ICO's position is that **direct marketing via electronic channels requires consent**, not legitimate interests.

**The profiling dimension:** Using transaction data to build customer segments (e.g. "likely to need a mortgage") is **profiling** under GDPR Art. 4(4). If that profiling feeds automated decisions with significant effects (e.g. presenting targeted products only to some customers), Art. 22 rights may apply — customers must be informed and given the ability to object.

**What a bank can do:**
1. Use transaction data for marketing only if the customer has given **freely given, specific, informed, and unambiguous consent** — not buried in T&Cs at account opening.
2. Allow granular consent by marketing channel and product type.
3. Provide an easy, accessible way to withdraw consent at any time.
4. Maintain consent records (timestamp, version of privacy policy, channel of capture).
5. For profiling: include it in the privacy notice; allow opt-out.

**Key Points to Hit:**
- Distinguish lawful basis for underlying data collection (contract) from marketing (needs separate consent)
- ePrivacy / PECR adds a layer on top of GDPR for electronic marketing
- Profiling angle shows depth

**Follow-up Questions to Expect:**
- "Can a bank use transaction data for fraud detection without consent?"
- "What is the difference between consent and legitimate interests?"

---

### Q2. A customer emails asking to have all their data deleted. How do you handle it?

**What the interviewer is testing:** Right to erasure (Art. 17) mechanics; AML retention tension; process thinking.

**Model Answer:**

This is a **Right to Erasure request** (also called "right to be forgotten") under GDPR Art. 17. The process:

**Step 1 — Verify identity.** Before acting, confirm the requester is the data subject. Request sufficient but proportionate identification. Don't ask for more than you'd normally collect.

**Step 2 — Assess whether erasure applies.** The right to erasure is not absolute. Banks have significant exemptions:

| Ground to refuse erasure | Basis |
|---|---|
| AML/KYC retention obligation | GDPR Art. 17(3)(b) — legal obligation overrides erasure for AML-mandated 5-year retention period |
| Regulatory reporting records | Art. 17(3)(b) — MiFID transaction reports, tax records legally required |
| Legal claims | Art. 17(3)(e) — data needed to establish, exercise, or defend legal claims (litigation, disputes) |

**Step 3 — Partial erasure.** Even where full erasure is blocked, you may be able to delete data beyond what is legally required. For example: delete marketing preferences, cookies, app usage data, and closed account data beyond the retention period — even if the core transaction record must be kept for 5 years.

**Step 4 — Cascade the deletion.** Where erasure applies, it must be propagated to:
- All internal systems (CRM, analytics warehouses, email platforms)
- All processors and sub-processors under Art. 28 DPA obligations
- Backups — note: backups don't need to be restored and re-deleted in real time, but must be deleted on the next backup cycle

**Step 5 — Respond within 1 month.** Inform the customer of the action taken, what was deleted, and — critically — what was retained and why (citing the legal basis).

**Key Points to Hit:**
- Identity verification
- AML retention exemption (Art. 17(3)(b)) — this is the key tension in banking
- Partial erasure where full erasure is not possible
- Cascading to processors and backups

---

### Q3. What is the GLBA–CCPA relationship, and does a US bank need to comply with CCPA?

**What the interviewer is testing:** US privacy law landscape; GLBA exemption mechanics; practical compliance.

**Model Answer:**

The short answer: **it depends** on what data and what activity — and most large banks need a dual-compliance programme.

**The GLBA partial exemption under CCPA:**
CCPA Section 1798.145(e) exempts personal information collected by a financial institution subject to the Gramm-Leach-Bliley Act (GLBA) that is covered by GLBA's privacy provisions. In practice:
- **Core customer financial data** (account numbers, transaction history, credit information) collected as part of providing financial services → GLBA-exempted; CCPA does not apply to these records.
- **Marketing data, website cookies, digital analytics, advertising profiles** collected about California users → **not** GLBA-covered → CCPA applies.

**What this means operationally:**

| Data Type | Regulation |
|---|---|
| Account records, transaction history | GLBA — annual privacy notice, opt-out of sharing with non-affiliates |
| Website / app analytics and cookies | CCPA — cookie banner, "Do Not Sell or Share" opt-out |
| Advertising profiles / lookalike audiences | CCPA — opt-out of sale/sharing required |
| Employee / HR data (from Jan 2023) | CPRA — privacy rights now apply to employees |
| Credit application data | FCRA (primary) + GLBA — CCPA largely exempted |

**Key compliance obligations that survive for banks under CCPA:**
1. "Do Not Sell or Share My Personal Information" link on website (for ad-related data)
2. Responding to consumer requests for digital/marketing data not covered by GLBA
3. Employee privacy rights under CPRA
4. Sensitive PI opt-in for precise geolocation, SSN in non-GLBA contexts

**Key Points to Hit:**
- GLBA exemption is partial, not total
- The exemption covers the *data type* + *context*, not the institution wholesale
- Marketing and digital data gap is where most banks have compliance work to do

---

### Q4. How would you handle a situation where your data science team wants to use raw customer PII to train a credit scoring model?

**What the interviewer is testing:** Practical GDPR/CCPA application; privacy-preserving ML; Art. 22 automated decisions.

**Model Answer:**

This is a common conflict between data science utility and privacy compliance. I'd work through it in three stages:

**Stage 1 — Identify the legal basis and obligations.**
- What is the legal basis for using this PII for model training? Contract (model is used to make credit decisions for those customers) or legitimate interests (improving model quality)? This must be documented in the RoPA.
- Under GDPR Art. 22: if the model feeds an automated credit decision with "significant effects" (loan approval/rejection), customers have the right to be informed, to request human review, and to contest the outcome. The bank must be able to explain the model's logic.
- Under CCPA: if the model uses data about California residents and the model output is used for commercial purposes, it may constitute "processing" of personal information for which opt-out rights apply if shared.

**Stage 2 — Apply privacy-preserving techniques.**
I'd push back on using raw PII where alternatives exist:
- **Pseudonymisation:** strip names, addresses, NINOs before the training dataset is extracted — use opaque customer IDs. The model trains on behaviour, not identity.
- **Synthetic data:** generate a statistically representative synthetic dataset from the real data — no real individuals' data in the training set. Several vendors and open-source tools now produce high-fidelity synthetic financial data.
- **Differential privacy:** add calibrated noise to training to prevent memorisation of individual records — Google TensorFlow Privacy, Apple's dp library.

**Stage 3 — Governance and documentation.**
- Run a DPIA (Data Protection Impact Assessment) before starting — required by GDPR Art. 35 for large-scale profiling.
- Document the purpose, legal basis, data flows, and safeguards in the RoPA.
- Implement access controls: data scientists work in a sandboxed environment; the raw PII extract is time-limited and logged.
- Ensure the model can be explained — document feature importance; be ready for subject access requests asking why a credit decision was made.

**Key Points to Hit:**
- Art. 22 automated decision-making right — not just a privacy consideration but a model design constraint
- Pseudonymisation and synthetic data as preferred alternatives to raw PII
- DPIA as a required gate for large-scale profiling
- Explainability as a regulatory and ethical requirement

---

## Tips for This Topic

- GDPR questions in banking interviews often mix legal knowledge with technical implementation — show both dimensions.
- The AML retention vs. right-to-erasure tension is very commonly tested and catches candidates who only know GDPR without understanding the legal obligation exemptions.
- For senior roles, connect data privacy to commercial risk: fines, reputational damage, and loss of customer trust are as relevant as regulatory citations.
