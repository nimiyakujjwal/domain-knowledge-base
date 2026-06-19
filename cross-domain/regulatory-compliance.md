# Regulatory Compliance — Cross-Domain Reference

> **Domains:** All  
> **Last updated:** 2026-06-19

---

## Summary

Regulatory compliance means operating within the laws, rules, and standards applicable to an industry. While each domain has its own regulatory bodies and requirements, the underlying framework for managing compliance is broadly similar: identify applicable regulations, assess gaps, implement controls, test effectiveness, and report to regulators.

**Data Privacy deep-dive:** For full coverage of GDPR, CCPA, and HIPAA see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md).

---

## Universal Compliance Framework

```
1. Regulatory Mapping     → identify which regulations apply to the business / product
2. Gap Assessment         → measure current state vs. required state
3. Control Design         → policies, procedures, system controls, training
4. Control Testing        → internal audit, 2nd-line monitoring, penetration testing
5. Issue Management       → log, remediate, and track open findings
6. Regulatory Reporting   → mandatory filings, notifications, self-assessments
7. Regulatory Engagement  → supervisory visits, queries, enforcement responses
```

---

## Key Regulations by Domain

### Life Science & Healthcare
| Regulation | Jurisdiction | Scope |
|---|---|---|
| 21 CFR 312 / 314 | US (FDA) | IND / NDA filings |
| ICH E6 (GCP) | Global | Clinical trial conduct |
| HIPAA / HITECH | US | Patient health data privacy and security; PHI protection; breach notification — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| EU MDR / IVDR | EU | Medical devices and diagnostics |
| GDPR | EU / UK | Personal data including special-category health data; explicit consent or research derogation required — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |

### Banking & Finance
| Regulation | Jurisdiction | Scope |
|---|---|---|
| Basel III / CRR | Global / EU | Capital, liquidity, leverage |
| Dodd-Frank | US | Derivatives, stress testing, Volcker |
| MiFID II | EU | Investment services, markets |
| PSD2 | EU | Open banking, payment services |
| FATF 40 Recommendations | Global | AML/CFT |
| GDPR | EU / UK | Customer personal data (identity, transaction, behavioural); automated credit decisions (Art. 22) — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| CCPA / CPRA | US (California) | California residents' personal information; GLBA partial exemption for core financial data — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| GLBA | US | Customer financial data privacy; Safeguards Rule (security programme) |

### Technology
| Regulation | Jurisdiction | Scope |
|---|---|---|
| GDPR | EU / UK | Personal data processing; Privacy by Design; DPIA; DSR fulfilment — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| CCPA / CPRA | US (California) | Consumer data rights for CA users; applies to SaaS, analytics, and ad tech — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| HIPAA (as BA) | US | Cloud and SaaS vendors handling ePHI must sign BAA and implement Security Rule safeguards — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md) |
| EU AI Act | EU | Risk-based regulation for AI systems (prohibited, high-risk, limited, minimal) |
| NIS2 Directive | EU | Cybersecurity for critical infrastructure |
| SOC 2 | US | SaaS security and availability |
| FedRAMP | US | Cloud services for government |
| ISO 27001 | Global | Information security management |

---

## Three Lines of Defence Model

A near-universal governance model used in regulated industries:

| Line | Who | Role |
|---|---|---|
| 1st Line | Business / Operations | Owns and manages risk day-to-day; first point of control |
| 2nd Line | Risk & Compliance | Sets frameworks, monitors, challenges 1st line |
| 3rd Line | Internal Audit | Independent assurance over 1st and 2nd line effectiveness |

---

## Common Interview Angles

- "How do you approach a compliance gap assessment?"
- "Describe the three lines of defence model."
- "How do you balance regulatory compliance with commercial speed?"
- "What would you do if you discovered a material breach of regulation?"
- "What are the main differences between GDPR, CCPA, and HIPAA?" — see [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md)
- "How does GDPR's right to erasure interact with legal data retention obligations?"
- "What is a DPIA and when must you conduct one?"

---

## References

- Three Lines of Defence: IIA Position Paper (theiia.org)
- FATF 40 Recommendations (fatf-gafi.org)
- EU AI Act overview (artificialintelligenceact.eu)
- GDPR, CCPA, HIPAA: [data-privacy-gdpr-ccpa-hipaa.md](data-privacy-gdpr-ccpa-hipaa.md)
