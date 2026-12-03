# Microsoft Foundry

Infrastructure-as-Code (IaC) for deploying and managing Microsoft Foundry resources on Azure.

> ⚠️ **Technology Clarification:** Microsoft Foundry and Azure AI Foundry are **not interchangeable**—they use different ARM resource providers (`Microsoft.CognitiveServices` vs `Microsoft.MachineLearningServices`). See the [Technology Reference](AGENTS.md#technology-reference) for details.

## What This Is

This repository provides **Infrastructure-as-Code** for Microsoft Foundry, which currently includes:
- Bicep templates for provisioning Azure AI Services (Cognitive Services)
- Foundry project configuration
- A default model deployment so the baseline is runnable out of the box
- Observability (Log Analytics + Application Insights) connected to the project so agent runs are traceable in the portal (optional, on by default via `enableObservability`)
- Optional Foundry Guide feedback loop, authenticated browser client, and per-user token quota
- Azure Developer CLI (azd) integration for streamlined deployment
- Human and AI collaboration guidance (AGENTS.md)

**Current Focus:** This repository primarily provides Microsoft Foundry IaC, with optional application samples and deployment automation.

> **Adjacent enterprise integration:** The [Microsoft Agent 365 SDK](https://learn.microsoft.com/microsoft-agent-365/developer/agent-365-sdk) is optional for application code. Foundry can [sync published `prompt agent` and `hosted agent` records](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-365-integration) to the Agent 365 registry without it. [Foundry activity collection defaults to on](https://learn.microsoft.com/azure/foundry/agents/how-to/configure-agent-365-data-collection#default-state) in licensed tenants where an admin has enabled Agent 365 and accepted its terms; this baseline does not opt out. See [SDK Boundaries](AGENTS.md#sdk-boundaries) for the SDK and the separate Microsoft OpenTelemetry Distro.

## Getting Started

### Prerequisites

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed
- [Azure Developer CLI (azd)](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd) installed
- An active Azure subscription with Contributor role or higher

## Recommended Setup Order

| Step | Document | Purpose |
|------|----------|---------|
| **1** | [azure-oidc-setup.md](docs/azure-oidc-setup.md) | Configure GitHub Actions OIDC for automated deployments |
| **2** | [azd-deployment.md](docs/azd-deployment.md) | Deploy infrastructure with `azd up` |
| **3** | [agent-creation.md](docs/agent-creation.md) | Create AI agents programmatically |
| **4** *(optional)* | [foundry-guide-feedback-loop.md](docs/foundry-guide-feedback-loop.md) | Demonstrate feedback-to-GitHub issue automation |
| **5** *(optional)* | [foundry-guide-web-app.md](docs/foundry-guide-web-app.md) | Deploy an authenticated desktop/mobile browser client |
| **6** *(optional)* | [entra-agent-identity.md](docs/entra-agent-identity.md) | Enable agents to authenticate as themselves |
| **7** *(optional)* | [Agent 365 registry](https://learn.microsoft.com/microsoft-agent-365/admin/agent-registry-overview) | View published Foundry agents in the Microsoft 365 admin center |
| **8** *(optional)* | [agent-mcp-oauth.md](docs/agent-mcp-oauth.md) | Connect an agent to an OAuth-authenticated remote MCP server |
| **9** *(optional)* | [end-user-token-governance-approaches.md](docs/end-user-token-governance-approaches.md) | Compare end-user token reporting and quota approaches |

> **Note:** Step 1 (OIDC) is optional if you only plan to deploy locally. It's recommended when using GitHub Actions for CI/CD.

## Documentation Test History

- 2026-12-03: PASS (Agent 365 content accuracy). Checked SDK and telemetry boundaries, Foundry logging defaults, and the registry guidance against Microsoft Learn. No Azure or tenant operations were run.