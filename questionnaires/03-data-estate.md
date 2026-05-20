# Questionnaire: Data Estate

> Assesses the maturity of the data platform, governance, and readiness to support AI workloads.

## Instructions

For each question, record the response using the indicated format. Scoring weights are used in the gap analysis matrix.

---

| # | Question | Format | Weight |
|---|----------|--------|--------|
| 1 | What are the primary data platforms in use? (SQL Server, Databricks, Fabric, Snowflake, etc.) | List | — |
| 2 | Is there a centralized data lake or lakehouse? | Yes / No / In Progress | 5 |
| 3 | Is a data catalog in place? (Purview, Unity Catalog, other) | Yes / No / Partial | 4 |
| 4 | Is data lineage tracked end-to-end? | Yes / No / Partial | 3 |
| 5 | Are data quality checks automated? | Yes / No / Manual | 4 |
| 6 | How is data classified? (Automated / Manual / Not classified) | Select | 4 |
| 7 | Are there defined data owners for critical datasets? | Yes / No / Some | 3 |
| 8 | Is data accessible for AI workloads without manual extraction? | Yes / No / Partial | 5 |
| 9 | Are there vector embeddings or search indexes for enterprise data? | Yes / No / Planned | 4 |
| 10 | What percentage of critical data is in cloud-native storage? | Percentage | 3 |
| 11 | Is there a data retention and lifecycle policy? | Yes / No / Informal | 2 |
| 12 | Are PII/PHI datasets identified and access-controlled? | Yes / No / Partial | 5 |
| 13 | Rate the overall data estate readiness for AI (1-5) | Scale 1-5 | 5 |

---

## Scoring Guide

- **5** — AI-ready: Lakehouse deployed, governed, cataloged, quality automated, embeddings available
- **4** — Near-ready: Platform exists, governance in place, minor gaps in quality or accessibility
- **3** — Developing: Some centralization, governance starting, data accessible but not optimized for AI
- **2** — Fragmented: Multiple silos, no governance, manual quality checks
- **1** — Legacy: On-premises warehouses, no cloud data platform, no governance
