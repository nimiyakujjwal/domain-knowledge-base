# Concept: Drug Discovery & Pharmaceutical Development

> **Domain:** Life Science & Healthcare  
> **Sub-topic:** Pharmaceutical & Biotech  
> **Difficulty:** Intermediate  
> **Last updated:** 2026-06-19

---

## Summary

Drug development is the process by which a new medicine moves from identifying a biological target through to a marketed product. It is one of the longest (10–15 years), most capital-intensive (~$1–2.5B per approved drug), and highest-failure-rate industries in the world — roughly 1 in 10,000 synthesised compounds ever reaches patients. Understanding the full pipeline is essential for any pharma, biotech, CRO, consulting, or healthtech role.

---

## The Full Pipeline

```
Target ID & Validation → Hit Discovery → Lead Optimisation → Preclinical → IND → Phase I → Phase II → Phase III → NDA/BLA → Approval → Phase IV
|←————————— Discovery (2–5 yr) ————————→|←———— Development (6–10 yr) ————→|←— Regulatory (1–2 yr) —→|← Commercial →|
```

### 1. Target Identification & Validation
- A **target** is a molecule (protein, gene, receptor, enzyme) whose activity is linked to a disease.
- Sources: genomics/proteomics, literature, biobank data, AI-driven target deconvolution.
- Validation confirms that modulating the target produces the desired biological effect without major off-target harm.
- Failure to validate the target is the leading cause of late-stage clinical failure (lack of efficacy).

### 2. Hit Discovery
- **High-Throughput Screening (HTS):** automated testing of large compound libraries (millions of compounds) against the target.
- **Fragment-Based Drug Discovery (FBDD):** screen small molecular fragments; build up potency iteratively.
- **In-silico / AI screening:** ML models predict binding affinity, filtering down the library before physical testing.
- A **hit** is a compound that shows activity against the target at an acceptable concentration.

### 3. Lead Identification & Optimisation
- Hits are profiled for selectivity, potency (IC50/Ki), solubility, metabolic stability.
- **SAR (Structure-Activity Relationship):** systematic modification of chemical structure to improve drug-like properties.
- A **lead** compound has sufficient potency, selectivity, and developability to progress to preclinical.
- **ADMET optimisation:** Absorption, Distribution, Metabolism, Excretion, Toxicity — key parameters for a viable drug.

### 4. Preclinical Development
- In vitro (cell assay) and in vivo (animal model) studies to characterise:
  - Safety / toxicology: acute and chronic tox, genotoxicity, carcinogenicity
  - Pharmacology: mechanism of action, PK/PD
  - Manufacturing feasibility: can the compound be synthesised at scale?
- **IND (Investigational New Drug) Application** filed with FDA before human trials can begin.
- IND includes: preclinical data, proposed clinical protocol, investigator information, manufacturing data.

### 5. Clinical Development (Phase I–IV)
See [clinical-trial-phases.md](clinical-trial-phases.md) for the full breakdown.

Key commercial gate: **Proof of Concept (PoC)** — typically the end of Phase IIa — where the sponsor decides whether efficacy signals justify the multi-hundred-million investment in Phase III.

### 6. Regulatory Submission
- **NDA (New Drug Application):** for small molecule drugs; submitted to FDA in eCTD format.
- **BLA (Biologics License Application):** for biologics (monoclonal antibodies, gene therapies, vaccines).
- **MAA (Marketing Authorisation Application):** EMA equivalent submitted via centralised or decentralised procedure.
- Dossier contains all preclinical, clinical, and manufacturing data in the **CTD (Common Technical Document)** format.
- FDA review target: 10 months (standard); 6 months (Priority Review); 3–4 months (Breakthrough Therapy).

### 7. Post-Marketing (Phase IV & Lifecycle Management)
- Pharmacovigilance: ongoing safety surveillance (see [pharmacovigilance.md](pharmacovigilance.md))
- Label extensions: new indications, new patient populations, new formulations
- **Lifecycle Management (LCM):** strategies to extend commercial value — new delivery devices, combinations, line extensions
- Patent cliff: branded exclusivity ends → generic entry

---

## Key Development Decision Points

| Gate | Question | What happens if "no" |
|---|---|---|
| Target validation | Is this target credible? | Kill and redirect research spend |
| Lead selection | Is the compound developable? | Back to medicinal chemistry |
| IND filing | Sufficient safety to enter humans? | FDA clinical hold |
| End of Phase IIa (PoC) | Is there an efficacy signal? | Terminate (most expensive kill point to avoid) |
| End of Phase III | Does the benefit-risk profile support approval? | Terminate or reformulate |
| NDA/BLA filing | Is the package complete and approvable? | Complete Response Letter (CRL) from FDA |

---

## Regulatory Pathways & Designations (FDA)

| Designation | Criteria | Benefit |
|---|---|---|
| Fast Track | Serious condition + unmet need | Rolling review; more FDA meetings |
| Breakthrough Therapy | Preliminary evidence of substantial improvement | Intensive FDA guidance; rolling review |
| Accelerated Approval | Surrogate or intermediate endpoint reasonably likely to predict clinical benefit | Earlier approval; confirmatory trial required |
| Priority Review | Serious condition + significant improvement in safety or effectiveness | 6-month review vs. 10-month standard |
| Orphan Drug | Disease affecting <200,000 in US | 7-year market exclusivity; tax credits; reduced fees |

---

## Business Model & Commercial Context

- **Blockbuster model:** one drug generating >$1B/year — e.g. Humira ($21B at peak). Requires large indication, broad label, strong marketing.
- **Specialty / rare disease:** smaller patient population, higher price per patient (orphan drugs often $100k–$1M/year).
- **Patent exclusivity:** typically 20 years from filing, but effective exclusivity shorter (~10–12 years) after accounting for development time. Data exclusivity provides additional protection.
- **Biosimilars:** analogous to generics for biologics; complex regulatory pathway (FDA 351(k)); market uptake slower than small-molecule generics.
- **Licensing & M&A:** large pharma often in-licenses or acquires late-stage assets from biotech rather than running discovery internally — explains high M&A activity.

---

## Key Terminology

| Term | Definition |
|---|---|
| ADMET | Absorption, Distribution, Metabolism, Excretion, Toxicity — key properties evaluated in lead optimisation |
| API | Active Pharmaceutical Ingredient — the biologically active component of a drug |
| CTD | Common Technical Document — the globally harmonised dossier format for regulatory submissions |
| HTS | High-Throughput Screening — automated screening of compound libraries against a target |
| IND | Investigational New Drug — FDA application required before first-in-human studies |
| LCM | Lifecycle Management — strategies to extend commercial value of an approved drug |
| PoC | Proof of Concept — typically end of Phase IIa; key investment decision gate |
| SAR | Structure-Activity Relationship — how structural changes to a molecule affect its biological activity |
| TPP | Target Product Profile — pre-defined description of the desired drug's properties (efficacy, safety, route, dosing) |

---

## Common Interview Angles

- "Walk me through the drug development lifecycle from target to market."
- "Why do most drugs fail, and at what stage?"
- "What is the difference between an NDA and a BLA?"
- "What is a Breakthrough Therapy designation and why does it matter commercially?"
- "How does a patent cliff affect a pharmaceutical company's strategy?"
- "What does a CRO do, and why do pharma companies outsource to them?"

---

## Gotchas & Misconceptions

- **"Phase III failure is rare"** — false. ~50% of Phase III trials fail; most failures are due to insufficient efficacy, not safety.
- **"FDA approval = global approval"** — false. Each regulator (EMA, MHRA, PMDA) has its own process; parallel submissions are common but timelines differ.
- **"Generics are the same as biosimilars"** — false. Biosimilars are approved via a separate, more complex pathway (no automatic substitution in many US states without specific legislation).
- **"More patents = longer protection"** — not always. The Hatch-Waxman Act provides data exclusivity periods separate from patent terms.

---

## References

- FDA Drug Development Process overview: fda.gov/patients/drug-development-process
- ICH M4: Common Technical Document structure
- DiMasi et al. (2016) — Cost of new drug development (Tufts CSDD)
- PhRMA: biopharmaceutical research and development statistics (phrma.org)
