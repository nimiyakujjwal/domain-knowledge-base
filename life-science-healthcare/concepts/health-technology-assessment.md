# Concept: Health Technology Assessment (HTA) & Market Access

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Commercial / Market Access / HEOR  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

A drug can receive regulatory approval and still never reach patients — because payers will not reimburse it. Health Technology Assessment (HTA) is the structured process by which payers and governments evaluate the clinical and economic value of new medicines and devices to determine coverage and pricing. Market Access is the function within a pharma company responsible for securing and optimising reimbursement. Together, they represent the commercial gateway between regulatory approval and commercial success.

---

## Why HTA Exists

Regulatory approval (FDA, EMA) answers: **Is this product safe and effective?**  
HTA answers: **Is it worth paying for, compared to existing treatments?**

Payers face a constrained budget. Every pound/euro/dollar spent on a new, expensive therapy is money not available for something else. HTA provides a structured framework for that prioritisation decision.

---

## The HTA Process (Generic)

```
1. Submission by MAH/Sponsor
   (clinical dossier + economic model + budget impact analysis)
         ↓
2. Relative Effectiveness Assessment (REA)
   (how much better is this vs. comparator in clinical terms?)
         ↓
3. Economic Evaluation
   (cost-effectiveness: cost per QALY or cost per LYG)
         ↓
4. Budget Impact Analysis
   (total cost to the payer/health system over e.g. 3–5 years)
         ↓
5. HTA Recommendation
   (positive / restricted / negative / price negotiation trigger)
         ↓
6. Pricing & Reimbursement Decision
   (government / payer negotiates with MAH)
```

---

## Major HTA Bodies

| Country | Body | Approach |
|---|---|---|
| UK | **NICE** (National Institute for Health and Care Excellence) | Cost-utility analysis; ICER threshold ~£20,000–30,000/QALY (higher for end-of-life, rare diseases) |
| Germany | **G-BA / IQWiG** | Relative effectiveness assessment (AMNOG process); no cost-effectiveness threshold; price negotiation based on added benefit |
| France | **HAS / CEPS** | SMR (clinical service) + ASMR (added clinical benefit rating I–V); price negotiation based on ASMR |
| EU (joint) | **EUnetHTA / HERA JCA** | Joint Clinical Assessment under EU HTA Regulation 2021/2282 (mandatory from Jan 2025 for oncology/ATMPs) |
| US | **ICER** (Institute for Clinical and Economic Review) | Independent, non-governmental; publishes value assessments and price benchmarks. No government authority but highly influential with payers |
| Canada | **CADTH** | Canadian Drug Review + cost-effectiveness; provinces then negotiate |
| Australia | **PBAC** | Pharmacoeconomic submissions; cost/QALY threshold context-dependent |
| Japan | **MHLW / CHIF** | Cost-effectiveness pilot since 2019 for high-priced drugs; added value approach |

---

## Health Economic Frameworks

### QALY (Quality-Adjusted Life Year)
The standard unit of health benefit in most HTA systems:
- **1 QALY** = 1 year in perfect health
- **0.5 QALY** = 1 year at 50% health utility (or 6 months in perfect health)
- Derived from utility weights measured via instruments: **EQ-5D** (most widely used), SF-6D, HUI

**ICER (Incremental Cost-Effectiveness Ratio):**
```
ICER = (Cost of New Treatment – Cost of Comparator) / (QALYs gained)
```
If ICER < threshold → cost-effective; if > threshold → not cost-effective (at that price).

**Willingness-to-Pay (WTP) threshold:**
- NICE: £20,000–30,000/QALY (flexible — higher for end-of-life, rare diseases, mandatory considerations)
- No formal threshold in Germany, France
- ICER: $100,000–150,000/QALY used as a reference benchmark

### Types of Economic Evaluation

| Type | Outcome Measure | When Used |
|---|---|---|
| Cost-Effectiveness Analysis (CEA) | Natural units (e.g. life years gained, events avoided) | When QALY data unavailable |
| Cost-Utility Analysis (CUA) | QALYs | Preferred by NICE, most EU bodies |
| Cost-Benefit Analysis (CBA) | Monetary value of outcomes | Rarely used in pharma HTA |
| Budget Impact Analysis (BIA) | Total payer cost over 3–5 years | Alongside CEA/CUA; assesses affordability |

### Model Types
- **Decision tree:** short-term, simple condition
- **Markov model:** chronic/progressive conditions — patient moves between health states over cycles
- **Partitioned survival model:** oncology — partition curves into PFS, progressed, dead
- **Discrete Event Simulation (DES):** complex interactions, individual-level heterogeneity

---

## AMNOG Process (Germany)

Germany's **AMNOG (Arzneimittelmarktgesetz)** is the most influential HTA process in Europe:

1. On Day 0 of launch, MAH submits a **benefit dossier** to G-BA
2. **IQWiG** (independent body) assesses the dossier within 3 months
3. **G-BA** makes a formal added benefit decision within 6 months:
   - **Major benefit**, **considerable benefit**, **minor benefit**, **non-quantifiable benefit**, **no added benefit**, **less benefit**
4. If added benefit is confirmed → **price negotiation** with GKV-SV (statutory insurer association) within 6 months
5. If no added benefit → price capped at the highest-priced generic in the ATC class

**Key implication:** drugs receiving "no added benefit" in Germany face drastic price cuts, often triggering withdrawal from the German market (e.g. several orphan drugs and oncology agents have been pulled post-AMNOG).

---

## EU Joint Clinical Assessment (JCA)

As of January 2025, the **EU HTA Regulation 2021/2282** requires **joint clinical assessment** for all new oncology drugs and ATMPs (Advanced Therapy Medicinal Products) at the time of EMA centralised approval:
- A single EU-level clinical assessment replaces 27 separate national assessments
- National HTA bodies conduct economic evaluation separately (not harmonised)
- Reduces duplication but does not harmonise pricing

---

## Managed Entry Agreements (MEAs) & Outcomes-Based Contracts

When evidence is uncertain at launch, payers may agree conditional reimbursement:

| MEA Type | Mechanism |
|---|---|
| **Discount / Rebate** | Financial arrangement — price discount in exchange for formulary access |
| **Outcomes-Based Contract (OBC)** | Manufacturer repays if real-world outcomes don't meet agreed threshold |
| **Coverage with Evidence Development (CED)** | Reimburse while collecting RWE; reassess coverage after defined period |
| **Patient Access Scheme (PAS)** — UK | Finance-based or outcomes-based scheme agreed with NHS England |

---

## Market Access Function in Pharma

**Early market access** (Phase II onwards):
- **TPP (Target Product Profile):** define what the drug needs to achieve commercially
- **Payer research:** understand payer landscape, key unmet need, willingness to pay
- **Early scientific advice:** engage HTA bodies before Phase III to align evidence strategy

**Submission preparation** (pre-approval):
- **Global Value Dossier (GVD):** core evidence compendium adapted for each market
- **HEOR evidence generation plan:** RWE, RCT endpoints, QoL instruments (EQ-5D mandatory for NICE)
- **Budget impact model:** estimate total cost to payer

**Launch & post-launch:**
- Country-by-country HTA submissions and pricing negotiations
- Tender management (hospital tenders, formulary listing)
- RWE generation to support label extension or OBC performance

---

## Key Terminology

| Term | Definition |
|---|---|
| AMNOG | German drug benefit assessment act — defines the IQWiG/G-BA HTA process |
| BIA | Budget Impact Analysis — estimates total incremental cost to a payer over time |
| EQ-5D | Most widely used health utility instrument; generates QALY weights |
| GVD | Global Value Dossier — core evidence document supporting market access submissions |
| HEOR | Health Economics & Outcomes Research — the discipline generating economic evidence |
| HTA | Health Technology Assessment — evaluation of clinical and economic value of a health technology |
| ICER | Incremental Cost-Effectiveness Ratio — incremental cost divided by incremental QALY |
| IQWiG | Institut für Qualität und Wirtschaftlichkeit im Gesundheitswesen — German HTA body |
| MEA | Managed Entry Agreement — conditional reimbursement arrangement |
| NICE | National Institute for Health and Care Excellence — UK HTA body |
| OBC | Outcomes-Based Contract — payer-manufacturer agreement linking payment to real-world outcomes |
| QALY | Quality-Adjusted Life Year — standard unit of health benefit in economic evaluation |
| REA | Relative Effectiveness Assessment — comparison of new drug vs. best available alternative |
| RWE | Real-World Evidence — evidence from outside randomised trials used to support HTA |
| TPP | Target Product Profile — pre-defined commercial and clinical target for a drug in development |
| WTP | Willingness-to-Pay — payer's cost-effectiveness threshold (£/€/$ per QALY) |

---

## Common Interview Angles

- "What is an ICER and how does it drive HTA decisions?"
- "What is a QALY and how is it calculated?"
- "How does the AMNOG process work in Germany?"
- "What is the EU Joint Clinical Assessment and why does it matter?"
- "What is a managed entry agreement and when is it used?"
- "How would you design a Phase III trial to maximise HTA success?"
- "Why might a drug receive regulatory approval but fail to get reimbursed?"

---

## Gotchas & Misconceptions

- **"NICE approval = NHS access"** — a positive NICE technology appraisal mandates CCG/ICB coverage; a negative appraisal is not always the end — drugs can be appealed or covered via individual patient funding requests (IPFRs).
- **"ICER threshold is fixed at £30k"** — the threshold is a reference point, not a hard ceiling. End-of-life treatments can be considered up to £50k/QALY; highly specialised technologies use a different threshold.
- **"RCTs are sufficient for HTA"** — increasingly, HTA bodies demand real-world evidence, patient-reported outcomes, and long-term follow-up data that trials don't provide. Designing trials with HTA evidence in mind is now a Phase II/III imperative.
- **"Market access is the same as regulatory"** — regulatory approval (FDA/EMA) is a necessary but not sufficient condition. Market access and pricing are separate processes requiring different evidence and different stakeholders.

---

## References

- NICE Technology Appraisal guidance: nice.org.uk
- G-BA AMNOG overview: g-ba.de
- ICER: icer.org
- EUnetHTA: eunethta.eu
- ISPOR guidelines on economic evaluation: ispor.org
