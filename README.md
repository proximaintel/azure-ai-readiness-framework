# Azure AI Readiness Framework

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**A structured framework for evaluating enterprise AI readiness on Azure.**

Built by [Proxima Intelligence](https://proximaintel.com) — Enterprise Cloud & AI Consulting.

---

## Overview

Most enterprise AI initiatives stall between pilot and production. The gap isn't the model — it's the infrastructure, data, governance, and organizational readiness required to operate AI at scale.

This framework provides a repeatable methodology for assessing where an enterprise stands, identifying what's blocking production AI, and building a prioritized roadmap to close the gaps.

## Who This Is For

- VP of Engineering / CTO evaluating AI production readiness
- Chief Data Officer building the case for AI infrastructure investment
- Director of Enterprise Architecture designing the AI platform strategy
- Enterprises in regulated industries (financial services, healthcare, government) with AI pilots that haven't reached production

## Framework Dimensions

The assessment scores readiness across 6 dimensions:

| # | Dimension | What It Measures |
|---|-----------|-----------------|
| 1 | Infrastructure Readiness | Azure environment maturity, landing zone, networking, compute |
| 2 | Data Maturity | Sources, quality, governance, cataloging, lineage |
| 3 | AI/ML Capability | Current initiatives, model ops, tooling, team skills |
| 4 | Security & Compliance | Regulatory posture, data classification, encryption, audit readiness |
| 5 | Organizational Readiness | Executive sponsorship, skills, change management, budget |
| 6 | Governance & Operations | Model governance, responsible AI, monitoring, cost management |

Each dimension is scored 1-5. The composite score determines overall readiness and prioritizes the roadmap.

## Repository Structure

```
├── questionnaires/       # 5 structured assessment questionnaires
├── scoring/              # Scoring rubric and dimension definitions
├── templates/            # Report, gap analysis, roadmap, and briefing templates
├── architecture/         # Target state reference architecture
└── docs/                 # Methodology and engagement guide
```

## Questionnaires

| File | Domain | Questions |
|------|--------|-----------|
| [01-azure-environment.md](questionnaires/01-azure-environment.md) | Azure Infrastructure | 12 |
| [02-ai-initiatives.md](questionnaires/02-ai-initiatives.md) | AI/ML Projects | 12 |
| [03-data-estate.md](questionnaires/03-data-estate.md) | Data Platform | 13 |
| [04-security-compliance.md](questionnaires/04-security-compliance.md) | Security & Compliance | 12 |
| [05-organizational-readiness.md](questionnaires/05-organizational-readiness.md) | Organization & People | 11 |

## Scoring

- [Scoring Rubric](scoring/scoring-rubric.md) — how to score, what each level means, composite calculation
- [Dimensions](scoring/dimensions.md) — detailed definition of each scoring dimension

## Templates

- [Report Outline](templates/report-outline.md) — structure for the 20-30 page deliverable
- [Gap Analysis Matrix](templates/gap-analysis-matrix.md) — current vs target scoring with remediation priorities
- [Roadmap Template](templates/roadmap-template.md) — 30/60/90 day initiative plan
- [Executive Briefing](templates/executive-briefing-outline.md) — slide-by-slide outline for leadership presentation

## Architecture

- [Target State — Azure AI Foundry](architecture/target-state-ai-foundry.md) — reference architecture for regulated environments

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting improvements.

## About Proxima Intelligence

[Proxima Intelligence](https://proximaintel.com) is an enterprise cloud and AI consulting firm specializing in Microsoft Azure. We deliver the AI Readiness Assessment as a [fixed-scope accelerator](https://proximaintel.com/accelerators/ai-readiness) for regulated enterprises.

Senior architects on every engagement. No bait-and-switch.

---

*© Proxima Intelligence LLC. Licensed under Apache 2.0.*
