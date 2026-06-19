# Interview Q&A — Payer, Provider & Market Access

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Payer Operations, Value-Based Care, HTA, Pricing & Reimbursement  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. Explain the shift from fee-for-service to value-based care. Why hasn't it happened faster?

**What the interviewer is testing:** Strategic understanding of healthcare economics; ability to articulate structural barriers; balanced thinking.

**Model Answer:**

Fee-for-service (FFS) pays providers for every service rendered — a visit, a test, a procedure — regardless of whether it improves patient health. The perverse incentive is clear: more activity = more revenue. This drives over-treatment, fragmented care, and little investment in prevention.

Value-based care (VBC) flips the logic: providers are rewarded for keeping patients healthy, managing populations cost-effectively, and delivering measurable quality outcomes. The spectrum runs from pay-for-performance bonuses to full capitation, where providers take on insurance-like risk.

**The case for VBC:**
- US healthcare spends ~18% of GDP ($4.5T) with outcomes below peer nations by many metrics
- Top 5% of patients account for ~50% of costs — most are chronic disease patients who benefit from proactive management
- ACO models showing 1–3% cost reduction with equal or better quality in some CMS programmes

**Why progress is slow:**

1. **Attribution is hard.** Which provider "owns" a patient's outcomes? For complex patients seeing 8+ specialists, assigning accountability for a readmission or A1C outcome is genuinely difficult.

2. **Data infrastructure isn't ready.** Meaningful VBC requires real-time risk stratification, care gap tracking, and outcome measurement across providers. Most health systems still can't do this at scale.

3. **Small practices can't absorb downside risk.** A two-sided ACO model where a solo cardiologist risks significant losses on catastrophic cases is not commercially viable.

4. **Revenue transition pain.** A hospital reducing unnecessary admissions via better care management is directly cutting its own FFS revenue — the transition period hurts before it helps.

5. **Payer-provider trust deficit.** Providers are wary of payers defining quality metrics; payers are wary of providers gaming metrics.

**Key Points to Hit:**
- Structural logic of FFS perverse incentives (more activity = more revenue)
- VBC spectrum from P4P to full capitation
- Data and attribution as the technical barriers
- Revenue cannibalism as the commercial barrier

---

### Q2. What is an ICER and how does NICE use it to make coverage decisions?

**What the interviewer is testing:** HTA and health economics literacy; commercial pharma context.

**Model Answer:**

**ICER (Incremental Cost-Effectiveness Ratio)** measures how much it costs to gain one additional unit of health benefit (usually a QALY) compared to the next best treatment:

```
ICER = (Cost of new treatment – Cost of comparator) / (QALYs gained by new treatment – QALYs gained by comparator)
```

Example: If Drug A costs £30,000/year and the comparator costs £5,000/year, and Drug A generates 0.5 additional QALYs:
```
ICER = (£30,000 – £5,000) / 0.5 = £50,000 per QALY
```

**How NICE uses it:**

NICE compares the ICER to a **willingness-to-pay (WTP) threshold**:
- **Below £20,000/QALY:** almost always recommended
- **£20,000–30,000/QALY:** normally recommended (may request Patient Access Scheme or price negotiation)
- **Above £30,000/QALY:** normally not recommended — but NICE applies **modifiers:**
  - **End-of-life criteria** (terminal illness <24 months): threshold stretched to ~£50,000/QALY
  - **Highly Specialised Technologies (HST):** separate process for ultra-rare diseases; threshold up to £300,000/QALY in some cases
  - **Severity modifier (from 2022):** greater health burden in the patient population can increase the threshold

**What NICE is actually asking:**
Given the NHS has a finite budget, spending £50,000 to generate one QALY for this patient means another patient somewhere doesn't get a treatment that could have generated a QALY for £30,000. The threshold represents the marginal cost of a QALY in the NHS overall.

**Key Points to Hit:**
- ICER formula (be ready to calculate it)
- NICE threshold range (£20k–30k) and the modifiers (end-of-life, HST, severity)
- Budget as the underlying logic — opportunity cost of the healthcare system

---

### Q3. A new oncology drug gets FDA approval but NICE rejects it. What went wrong and what would you do?

**What the interviewer is testing:** Market access strategy; understanding of evidence gap between regulatory approval and HTA success.

**Model Answer:**

This is a common scenario. FDA approves on evidence of safety and efficacy versus placebo or standard of care — often using surrogate endpoints (PFS, ORR) with limited survival data. NICE requires a cost-utility analysis demonstrating value versus the relevant comparator at an acceptable ICER — with long-term modelled OS and QoL data.

**Likely reasons for NICE rejection:**

1. **Evidence uncertainty:** approval based on a Phase II trial or early Phase III data with immature overall survival follow-up. NICE's economic model may rely on extrapolated survival curves that NICE's independent ERG (Evidence Review Group) considers too uncertain.

2. **High price relative to QALY gain:** the ICER exceeds the £30k threshold (or even £50k end-of-life threshold) at the list price, and no Patient Access Scheme was in place at submission.

3. **Inappropriate comparator:** FDA approves vs. placebo or prior SOC; NICE compares to the current best available therapy in England, which may be more effective than the trial's comparator.

4. **QoL measurement:** the trial may not have collected EQ-5D (NICE's preferred instrument) — NICE may not accept the manufacturer's utility mapping from the disease-specific PRO instrument.

**Remediation options:**

1. **Negotiate a Patient Access Scheme (PAS):** confidential price discount or outcomes-based contract with NHS England; reduces the effective ICER below the threshold
2. **Resubmit with additional data:** updated OS data, new indirect comparison, longer follow-up from the trial or a registry study
3. **Managed Access Agreement:** interim funding while confirmatory data are collected (e.g. Cancer Drugs Fund in England)
4. **Design future trials with NICE in mind:** include EQ-5D from day 1; align comparator with NICE's current SOC; seek NICE's Scientific Advice pre-Phase III

**Key Points to Hit:**
- FDA vs. NICE: different evidence standards, different comparators
- Four root causes (evidence uncertainty, price, comparator, QoL instrument)
- PAS and Cancer Drugs Fund as the most immediate remedies
- Early NICE scientific advice as a prevention strategy

---

### Q4. How would you structure a market access strategy for a new gene therapy priced at £1.5 million per patient?

**What the interviewer is testing:** Commercial strategy for high-priced innovations; outcomes-based contracting; payer engagement.

**Model Answer:**

Gene therapies present the most extreme version of market access complexity: potentially curative (one-time treatment with decades-long benefit) but with a price point that challenges all conventional HTA frameworks built around chronic treatments.

**The core problem:**
ICER = £1.5M / (lifetime QALYs gained). Even for a disease with high mortality and poor QoL, this almost certainly blows past any conventional threshold — unless the model correctly captures lifetime benefit and compares it to a lifetime of chronic disease management costs.

**Strategic pillars:**

**1. Make the long-term case explicitly.**
The conventional annual cost-of-illness comparator dramatically underestimates the value of a cure. A Duchenne muscular dystrophy patient may incur £100,000–200,000/year in care costs for 40+ years — the NPV of avoided costs approaches or exceeds £1.5M. Model this rigorously with a lifetime horizon.

**2. Outcomes-based / amortised payment models.**
Payers are uncomfortable paying £1.5M upfront for uncertain long-term benefit. Propose:
- **Instalment payments:** spread over 5–10 years with stop payments if patient dies or reverts to disease state
- **Outcomes-based rebates:** refund if patient relapses or doesn't meet defined clinical milestones (e.g. sustained gene expression at Year 3)
- **Annuity model (NICE HSST framework):** payments tied to observed benefit

**3. Engage NICE's Highly Specialised Technologies (HST) programme.**
For ultra-rare diseases (≤500 patients in England), NICE's HST process applies a separate, more generous cost-effectiveness framework (WTP threshold effectively ~£100,000–300,000/QALY) reflecting severity and the small patient population.

**4. Early payer engagement.**
Hold bilateral meetings with NHS England, NICE, NHSE Commercial Directorate, and the relevant clinical reference group before submission. Understand the specific concerns (durability of effect, manufacturing reproducibility) and address them in the evidence package.

**5. Registry and long-term follow-up.**
Commit to a patient registry providing long-term outcome data — critical to support any outcomes-based contract and to inform a re-negotiation at Year 5.

**Key Points to Hit:**
- Lifetime cost-of-illness framing (vs. annual comparator)
- Outcomes-based / instalment payment as the commercial model innovation
- NICE HST framework for rare diseases
- Registry as the backbone for outcomes-based contracts

---

## Tips for This Topic

- Market access is increasingly tested even for non-commercial roles (regulatory, medical, consulting) — show you understand the post-approval journey.
- ICER arithmetic comes up frequently. Practice computing it from a simple scenario: "Drug costs £X more per year and produces Y additional QALYs; is it cost-effective at the NICE threshold?"
- For UK-specific roles, know the Cancer Drugs Fund, PAS, and HST process by name — these signal genuine NHS market access familiarity.
- For global roles, contrast NICE (cost-utility, threshold) vs. AMNOG (relative effectiveness, no threshold, price negotiation) — a classic comparison question.
