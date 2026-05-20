# Target State: Azure AI Foundry for Regulated Enterprises

> Reference architecture for production AI on Azure in regulated environments.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Azure AI Foundry Workspace                    │
│                    (Managed Virtual Network)                      │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Azure OpenAI │  │  AI Search   │  │   Agent Service       │  │
│  │ (GPT-4o,     │  │  (Grounding) │  │   (Orchestration)     │  │
│  │  Embeddings) │  │              │  │                       │  │
│  └──────┬───────┘  └──────┬───────┘  └───────────┬───────────┘  │
│         │                  │                      │              │
│         └──────────────────┼──────────────────────┘              │
│                            │                                     │
│  ┌─────────────────────────┼─────────────────────────────────┐  │
│  │              Private Endpoints (all services)              │  │
│  └─────────────────────────┼─────────────────────────────────┘  │
└────────────────────────────┼─────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │   Hub VNet      │
                    │  (Azure FW,     │
                    │   DNS, Bastion) │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────┴───┐  ┌──────┴─────┐  ┌────┴────────┐
     │ Data Lake  │  │ Monitoring │  │ On-Premises │
     │ (ADLS Gen2)│  │ (Log Ana.) │  │ (ExpressRt) │
     └────────────┘  └────────────┘  └─────────────┘
```

---

## Components

### AI Foundry Workspace
- Managed virtual network (no public access)
- Private endpoints for all connected services
- Approved outbound rules only (Microsoft services)
- Project-level isolation for different teams/use cases

### Model Deployments
- Azure OpenAI: GPT-4o (reasoning), text-embedding-ada-002 (embeddings)
- Optional: GPT-4.1 (agentic), o3 (complex reasoning), Phi-4 (routing)
- Provisioned throughput for predictable workloads
- Token-based for development and bursty workloads

### Grounding Layer
- Azure AI Search: vector + hybrid search over enterprise data
- ADLS Gen2: document storage for file search
- Custom APIs: function calling to line-of-business systems
- Microsoft Graph: M365 content (if applicable)

### Agent Service
- Native orchestration (plan → act → observe → repeat)
- Tool definitions with typed inputs/outputs
- Human-in-the-loop checkpoints for high-risk actions
- Multi-agent patterns for complex domains

### Governance
- Content safety filters (input + output)
- RBAC: who can deploy models, create agents, access data
- Audit logging: every agent action with full context
- Evaluation gates: groundedness, relevance, safety metrics
- Model versioning and rollback procedures

### Networking
- All traffic over private endpoints
- No public internet exposure
- DNS resolution via Private DNS Zones
- Hub VNet integration for on-premises access

### Monitoring
- Application Insights: token usage, latency, errors
- Azure Monitor: infrastructure health
- Custom dashboards: cost per agent, evaluation drift
- Alerting: error rate thresholds, budget limits

---

## Compliance Considerations

| Framework | Key Controls Addressed |
|-----------|----------------------|
| HIPAA | Data encryption, access logging, PHI isolation, BAA coverage |
| FedRAMP | Boundary protection, audit trails, access control, CM |
| PCI DSS | Network segmentation, encryption, logging, access restriction |
| SOC 2 | Availability, confidentiality, processing integrity |

---

## Deployment

This architecture is deployed using:
- **Bicep/Terraform** for infrastructure (see [azure-ai-foundry-quickstart](https://github.com/proximaintel/azure-ai-foundry-quickstart))
- **GitHub Actions** for CI/CD
- **Azure Policy** for governance enforcement (see [compliance-policy-library](https://github.com/proximaintel/compliance-policy-library))
