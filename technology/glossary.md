# Technology — Glossary

Key terms, acronyms, and definitions used across the domain. Entries are alphabetical.

---

| Term / Acronym | Full Form | Definition |
|---|---|---|
| API | Application Programming Interface | Contract defining how software components communicate; REST and GraphQL are common styles |
| BAA | Business Associate Agreement | HIPAA-required contract binding any third party handling ePHI on behalf of a covered entity; AWS, Azure, GCP all offer BAAs |
| CAP Theorem | Consistency, Availability, Partition Tolerance | Distributed systems can guarantee at most 2 of 3 properties simultaneously |
| CD | Continuous Delivery / Deployment | Practice of automatically releasing validated code to staging (delivery) or production (deployment) |
| CDN | Content Delivery Network | Geographically distributed cache network serving static assets with low latency |
| CI | Continuous Integration | Practice of frequently merging code and running automated tests to detect integration issues early |
| CCPA / CPRA | California Consumer Privacy Act / California Privacy Rights Act | California privacy law; opt-out model for sale/sharing of personal information; applies to SaaS and data platforms serving California users |
| CMEK | Customer-Managed Encryption Key | Cloud encryption key controlled by the customer (not the provider) via KMS; required for high-compliance workloads (HIPAA ePHI, GDPR sensitive data) |
| CMP | Consent Management Platform | System for collecting, storing, and enforcing granular consent (OneTrust, TrustArc, Cookiebot); required for GDPR cookie compliance and CCPA opt-out |
| CQRS | Command Query Responsibility Segregation | Pattern separating read (query) and write (command) models for a data store |
| DAG | Directed Acyclic Graph | Workflow structure where tasks have dependencies but no cycles; used in Airflow, dbt |
| DORA | DevOps Research and Assessment | Four key metrics: deployment frequency, lead time for changes, MTTR, change failure rate |
| Differential Privacy | — | Mathematical privacy guarantee adding calibrated noise to outputs so individual records cannot be inferred from aggregate statistics |
| DPIA | Data Protection Impact Assessment | GDPR Art. 35 mandatory assessment before high-risk personal data processing (profiling at scale, new surveillance, special-category data) |
| DSR | Data Subject Request | Request from an individual exercising GDPR/CCPA rights (access, erasure, portability, correction) — must be fulfilled within 30 days (GDPR) or 45 days (CCPA) |
| EDA | Event-Driven Architecture | System design where services communicate via asynchronous events (Kafka, SNS/SQS) |
| ETL / ELT | Extract-Transform-Load / Extract-Load-Transform | Data pipeline patterns; ELT shifts transformation into the target warehouse |
| FinOps | Financial Operations | Practice of managing and optimising cloud spend across engineering and finance teams |
| GDPR | General Data Protection Regulation | EU/UK regulation for personal data processing; 7 principles, 6 lawful bases, strong individual rights; max fine €20M or 4% global turnover |
| gRPC | Google Remote Procedure Call | High-performance RPC framework using Protocol Buffers; common in microservices |
| HIPAA | Health Insurance Portability and Accountability Act | US law protecting ePHI; requires BAA with cloud vendors, encryption, access controls, audit logs, breach notification within 60 days |
| IaC | Infrastructure as Code | Managing infrastructure via declarative config files (Terraform, Pulumi, Bicep) |
| IDP | Internal Developer Platform | Self-service platform abstracting infrastructure from developers (e.g. Backstage) |
| k8s | Kubernetes | Container orchestration platform for deploying, scaling, and managing containerised apps |
| LLM | Large Language Model | Deep learning model trained on large text corpora for NLP tasks (GPT-4, Claude, Gemini) |
| MLOps | Machine Learning Operations | Practices for deploying, monitoring, and maintaining ML models in production |
| MTTR | Mean Time To Recovery | Average time to restore service after an incident — key SRE metric |
| OTel | OpenTelemetry | Vendor-neutral observability framework for traces, metrics, and logs |
| RAG | Retrieval-Augmented Generation | LLM pattern combining vector search retrieval with generation for grounded answers |
| PHI / ePHI | Protected Health Information / electronic PHI | HIPAA-regulated health data that identifies an individual; ePHI is PHI in electronic form — subject to Security Rule |
| PIA | Privacy Impact Assessment | Assessment of privacy risks from a system or process — equivalent to DPIA; term more common in US federal context |
| Pseudonymisation | — | Replacing identifiers with artificial tokens while keeping the mapping separately secured; reduces GDPR risk but data remains personal data |
| RBAC | Role-Based Access Control | Access control model granting permissions based on user roles |
| SLA / SLO / SLI | Service Level Agreement / Objective / Indicator | SLI = measured metric; SLO = target value; SLA = contractual commitment |
| SRE | Site Reliability Engineering | Discipline applying software engineering to infrastructure and operations (Google origin) |
| SSO | Single Sign-On | Authentication scheme allowing one login to access multiple services |
| TLS | Transport Layer Security | Cryptographic protocol for secure communication over a network (replaced SSL) |
| VPC | Virtual Private Cloud | Isolated network partition within a public cloud (AWS VPC, Azure VNet) |
| WAF | Web Application Firewall | Security layer filtering malicious HTTP traffic (OWASP Top 10 protection) |
| Zero-Trust | — | Security model where no entity is trusted by default; continuous verification required |
