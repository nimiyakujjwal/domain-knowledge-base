# Domain Knowledge Base

A versioned, interview-focused knowledge base covering industry domains. Each domain is self-contained with concepts, glossary, case studies, and interview Q&A.

---

## Repository Layout

```
domain-knowledge-base/
├── _templates/                     # Reusable markdown templates
│   ├── concept.md
│   ├── domain-overview.md
│   └── interview-qa.md
│
├── cross-domain/                   # Concepts that span multiple domains
│   ├── data-governance.md
│   ├── regulatory-compliance.md
│   └── agile-delivery.md
│
├── life-science-healthcare/
│   ├── README.md                   # Domain overview
│   ├── concepts/
│   ├── glossary.md
│   ├── case-studies/
│   └── interview-qa/
│
├── banking-finance/
│   ├── README.md
│   ├── concepts/
│   ├── glossary.md
│   ├── case-studies/
│   └── interview-qa/
│
├── technology/
│   ├── README.md
│   ├── concepts/
│   ├── glossary.md
│   ├── case-studies/
│   └── interview-qa/
│
├── retail-consumer-goods/          # Stub — contributions welcome
│   └── README.md
│
├── insurance/                      # Stub — contributions welcome
│   └── README.md
│
├── manufacturing-supply-chain/     # Stub — contributions welcome
│   └── README.md
│
├── CONTRIBUTING.md
└── README.md                       ← you are here
```

---

## Domains

| Domain | Status | Topics |
|---|---|---|
| [Life Science & Healthcare](life-science-healthcare/README.md) | Active | Clinical trials, FDA, EHR, pharma, payer-provider |
| [Banking & Finance](banking-finance/README.md) | Active | Capital markets, risk, AML/KYC, core banking, fintech |
| [Technology](technology/README.md) | Active | Cloud, data platforms, AI/ML, software delivery |
| [Retail & Consumer Goods](retail-consumer-goods/README.md) | Stub | Merchandising, supply chain, e-commerce |
| [Insurance](insurance/README.md) | Stub | Underwriting, claims, actuarial, InsurTech |
| [Manufacturing & Supply Chain](manufacturing-supply-chain/README.md) | Stub | Lean, IoT, ERP, procurement |

---

## How to Use

- **Interview prep** — navigate to the domain, read the overview, then work through `interview-qa/`.
- **Adding knowledge** — copy a template from `_templates/`, fill it in, place it under the correct domain.
- **Cross-domain topics** — material that appears in multiple domains lives in `cross-domain/`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full authoring guide.

---

## Versioning Convention

- `main` — stable, reviewed content  
- `draft/*` — work-in-progress branches  
- Tag releases as `v<YYYY-MM>` (e.g. `v2025-06`) for quarterly snapshots
