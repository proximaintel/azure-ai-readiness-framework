# Questionnaire: Azure Environment

> Assesses the maturity of the client's Azure infrastructure and its readiness to support production AI workloads.

## Instructions

For each question, record the response using the indicated format. Scoring weights are used in the gap analysis matrix.

---

| # | Question | Format | Weight |
|---|----------|--------|--------|
| 1 | How many Azure subscriptions are currently in use? | Number | — |
| 2 | Is there a management group hierarchy in place? | Yes / No / Partial | 3 |
| 3 | Has an Azure Landing Zone been deployed (CAF-aligned)? | Yes / No / In Progress | 5 |
| 4 | What is the current Defender for Cloud Secure Score? | Percentage | 4 |
| 5 | Is Azure Policy actively enforcing governance controls? | Yes (deny) / Audit only / No | 4 |
| 6 | Is there a hub-spoke or Virtual WAN network topology? | Yes / No / Flat | 3 |
| 7 | Are private endpoints used for PaaS services? | Always / Sometimes / Never | 4 |
| 8 | Is Privileged Identity Management (PIM) configured for admin roles? | Yes / No / Partial | 3 |
| 9 | Is there a centralized Log Analytics workspace with diagnostic settings? | Yes / No / Partial | 3 |
| 10 | Are GPU-capable compute SKUs available in the subscription's region? | Yes / No / Unknown | 2 |
| 11 | Is there an existing Azure OpenAI resource or quota approved? | Yes / No / Requested | 4 |
| 12 | Rate the overall Azure environment maturity for AI workloads (1-5) | Scale 1-5 | 5 |

---

## Scoring Guide

- **5** — Production-ready: Landing zone deployed, policies enforcing, private networking, GPU quota approved
- **4** — Near-ready: Most foundations in place, minor gaps in networking or policy
- **3** — Developing: Some structure exists but significant gaps in governance or security
- **2** — Early: Subscriptions exist but no formal architecture or governance
- **1** — Ad hoc: No structure, no policies, no centralized management
