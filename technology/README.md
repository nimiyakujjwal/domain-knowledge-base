# Technology — Overview

> **Status:** Active  
> **Last updated:** 2026-06-19

---

## What This Domain Covers

Technology as a domain covers the foundations of modern software-driven organisations: cloud infrastructure, data engineering and analytics, AI/ML, software delivery, cybersecurity, and enterprise architecture. Unlike vertical domains (finance, healthcare), this domain cuts across all industries and underpins digital transformation programmes everywhere.

---

## Core Sub-domains

| Sub-domain | Description |
|---|---|
| Cloud & Infrastructure | Public/private/hybrid cloud, IaaS/PaaS/SaaS, networking, containers, Kubernetes |
| Data Engineering & Platforms | Pipelines, lakes, warehouses, lakehouses, streaming, data mesh |
| AI / ML & Data Science | Model lifecycle, MLOps, LLMs, responsible AI, experimentation |
| Software Engineering & Delivery | SDLC, agile, DevOps/CI-CD, architecture patterns, APIs |
| Cybersecurity | Identity & access, threat modelling, SIEM, zero-trust, SOC operations |
| Enterprise Architecture | TOGAF, integration patterns, ERP/CRM modernisation, microservices |

---

## Key Stakeholders / Personas

- **CTO / CIO** — sets technology strategy and investment priorities
- **Solutions / Enterprise Architect** — defines reference architectures and governs patterns
- **Data Engineer / Platform Engineer** — builds and operates data or cloud infrastructure
- **Data Scientist / ML Engineer** — builds predictive and generative AI solutions
- **Software Engineer / Dev** — designs and ships application features
- **DevOps / SRE** — reliability, deployment pipelines, observability
- **CISO / Security Analyst** — owns security posture, incident response
- **Product Manager** — bridges business requirements and engineering delivery

---

## Regulatory & Compliance Landscape

- **GDPR / CCPA:** Personal data handling, right to erasure, consent management
- **SOC 2 Type II:** SaaS vendor security and availability attestation
- **ISO 27001:** Information security management system
- **NIST CSF:** US cybersecurity framework (Identify/Protect/Detect/Respond/Recover)
- **AI Act (EU):** Risk-based regulation for AI systems (prohibited, high-risk, limited, minimal)
- **FedRAMP (US):** Cloud services used by US federal government

---

## Industry Trends (current)

- **Generative AI / LLMs:** RAG pipelines, agentic workflows, AI-assisted software development
- **Platform Engineering:** Internal Developer Platforms (IDPs) to improve developer experience
- **Data Mesh:** domain-oriented, decentralised data ownership replacing monolithic lakes
- **FinOps:** Cloud cost management as a discipline alongside engineering
- **Zero-Trust Security:** "never trust, always verify" replacing perimeter-based security models
- **Quantum Computing:** early-stage but strategic; post-quantum cryptography already in NIST standards

---

## Technology Stack Patterns

- **Cloud:** AWS, Azure, GCP; Terraform / Pulumi for IaC; Kubernetes + Helm
- **Data:** dbt, Apache Spark, Kafka, Airflow; Snowflake, Databricks, BigQuery
- **ML:** Python, scikit-learn, PyTorch, HuggingFace, MLflow, SageMaker, Vertex AI
- **Delivery:** GitHub Actions, GitLab CI, ArgoCD, Backstage (IDP), DORA metrics
- **Observability:** Prometheus, Grafana, Datadog, OpenTelemetry
- **Security:** CrowdStrike, Wiz, HashiCorp Vault, Okta, Azure AD

---

## Quick-Reference Glossary

See [glossary.md](glossary.md) for the full list.

| Acronym | Meaning |
|---|---|
| IaaS / PaaS / SaaS | Infrastructure / Platform / Software as a Service |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration / Continuous Delivery |
| MLOps | Machine Learning Operations |
| RAG | Retrieval-Augmented Generation |
| SRE | Site Reliability Engineering |
| SLO / SLA / SLI | Service Level Objective / Agreement / Indicator |
| IAM | Identity and Access Management |
| SIEM | Security Information and Event Management |
| DORA | DevOps Research and Assessment (metrics: deployment frequency, lead time, MTTR, change failure rate) |
| ETL / ELT | Extract-Transform-Load / Extract-Load-Transform |
| DAG | Directed Acyclic Graph (workflow scheduling) |

---

## Domain Map

```
Technology
├── Cloud & Infrastructure
│   ├── IaaS / Compute & Networking
│   ├── Containerisation & Kubernetes
│   └── IaC & Platform Engineering
├── Data Engineering & Platforms
│   ├── Batch & Streaming Pipelines
│   ├── Data Warehouse / Lakehouse
│   └── Data Mesh & Governance
├── AI / ML
│   ├── Classical ML & Feature Engineering
│   ├── Deep Learning & LLMs
│   └── MLOps & Responsible AI
├── Software Engineering & Delivery
│   ├── System Design & Architecture
│   ├── API Design
│   └── DevOps & CI/CD
└── Cybersecurity
    ├── Identity & Access Management
    ├── Threat Detection & Response
    └── Application Security
```

---

## Where to Go Next

- [Concepts](concepts/)
- [Glossary](glossary.md)
- [Interview Q&A](interview-qa/)
- [Case Studies](case-studies/)
