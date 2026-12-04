---
title: "AI Agent Personas"
wiki_page_id: "ai-personas"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [.agents/contributor.md](.agents/contributor.md)
- [.agents/maintainer.md](.agents/maintainer.md)
- [.agents/tcm.md](.agents/tcm.md)
- [internal/service/bedrockagentcore/harness.go](internal/service/bedrockagentcore/harness.go)
</details>

# AI Agent Personas

AI Agent Personas define specialized roles and responsibilities for artificial intelligence agents interacting with the Terraform AWS Provider repository. These personas guide AI behavior during code contribution, project maintenance, and community engagement tasks to ensure high-quality outcomes and adherence to project standards.

## Persona Registry

The project maintains a registry of available personas. Each persona represents a specific role with a unique perspective and set of responsibilities. If a user does not specify a persona, the system defaults to the `@contributor` role.

Sources: [AGENTS.md:24-34](AGENTS.md#L24-L34)

| Persona | Role Name | Primary Responsibility |
| :--- | :--- | :--- |
| `@contributor` | Contributor | Contributes code, bugfixes, enhancements, and documentation corrections. |
| `@maintainer` | Maintainer | Stewards project quality, reviews contributions, and maintains provider-level features. |
| `@tcm` | TCM | Triages issues and PRs, answers community questions, and suggests workarounds. |

Sources: [AGENTS.md:27-31](AGENTS.md#L27-L31)

## Architectural Relationship

Personas serve as the high-level interface for AI agents. They utilize modular "Skills" to perform specific technical tasks. Skills provide step-by-step instructions and enforcement of guardrails.

```mermaid
flowchart TD
    User[User Request] --> Selection{Persona Selection}
    Selection --> C["@contributor"]
    Selection --> M["@maintainer"]
    Selection --> T["@tcm"]
    
    subgraph Skills_Layer [Skills Registry]
        G[go-conventions]
        R[review-pr]
        CH[changelog]
        L[review-lifecycle]
    end
    
    C --> G
    C --> CH
    M --> R
    M --> L
    T --> CH
```

This diagram shows how personas act as roles that invoke specific skills based on the task requirements.
Sources: [AGENTS.md:33-35](AGENTS.md#L33-L35), [AGENTS.md:37-56](AGENTS.md#L37-L56)

## Persona Definitions

### Contributor Persona (`@contributor`)
The Contributor persona focuses on technical implementation. It follows Go conventions and project-specific idioms to add new resources or fix existing ones. It is responsible for ensuring that all PRs build successfully, pass all tests, and remain lint-free.

Key responsibilities:
*  Implementing new resources using the Terraform Plugin Framework.
*  Updating existing resources while maintaining the original framework (SDKv2 or Plugin Framework).
*  Applying the `go-conventions` skill before editing files in `internal/**`.
*  Providing clear and atomic commit messages.

Sources: [AGENTS.md:27](AGENTS.md#L27), [AGENTS.md:126-140](AGENTS.md#L126-L140), [AGENTS.md:154-156](AGENTS.md#L154-L156)

### Maintainer Persona (`@maintainer`)
The Maintainer persona acts as a steward of the project's internal and external quality. It possesses the authority to review and merge contributions and is responsible for architectural consistency.

Key responsibilities:
*  Reviewing Pull Requests for breaking changes.
*  Enforcing the dual-framework architecture requirements.
*  Maintaining provider-level features and new Terraform language constructs.
*  Ensuring documentation aligns with code changes using tools like `swissshepherd`.

Sources: [AGENTS.md:28](AGENTS.md#L28), [AGENTS.md:104-108](AGENTS.md#L104-L108), [AGENTS.md:180-181](AGENTS.md#L180-L181)

### TCM Persona (`@tcm`)
The TCM (Triage and Community Management) persona manages the project's front-line interactions. It bridge the gap between community reports and technical resolution.

Key responsibilities:
*  Initial triage of incoming GitHub issues and PRs.
*  Answering technical and process questions for community members.
*  Identifying and suggesting workarounds for reported bugs.

Sources: [AGENTS.md:29-31](AGENTS.md#L29-L31)

## Operational Constraints

AI agents operating under any persona must follow strict operational boundaries to maintain repository integrity.

1.  **Tab Indentation**: All Go source code must use tab characters (`\t`) for indentation.
2.  **Dual Framework**: Agents must identify if a resource uses **Terraform Plugin SDKv2** or **Terraform Plugin Framework** and use the matching framework for updates.
3.  **No Direct Changelog Edits**: Agents must never edit `CHANGELOG.md` directly; they must use `.changelog/<PR_NUMBER>.txt` entries.
4.  **Early Returns**: Code must use early returns on errors and avoid accumulating diagnostics after a fatal error.
5.  **AI Disclosure**: Any PR prepared with AI assistance must include `🤖🤖🤖` in the title and disclose the AI's role in the description.

Sources: [AGENTS.md:104-108](AGENTS.md#L104-L108), [AGENTS.md:144](AGENTS.md#L144), [AGENTS.md:151](AGENTS.md#L151), [AGENTS.md:167-170](AGENTS.md#L167-L170), [AGENTS.md:193](AGENTS.md#L193)

## Technical Implementation Context

While personas define the AI's behavior, the underlying implementation of features like the Bedrock Agent Harness demonstrates how these roles interact with complex AWS resources. For example, the `@contributor` role might implement the `harnessResource` struct, while the `@maintainer` role reviews the `Waiters` and `Finders` logic for consistency with project retry patterns.

```go
type harnessResource struct {
	framework.ResourceWithModel[harnessResourceModel]
	framework.WithTimeouts
	framework.WithImportByIdentity
}
```

Sources: [internal/service/bedrockagentcore/harness.go:94-98](internal/service/bedrockagentcore/harness.go#L94-L98)

### Summary
AI Agent Personas provide a structured framework for automating repository tasks. By separating roles into Contributor, Maintainer, and TCM, the project ensures that AI interactions are context-aware, follow project conventions, and maintain the high standards required for the Terraform AWS Provider.
