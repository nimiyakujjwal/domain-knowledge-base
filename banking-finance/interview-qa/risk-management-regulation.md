# Interview Q&A — Risk Management & Regulation

> **Domain:** Banking & Finance  
> **Sub-topic:** Risk Management, Capital, Compliance  
> **Difficulty:** Mixed  
> **Last updated:** 2026-06-19

---

## Question Bank

---

### Q1. Explain the three pillars of Basel III and why they exist.

**What the interviewer is testing:** Regulatory capital knowledge; understanding of how capital frameworks protect financial stability.

**Model Answer:**

Basel III is the global standard for bank capital adequacy, liquidity, and leverage, developed by the Basel Committee on Banking Supervision (BCBS) following the 2008 financial crisis.

The three pillars serve complementary functions:

**Pillar 1 — Minimum Capital Requirements**
Quantitative rules requiring banks to hold capital against credit, market, and operational risks. Key ratios include CET1 ≥ 4.5%, plus buffers (conservation buffer 2.5%, countercyclical buffer 0–2.5%, G-SIB surcharges 1–3.5%). Risk-Weighted Assets (RWAs) are the denominator, scaled by asset risk.

**Pillar 2 — Supervisory Review**
Qualitative. Regulators review each bank's ICAAP to impose institution-specific add-ons for risks not fully covered in Pillar 1 (concentration risk, interest rate risk in the banking book). In the EU, this is formalised via the SREP process.

**Pillar 3 — Market Discipline**
Disclosure requirements. Banks publish granular risk and capital data so counterparties and investors can assess soundness — complementing regulatory oversight with market pressure.

**Key Points to Hit:**
- Three-pillar structure and why each exists
- CET1 / total capital ratio numerics
- ICAAP / SREP under Pillar 2
- Distinguish capital (solvency) from LCR/NSFR (liquidity)

**Follow-up Questions to Expect:**
- "What is the difference between the Standardised and IRB approaches to credit risk?"
- "What is the Basel IV output floor and why was it introduced?"
- "How does a 1% increase in RWA affect a bank's ROE?"

---

### Q2. What is AML/KYC and what are the key steps in a customer onboarding process?

**What the interviewer is testing:** Compliance knowledge; practical understanding of financial crime prevention.

**Model Answer:**

AML (Anti-Money Laundering) is the set of laws, regulations, and controls designed to prevent criminals from disguising illegally obtained funds as legitimate income. KYC (Know Your Customer) is the due diligence process conducted when onboarding or monitoring a customer.

The standard onboarding flow:

1. **Customer Identification Program (CIP):** collect and verify identity documents (passport, utility bill, company registration for corporates).
2. **Beneficial Ownership:** for corporates, identify and verify UBOs (persons owning ≥25% directly or indirectly).
3. **Risk Rating:** assign a risk tier (low / medium / high) based on geography, business type, PEP status, product type.
4. **CDD / EDD:** standard due diligence for low-risk; Enhanced Due Diligence (EDD) for high-risk (PEPs, high-risk jurisdictions, complex structures).
5. **Sanctions Screening:** check name against OFAC, UN, EU, HMT sanctions lists; also PEP and adverse media.
6. **Ongoing Monitoring:** transaction monitoring models flag unusual patterns; periodic review based on risk tier.
7. **SAR / STR Filing:** if suspicious activity is identified, file a Suspicious Activity Report (US) or Suspicious Transaction Report (UK) with the financial intelligence unit.

Regulators: FinCEN (US), FCA (UK), ECB/national supervisors (EU). Key standard: FATF 40 Recommendations.

**Key Points to Hit:**
- CIP → CDD → EDD escalation logic
- PEP and sanctions screening as distinct from CDD
- Ongoing monitoring (not just onboarding)
- SAR filing obligation and tipping-off prohibition

---

### Q3. How do banks measure and manage market risk?

**What the interviewer is testing:** Quantitative risk knowledge; understanding of trading book risk management.

**Model Answer:**

Market risk is the risk of loss from adverse moves in market prices — interest rates, FX, equities, commodities, credit spreads. Banks manage it via a combination of metrics:

**Value at Risk (VaR):**
VaR estimates the maximum loss not exceeded over a given horizon at a given confidence level (e.g. 99% 1-day VaR). Methods: Historical Simulation, Parametric (variance-covariance), Monte Carlo. Post-2008 limitations are well-known: VaR underestimates tail risk and assumes normal distributions.

**Expected Shortfall (ES / CVaR):**
Average loss in the worst X% of scenarios — the Basel IV FRTB standard replaces VaR with ES at 97.5% for regulatory capital because it better captures tail risk.

**Sensitivity-Based Measures:**
- DV01: sensitivity to 1bp move in rates
- Delta/Gamma/Vega: options sensitivities
- CS01: credit spread sensitivity

**Stress Testing:**
Historical scenarios (2008 crisis, COVID, Black Monday) and hypothetical scenarios to estimate P&L impact of extreme but plausible events. DFAST / CCAR in the US require banks to publish stress-test results annually.

**Limits Framework:**
VaR limits, notional limits, concentration limits set by risk appetite — traders must operate within these and escalate when approaching breaches.

**Key Points to Hit:**
- VaR definition and its limitations
- ES as the Basel IV replacement
- Distinction between sensitivities (daily management) vs. stress tests (tail risk / capital)
- Mention FRTB if senior role

---

### Q4. Tell me about a time you identified a risk that others had missed.

**What the interviewer is testing:** Behavioural — risk mindset, proactivity, communication.

**Model Answer (CAR):**

**Context:** During a client engagement reviewing a bank's credit model for SME lending, the model validation team had signed off the scorecard. I was reviewing the feature importance outputs and noticed that 'industry sector' had very low weight despite the portfolio being heavily concentrated in hospitality and retail — both cyclically sensitive sectors.

**Action:** I ran a concentration analysis overlaying industry sector against the model's predicted PD distribution. The model was trained on a benign credit cycle (2015–2019) and had never seen a sector-level shock. I flagged this to the Chief Credit Officer with a stress scenario showing potential RWA uplift of 18% under a scenario similar to COVID-style demand collapse, and recommended an overlapping sector concentration limit.

**Result:** The bank introduced sector concentration triggers as a Pillar 2 overlay in the next ICAAP cycle. The finding was included as a key observation in the regulatory dialogue with the PRA.

**Key Points to Hit:**
- Concrete and quantified risk (% RWA impact)
- Connects technical finding to regulatory process
- Shows initiative beyond assigned scope

---

## Tips for This Topic

- For regulatory questions, always ground your answer in a specific framework (Basel, FATF, MiFID II) — vague answers without citation lose marks.
- Risk management interviews often include quick numerical checks — practise capital ratio arithmetic.
- For AML/KYC, interviewers want to see you understand the *risk-based approach*, not just a compliance checklist mindset.
