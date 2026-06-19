# Interview Q&A — Medical Devices & Digital Health

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Medical Devices, SaMD, Digital Health, Regulatory Pathways  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. What is the difference between a 510(k) and a PMA? When would you use each?

**What the interviewer is testing:** Device regulatory pathway knowledge; risk-based decision-making.

**Model Answer:**

Both are FDA premarket submission pathways, but they serve different risk profiles:

**510(k) — Premarket Notification:**
- For **Class II** devices (moderate risk)
- The standard of review is **substantial equivalence** to a legally marketed predicate device
- Applicant must show the new device has the same intended use and same or different technological characteristics that don't raise new safety concerns
- Clinical data is **not always required** — comparison to predicate may suffice
- FDA review target: 90 days (de facto average ~180 days)
- ~3,000–4,000 510(k)s cleared per year — the workhorse of device clearance

**PMA — Premarket Approval:**
- For **Class III** devices (high risk) — implantables, life-sustaining devices with no predicate
- Requires demonstration of **safety and effectiveness** with valid scientific evidence, usually including clinical trial data
- FDA review: 180 days (in practice 1–3 years)
- ~50–70 PMAs approved per year
- Post-approval: any design or labelling change requires a PMA supplement

**When to use which:**
- If a cleared predicate exists with the same intended use → 510(k)
- Novel technology with no predicate, moderate risk → De Novo (creates a new classification)
- Novel technology with no predicate, high risk, life-sustaining → PMA

**Key nuance:** the predicate chain matters. A 510(k) cleared through a series of predicates reaching back to a pre-1976 device can rely on decades of established technology. But if the original predicate is recalled or reclassified, the whole chain may be affected.

**Key Points to Hit:**
- Substantial equivalence standard vs. safety and effectiveness standard
- PMA requires clinical data; 510(k) often does not
- De Novo as the third option for novel low/moderate risk devices

---

### Q2. What makes software a medical device, and what are the regulatory implications for an AI diagnostic tool?

**What the interviewer is testing:** SaMD framework knowledge; practical regulatory strategy for digital health.

**Model Answer:**

Under FDA's framework (aligned with IMDRF), **Software as a Medical Device (SaMD)** is software that performs a medical purpose independently of hardware. The key is the **intended use** — software intended to diagnose, treat, prevent, mitigate, or monitor a disease is a device.

FDA applies a risk-based framework to SaMD based on two factors:
1. **Significance of information to healthcare decision:** treat or diagnose (higher risk) vs. inform clinical management vs. inform lifestyle
2. **Healthcare situation:** critical (life-threatening, irreversible) vs. serious vs. non-serious

**For an AI chest X-ray triage tool:**
- It diagnoses (pneumonia, nodule detection) in a serious-to-critical clinical context → high risk SaMD
- Most likely Class II → cleared via 510(k) or De Novo
- FDA will scrutinise: training data, validation dataset (demographically representative?), performance metrics (sensitivity, specificity, AUC by subgroup), intended user (radiologist decision support vs. autonomous diagnosis)

**Key regulatory considerations:**

1. **Intended use vs. indications for use:** the regulatory submission must precisely define what the software does and who it's for. Scope creep post-clearance = unauthorised use.

2. **510(k) or De Novo?** If a cleared predicate AI/SaMD exists (increasingly common in radiology), cite it. If no predicate, De Novo creates the new classification.

3. **Predetermined Change Control Plan (PCCP):** FDA's 2023 guidance allows manufacturers to pre-specify the types of model updates (e.g. retraining on new data) that can be made post-clearance without a new submission. Critical for ML models that improve over time.

4. **EU MDR:** SaMD is classified under MDR or IVDR depending on purpose. AI diagnostic software typically falls under MDR; Class IIb or III depending on risk. Notified Body required.

5. **Real-World Performance Monitoring:** FDA expects ongoing monitoring of AI/SaMD performance in the real world — model drift, demographic performance gaps, edge case failures.

**Key Points to Hit:**
- Intended use as the decisive factor
- PCCP as the key innovation enabling live ML models
- EU MDR vs. FDA differences worth noting
- Bias/fairness in training data as a specific FDA concern for AI tools

---

### Q3. How does the EU MDR differ from the old Medical Device Directive, and what was the impact on the industry?

**What the interviewer is testing:** Regulatory change management; industry awareness; EU-specific knowledge.

**Model Answer:**

The EU MDR (Regulation 2017/745, fully applicable May 2021) replaced the MDD (93/42/EEC) and represents a fundamental tightening of the EU regulatory framework for medical devices. Key changes:

**1. Stricter clinical evidence requirements:**
- Under MDD, a literature review was often sufficient for clinical evaluation. Under MDR, the bar is much higher — clinical evaluation must include a comprehensive assessment of clinical data, and for Class III/implantable devices, a **Clinical Investigation** (i.e. clinical trial) may be needed.
- Equivalence claims are severely restricted — claimed equivalents must have almost identical characteristics, and access to the comparator manufacturer's technical file may be required.

**2. Scope expansion:**
- Products without medical purpose (e.g. cosmetic contact lenses, liposuction equipment) now fall under MDR.

**3. Post-Market obligations:**
- **PSUR** required for Class IIa/IIb/III
- **PMCF plan and reports** — ongoing clinical evidence must be actively collected, not just monitored passively
- **Serious Incident Reporting** timelines tightened

**4. UDI (Unique Device Identifier):**
- Mandatory for all devices — every unit traceable to a specific device-lot-manufacturer combination. Registered in EUDAMED.

**5. Notified Body capacity:**
- The number of EU-designated Notified Bodies fell significantly during transition; remaining bodies (BSI, TÜV SÜD, SGS) were overwhelmed with applications.

**Industry impact:**
- Significant device withdrawals — manufacturers of legacy devices assessed the cost of MDR re-certification and chose to withdraw rather than invest. Particularly affected: older surgical instruments, niche orthopaedic devices, some IVDs.
- Supply disruption in some product categories
- Cost increase across the industry — MDR compliance is significantly more expensive than MDD

**Key Points to Hit:**
- Clinical evidence standard raised (MDD literature → MDR clinical evaluation with PMCF)
- UDI and EUDAMED as major new infrastructure requirements
- Notified Body capacity crisis created real market disruption
- Some devices withdrawn from EU market entirely

---

### Q4. You're advising a healthtech startup that has built an AI-powered app that analyses patient-reported symptoms and suggests whether to seek emergency care. What regulatory questions would you raise?

**What the interviewer is testing:** Applied regulatory strategy; risk-based thinking; ability to advise a non-regulatory client.

**Model Answer:**

This is a rich scenario because it sits at the boundary of regulated SaMD and unregulated wellness software.

**First question: Is it a medical device?**

The intended use is the decisive factor. If the app:
- Analyses symptoms to determine urgency (diagnose/triage) → likely a medical device (SaMD)
- Simply provides general wellness information → likely not regulated (CDS exemption may apply)

Given it's making a triage decision ("go to ER vs. wait"), this is almost certainly SaMD. FDA's CDS guidance (2022) is clear: software that diagnoses or drives clinical management of specific patients is a device.

**Regulatory risk questions I'd raise:**

1. **FDA classification:** What is the intended patient population and the healthcare situation? If it's triaging potentially critical conditions (chest pain, stroke symptoms), this is likely Class II or III — 510(k) or De Novo required before marketing in the US.

2. **Performance validation:** What evidence do they have that the algorithm is safe? What are the sensitivity and specificity for detecting true emergencies? A high false-negative rate (telling someone not to go to the ER when they should) is a life-threatening failure mode.

3. **Bias and equity:** Has the model been validated across diverse demographics — age, sex, race, comorbidity profiles? FDA will scrutinise this explicitly.

4. **EU MDR:** If selling in the EU, MDR classification analysis required. A clinical investigation may be required given the life-threatening context.

5. **Liability:** What happens when the app says "you don't need the ER" and the patient deteriorates? Insurance, indemnity, and the clinical oversight model need to be resolved alongside regulatory.

6. **HIPAA:** The app collects symptom data (potentially PHI) — BAA with any cloud provider; Privacy Notice; Security Rule compliance for the back-end.

7. **Go-to-market strategy:** Selling direct-to-consumer, or through providers/payers? The regulatory and liability picture differs significantly.

**My recommendation to the startup:** before investing in marketing, get a regulatory strategy consultation and a pre-submission meeting with FDA. A De Novo pathway is likely — and a PCCP should be designed into the product from the start to enable model improvements.

**Key Points to Hit:**
- Intended use drives regulatory status — not the technology itself
- Safety-critical failure mode (false negative) must be front and centre
- PCCP for ongoing model updates
- HIPAA as a parallel obligation

---

## Tips for This Topic

- Device regulatory interviews heavily reward candidates who can articulate the **risk-based logic** behind classification decisions — not just recite the rules.
- Know the key acronyms: 510(k), PMA, De Novo, SaMD, PCCP, MDR, CE Mark, Notified Body, UDI. Fluency signals genuine domain exposure.
- For digital health / medtech consulting roles: the FDA–CE Mark comparison is almost always tested for cross-border strategic roles.
