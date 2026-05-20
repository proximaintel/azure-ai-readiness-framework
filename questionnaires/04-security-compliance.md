# Questionnaire: Security & Compliance

> Assesses the security posture and regulatory compliance readiness for AI workloads.

## Instructions

For each question, record the response using the indicated format. Scoring weights are used in the gap analysis matrix.

---

| # | Question | Format | Weight |
|---|----------|--------|--------|
| 1 | Which regulatory frameworks apply? (HIPAA, FedRAMP, PCI, SOC 2, etc.) | List | — |
| 2 | Is data classification enforced for AI training/grounding data? | Yes / No / Partial | 5 |
| 3 | Are private endpoints required for all PaaS services? | Yes / No / Some | 4 |
| 4 | Is there a content safety or responsible AI policy? | Yes / No / In Development | 4 |
| 5 | Are AI model outputs logged and auditable? | Yes / No / Partial | 5 |
| 6 | Is there a model risk management framework (e.g., SR 11-7 for financial services)? | Yes / No / N/A | 4 |
| 7 | Are encryption standards enforced at rest and in transit? | Yes / No / Partial | 3 |
| 8 | Is there a DLP policy covering AI-processed data? | Yes / No / Planned | 3 |
| 9 | Is Microsoft Defender for Cloud enabled with regulatory compliance dashboards? | Yes / No / Partial | 3 |
| 10 | Are AI workloads subject to the same change management as production systems? | Yes / No | 3 |
| 11 | Is there an incident response plan that covers AI-specific failures? | Yes / No | 3 |
| 12 | Rate the overall security and compliance readiness for AI (1-5) | Scale 1-5 | 5 |

---

## Scoring Guide

- **5** — Production-ready: Full compliance automation, content safety, audit trails, model governance
- **4** — Near-ready: Compliance framework in place, minor gaps in AI-specific controls
- **3** — Developing: General security posture is good but AI-specific governance is missing
- **2** — Gaps: Compliance is reactive, no AI-specific policies, limited audit capability
- **1** — At risk: No compliance automation, no data classification, no AI governance
