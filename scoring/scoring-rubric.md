# Scoring Rubric

## How to Score

Each dimension is scored 1-5 based on:
1. Questionnaire responses (quantitative)
2. Architect observations during environment review (qualitative)
3. Stakeholder interview findings (qualitative)

The assessor assigns a score per dimension using the criteria below, then calculates the composite score using dimension weights.

---

## Score Definitions

| Score | Level | Description |
|-------|-------|-------------|
| 5 | Optimized | Production-ready. Controls automated. Continuous improvement in place. |
| 4 | Managed | Mostly ready. Minor gaps identified. Clear path to production. |
| 3 | Defined | Foundations exist but significant work needed. Processes documented but not fully implemented. |
| 2 | Repeatable | Some structure exists. Inconsistent execution. Key gaps in governance or tooling. |
| 1 | Ad Hoc | No formal structure. Manual processes. Significant risk if AI is deployed. |

---

## Scoring Process

1. Complete all 5 questionnaires with client stakeholders
2. Conduct Azure environment review (Reader access required)
3. Score each dimension independently using the criteria in [dimensions.md](dimensions.md)
4. Calculate composite score using weights
5. Identify top 3 gaps (lowest-scoring dimensions with highest business impact)
6. Map gaps to roadmap initiatives

---

## Composite Calculation

```
Composite = (Infrastructure × 0.20) + (Data × 0.25) + (AI/ML × 0.20) 
          + (Security × 0.15) + (Organizational × 0.10) + (Governance × 0.10)
```

---

## Readiness Bands

| Composite Score | Readiness Level | Recommended Next Step |
|----------------|-----------------|----------------------|
| 4.0 – 5.0 | Production-ready | Proceed to AI Foundry Quickstart |
| 3.0 – 3.9 | Near-ready | Address 1-2 critical gaps, then implement |
| 2.0 – 2.9 | Foundation needed | Landing Zone + Data Platform work first |
| 1.0 – 1.9 | Not ready | Organizational alignment + infrastructure fundamentals |

---

## Example Scoring

| Dimension | Score | Notes |
|-----------|-------|-------|
| Infrastructure Readiness | 3 | Landing zone partial, no private endpoints |
| Data Maturity | 2 | Siloed warehouses, no catalog, no quality automation |
| AI/ML Capability | 3 | Two pilots active, no platform, no governance |
| Security & Compliance | 4 | Strong general posture, missing AI-specific controls |
| Organizational Readiness | 4 | C-level sponsor, budget allocated, team forming |
| Governance & Operations | 2 | No model governance, no AI monitoring |
| **Composite** | **2.9** | **Foundation needed — prioritize data platform and governance** |
