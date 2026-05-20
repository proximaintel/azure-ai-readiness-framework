# Scoring Dimensions

The AI Readiness Assessment evaluates enterprises across 6 dimensions. Each dimension is scored 1-5 based on questionnaire responses and architect observations.

---

## 1. Infrastructure Readiness

**What it measures:** The maturity of the Azure environment to support production AI workloads.

**Key indicators:**
- Azure Landing Zone deployed and governed
- Private networking for PaaS services
- GPU compute availability and quota
- Azure OpenAI or AI Foundry access
- Centralized logging and monitoring

**Source:** Questionnaire 01 + environment review

---

## 2. Data Maturity

**What it measures:** The quality, accessibility, and governance of enterprise data for AI consumption.

**Key indicators:**
- Centralized data lake or lakehouse
- Data catalog with lineage
- Automated data quality
- Data accessible without manual extraction
- Vector embeddings or search indexes available

**Source:** Questionnaire 03 + data estate review

---

## 3. AI/ML Capability

**What it measures:** The current state of AI initiatives, tooling, and team expertise.

**Key indicators:**
- Active AI initiatives with defined outcomes
- Centralized AI platform (AI Foundry, Databricks ML)
- Model registry and versioning
- Evaluation metrics tracked
- Dedicated AI team or CoE

**Source:** Questionnaire 02 + stakeholder interviews

---

## 4. Security & Compliance

**What it measures:** The regulatory posture and security controls specific to AI workloads.

**Key indicators:**
- Data classification enforced
- Content safety policies
- Model output audit trails
- Compliance automation (Azure Policy, Defender)
- AI-specific incident response

**Source:** Questionnaire 04 + security review

---

## 5. Organizational Readiness

**What it measures:** Executive alignment, team skills, budget, and change management for AI adoption.

**Key indicators:**
- C-level sponsorship
- Dedicated AI budget
- Defined AI strategy
- Skills development program
- Business stakeholder engagement

**Source:** Questionnaire 05 + stakeholder interviews

---

## 6. Governance & Operations

**What it measures:** The operational maturity for running AI in production — model governance, monitoring, cost management.

**Key indicators:**
- Model governance framework (responsible AI)
- Production monitoring for AI workloads
- Cost management and token budgets
- Change management for model updates
- Rollback and incident procedures

**Source:** Cross-cutting — derived from all questionnaires + architect assessment

---

## Composite Score

The overall AI Readiness Score is the weighted average of all 6 dimensions:

| Dimension | Weight |
|-----------|--------|
| Infrastructure Readiness | 20% |
| Data Maturity | 25% |
| AI/ML Capability | 20% |
| Security & Compliance | 15% |
| Organizational Readiness | 10% |
| Governance & Operations | 10% |

**Interpretation:**
- **4.0-5.0** — Production-ready. Proceed to implementation.
- **3.0-3.9** — Near-ready. Address specific gaps before scaling.
- **2.0-2.9** — Significant gaps. Foundation work required before AI deployment.
- **1.0-1.9** — Not ready. Fundamental infrastructure and organizational changes needed.
