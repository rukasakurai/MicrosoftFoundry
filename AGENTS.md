# AGENTS.md

## Repository Purpose

This repository provides **Infrastructure-as-Code (IaC) for Microsoft Foundry**, using Bicep templates and Azure Developer CLI (azd).

**Current State:** The repository is actively used for provisioning Microsoft Foundry infrastructure on Azure.

## Collaboration & Decision-Making Style

- **Infrastructure-first**: Prioritize infrastructure stability and reproducibility
- **Start lean**: Prefer minimal, focused implementations over comprehensive solutions
- **Minimize changes**: Make the smallest possible modifications to achieve the goal
- **Defer specifics**: Avoid hardcoding environment-specific values (tenant IDs, subscription IDs, secrets)
- **Public-safe by default**: Never suggest or add sensitive information (secrets, Azure IDs, API keys)
- **Use azd patterns**: Follow Azure Developer CLI conventions for infrastructure and deployment
- **Bicep best practices**: Use parameterization, abbreviations, and modular design
- **Validate assumptions**: Test infrastructure changes in isolated environments before committing
- **Document limitations**: Clearly document known limitations and migration paths rather than hiding technical debt

## Constraints & Assumptions

### Infrastructure

- **Bicep as IaC language**: All infrastructure is defined using Bicep
- **azd integration**: Deployment is orchestrated through Azure Developer CLI
- **Resource naming**: Use abbreviations.json for consistent resource naming conventions
- **Environment-specific**: Support multiple environments (dev, staging, prod) through azd environments

### Security & Configuration

- **No secrets or identifiers**: All Azure/cloud credentials must be configured per deployment environment
- **OIDC for CI/CD**: Use OpenID Connect for GitHub Actions authentication (when configured)
- **Public network access**: Default to enabled for development; the Bicep template has no per-environment override
- **Managed identities**: Use system-assigned managed identities for Azure resources

### Development & Deployment

- **Primary language**: .NET 10 is the preferred implementation language
- **No license file**: License choice is deferred to repository owner
- **Minimal CI/CD**: CI/CD patterns should be added as needed for the project
- **E2E testing before merge**: Changes must be validated end-to-end (from a clean `azd up` through the affected flow) before merging to `main`. How much testing — including whether to run wider regression — is a per-PR judgment call. The repository owner may override this requirement when necessary; the override should be visible (e.g., noted in the PR). Fully-automated CI E2E is a non-goal for now; a human-attested check with an easy owner override is preferred. For the runnable procedure and the map of testable surfaces, see the [`e2e-foundry-baseline`](.github/skills/e2e-foundry-baseline/SKILL.md) skill.
- **Region flexibility**: Support deployment to Azure regions with the required services, model version, deployment type, and quota
- **SKU parameterization**: Allow customization of service tiers through parameters

## Agent Roles & Responsibilities

When working on this repository, AI agents should:

1. **For Infrastructure Changes:**
   - Review existing Bicep templates and follow established patterns
   - Validate parameter types, constraints, and default values
   - Ensure changes are compatible with azd deployment workflow
   - Test deployments in non-production environments

2. **For Documentation Updates:**
   - Keep deployment guides synchronized with infrastructure changes
   - Update configuration examples when parameters change
   - Maintain accuracy of resource descriptions and capabilities
   - Document known limitations and future migration paths transparently
   - Avoid adding troubleshooting sections unless explicitly requested by the user

## Technology Reference

> ⚠️ **Important:** Microsoft Foundry and Azure AI Foundry are **not interchangeable** and use **different ARM resource providers**. This section clarifies the technologies used in this repository.

> ⚠️ **Documentation Confusion Warning:** Microsoft's official documentation states "Azure AI Foundry is now Microsoft Foundry" from a **branding perspective**. However, from an **Azure Resource Manager technical perspective**, these remain **distinct products** with different resource providers. During the documentation transition period, public documentation may use "Azure AI Foundry" and "Microsoft Foundry" interchangeably. **In this repository, we maintain strict technical distinctions** based on ARM resource providers, not branding.

The Microsoft AI ecosystem evolves rapidly, and terminology can be confusing. This reference documents the precise technical identifiers for technologies used in this repository.

| Technology Name | Technical Identifier |
|-----------------|---------------------|
| **Microsoft Foundry** | `Microsoft.CognitiveServices/accounts` (kind: `AIServices`) |
| **Foundry Projects** | `Microsoft.CognitiveServices/accounts/projects` |
| **Foundry Applications** | `Microsoft.CognitiveServices/accounts/projects/applications` |
| **Agent Deployments** | `Microsoft.CognitiveServices/accounts/projects/applications/agentDeployments` |
| **Azure AI Foundry (Hub)** | `Microsoft.MachineLearningServices/workspaces` (kind: `Hub`) |
| **Azure AI Foundry (Project)** | `Microsoft.MachineLearningServices/workspaces` (kind: `Project`) |
| **Azure Machine Learning** | `Microsoft.MachineLearningServices/workspaces` (kind: `Default`) |
| **Microsoft Agent Framework (.NET)** | NuGet: `Microsoft.Agents.AI.*`; application-side agent orchestration with Foundry integrations |
| **Microsoft 365 Agents SDK** | Optional application-side channel, activity, and conversation-state framework; not a Foundry ARM resource |
| **Microsoft Agent 365 SDK** | Optional application-side integration for Entra-backed agent identity, governed Work IQ MCP tools, and notifications; not a Foundry ARM resource |
| **Foundry IQ (knowledge base / RAG)** | Azure AI Search agentic retrieval (`Microsoft.Search`), data-plane; reached from Foundry via a connection |

### SDK Boundaries

These similarly named SDKs occupy different layers and can be used together:

- **Microsoft Agent Framework** supplies application-side model invocation, tools, workflows, and agent orchestration. This repository uses its Foundry integration in the optional .NET feedback sample.
- **Microsoft 365 Agents SDK** supplies channel, activity-protocol, authentication, and conversation-state plumbing. It is optional when a self-hosted application needs channels such as Teams, web chat, or Slack; it is not required to create a Foundry Agent Service record.
- **Microsoft Agent 365 SDK** adds Entra-backed agent identity, governed Work IQ MCP tools, and notifications to an existing application. It does not create or host the application or replace its framework, and it is not a baseline dependency. Microsoft 365 workload notifications require an agent user account and a tenant enrolled in Frontier preview.

For new application telemetry to Agent 365, use the separate [Microsoft OpenTelemetry Distro](https://learn.microsoft.com/microsoft-agent-365/developer/microsoft-opentelemetry). The legacy Agent 365 Observability SDK packages are deprecated.

**Foundry integration without the SDK.** Foundry [syncs published `prompt agent` and `hosted agent` records](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-365-integration) to the Agent 365 registry. [Foundry activity collection defaults to on](https://learn.microsoft.com/azure/foundry/agents/how-to/configure-agent-365-data-collection#default-state) in licensed tenants where an admin has enabled Agent 365 and accepted its terms. This repository's Bicep does not set `a365LoggingEnabled` to opt out. The `enableObservability` parameter controls the Application Insights integration, not Agent 365 data collection.

Organization-wide inventory, lifecycle controls, data protection, and threat detection are Microsoft Agent 365 platform capabilities delivered through the Microsoft 365 admin center, Microsoft Entra, Microsoft Purview, and Microsoft Defender. Installing the SDK alone does not enable them.

References: [Microsoft Agent 365 SDK overview](https://learn.microsoft.com/microsoft-agent-365/developer/agent-365-sdk), [Microsoft Agent 365 overview](https://learn.microsoft.com/microsoft-agent-365/overview), and [Microsoft 365 Agents SDK overview](https://learn.microsoft.com/microsoft-365/agents-sdk/agents-sdk-overview).

### Agent Terminology

Foundry uses similar labels across different product surfaces. They are not one hierarchy.

Writing and naming rules:

- Render exact classifications and feature names in backticks, such as `prompt agent`, `hosted agent`, `custom agent`, `external agent`, and `AI Red Teaming Agent`.
- Use product and service names without backticks, such as Microsoft Foundry, Foundry Agent Service, and Foundry Control Plane.
- Use bold for portal labels and navigation.
- Avoid the bare word *agent*; use the exact classification when relevant.
- Use *agentic application* only when planning, tool use, state, goal pursuit, or multistep autonomy warrants it.

Technical boundaries:

- Foundry Agent Service stores `prompt agent`, `hosted agent`, and `external agent` as project-scoped data-plane records. Read `definition.kind` on a version or `versions.latest.definition.kind` on the parent record.
- This data-plane `definition.kind` is not an ARM resource type or ARM `kind`.

Classifications:

- **`prompt agent` — Foundry Agent Service.** Defined through model, instructions, and tools; Agent Service runs the managed runtime. Its data-plane definition uses `"kind": "prompt"`.
- **`hosted agent` — Foundry Agent Service.** Application code is supplied as a container image or source archive; Agent Service manages its compute and endpoint. Its data-plane definition uses `"kind": "hosted"`.
- **Control Plane `custom agent` — Foundry Control Plane.** New registrations are closed; deprecation is scheduled for May 7, 2027. For existing registrations, Azure API Management proxies client requests to the separately hosted runtime. The registration has no Agent Service `definition.kind`.
- **Agent Service `external agent` — Foundry Agent Service.** Registration for tracing and evaluation is generally available. Foundry stores only metadata and does not host, proxy, or invoke the runtime. The optional `otel_agent_id` defaults to the agent name. The data-plane definition uses `"kind": "external"`.
- **`AI Red Teaming Agent` — Foundry evaluation capability.** This Foundry-managed service generates adversarial test items and runs the evaluation workflow. It has no Agent Service `definition.kind`; its artifacts use project data-plane evaluation endpoints such as `/openai/evals`.
- **Application using Foundry APIs — not a Foundry classification.** Application code may call model inference or the Responses API without creating an Agent Service record. It therefore has no `definition.kind`.

These labels describe product integration and hosting. They do not by themselves establish agentic behavior.

References: [Agent Service `prompt agent` and `hosted agent`](https://learn.microsoft.com/azure/foundry/agents/overview), [Control Plane `custom agent`](https://learn.microsoft.com/azure/foundry/control-plane/register-custom-agent), [Agent Service `external agent`](https://learn.microsoft.com/azure/foundry/agents/how-to/register-external-agent), and [`AI Red Teaming Agent`](https://learn.microsoft.com/azure/foundry/concepts/ai-red-teaming-agent).

### Governance Terminology

Foundry uses *governance* for several different capabilities. It does not by itself mean runtime enforcement.

Writing and naming rules:

- Avoid the unqualified word *governance*. Name what is governed and whether the mechanism observes, audits, remediates, or blocks.
- Render exact names containing governance in backticks, such as `Agent Governance Toolkit`.
- Use bold for portal labels and navigation, such as **Data security and governance**.
- Use qualified general terms without backticks, such as data governance, identity governance, configuration governance, and cost governance.

Technical boundaries:

- Foundry has no generic governance ARM resource or project data-plane object. Name the actual resource, API, policy, or runtime boundary instead.
- [`Agent Governance Toolkit`](https://github.com/microsoft/agent-governance-toolkit) is separate open-source runtime software in public preview as of 2026-07-11; it is not part of Microsoft Foundry. It focuses on application/runtime policy enforcement, identity and trust, audit, sandboxing, and SRE—not the full scope of enterprise inventory, data, compliance, and security governance. It has no Azure ARM or Foundry data-plane representation and is not a managed Foundry service or roadmap commitment.

Terms:

- **Data security and governance.** A live Foundry portal label observed for the Microsoft Purview integration; portal labels are high-churn, and Learn may place the integration under **Security posture**. It is not a general Foundry governance layer.
- **Runtime enforcement.** Name the actual boundary, such as an API Management policy, configured guardrail, RBAC check, or application middleware.

Reference: [Foundry data security and compliance](https://learn.microsoft.com/azure/foundry/control-plane/how-to-manage-compliance-security).

### Key Distinctions

- **Microsoft Foundry** (this repository): Uses `Microsoft.CognitiveServices` ARM resource provider with `AIServices` kind. Focused on AI agents and cognitive services.
- **Azure AI Foundry**: Uses `Microsoft.MachineLearningServices` ARM resource provider with Hub/Project architecture (kind: `Hub` or `Project`).
- **Azure Machine Learning**: Uses `Microsoft.MachineLearningServices` ARM resource provider with kind: `Default`. Traditional ML workspace for model training and MLOps.
- Hubs, hub-based projects, and standard Azure Machine Learning workspaces share the ARM resource type `Microsoft.MachineLearningServices/workspaces` but differ in `kind`.
- **Foundry IQ / RAG**: Perceived as a Foundry feature (the portal **Knowledge** tab), but a knowledge base and its knowledge sources are **Azure AI Search data-plane objects** (`Microsoft.Search`), created via the AI Search REST API / SDK / portal — **not** ARM/Bicep and **not** the `CognitiveServices` provider. Foundry reaches them through a **connection**, the same architectural shape as connecting to Storage, Cosmos, or a third-party system. Agentic retrieval is GA in the AI Search `2026-04-01` REST API; the Foundry and Azure portal surfaces are preview. This repo treats Foundry IQ as the in-scope RAG path (not the plain `azure_ai_search` tool); [automated setup](docs/foundry-iq.md) is opt-in (`ENABLE_FOUNDRY_IQ=true`).
