---
title: "Developer Setup & Workflow"
wiki_page_id: "developer-workflow"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [mkdocs.yml](mkdocs.yml)
- [tools/makelign/README.md](tools/makelign/README.md)
- [README.md](README.md)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [skaff/list/list.go](skaff/list/list.go)
</details>

# Developer Setup & Workflow

The Developer Setup & Workflow defines the procedures, tools, and standards required to contribute to the Go-based Terraform AWS Provider. This workflow ensures that changes—including bug fixes, resource enhancements, and new service implementations—meet the project's quality, linting, and architectural requirements before being merged into the codebase.

The environment relies on Go 1.26+, the AWS SDK for Go v2, and a dual-framework architecture that supports both the Terraform Plugin SDKv2 and the newer Terraform Plugin Framework. Documentation and reference materials are managed through MkDocs, providing a structured contributor guide for tasks such as adding new resources or regions.
Sources: [AGENTS.md:10-15](AGENTS.md#L10-L15), [AGENTS.md:65-72](AGENTS.md#L65-L72), [mkdocs.yml:12-25](mkdocs.yml#L12-L25)

## Development Environment & Stack

The provider uses a specific technical stack and build system to manage its large codebase. Developers interact with the project primarily through `GNUmakefile` targets.

### Technical Stack
| Component | Implementation |
|---|---|
| Language | Go 1.26+ |
| SDK | AWS SDK for Go v2 |
| Frameworks | Terraform Plugin Framework & Plugin SDKv2 (Muxed) |
| Build System | GNU Make |
| Testing | Go `testing` + `terraform-plugin-testing` |

Sources: [AGENTS.md:65-72](AGENTS.md#L65-L72)

### Workflow Architecture
The following diagram illustrates the high-level relationship between the local development environment, the provider's dual-framework architecture, and the AWS API.

```mermaid
graph TD
    User[Developer] --> Make[GNUmakefile]
    Make --> Gen[Code Generators]
    Make --> Test[Acceptance Tests]
    Gen --> Internal[internal/service/]
    Internal --> SDKv2[Plugin SDKv2]
    Internal --> FW[Plugin Framework]
    SDKv2 --> AWS[AWS API]
    FW --> AWS
```

The provider uses a "muxed" approach, allowing older resources to remain on SDKv2 while new resources utilize the Plugin Framework.
Sources: [AGENTS.md:75-81](AGENTS.md#L75-L81)

## Core Development Procedures

### Scoped Workflow
Because the provider is large, developers must scope commands to the specific package being changed using the `PKG` variable. This prevents unnecessary provider-wide builds or linting passes during iterative development.
Sources: [AGENTS.md:120-125](AGENTS.md#L120-L125)

1. **Regenerate Code**: Run `make gen PKG=<service>` after modifying service-specific annotations or `generate.go` files.
2. **Execute Unit Tests**: Use `make test PKG=<service>` to run localized tests. You can filter specific tests using the `T=<pattern>` flag.
3. **Final Verification**: Run `make quick-fix PKG=<service>` before submitting a Pull Request. This command applies formatting (`fmt`), imports, linting, and semgrep fixes. It also performs a build check.
4. **Documentation Check**: Run `make swissshepherd` to ensure that website documentation aligns with the code implementation.

Sources: [AGENTS.md:130-142](AGENTS.md#L130-L142)

### Resource Implementation Patterns
The repository strictly enforces framework-specific patterns based on the resource type:
*  **Existing Resources**: Use the framework already present in the file (SDKv2 or Framework).
*  **New Resources**: Implement using the Terraform Plugin Framework.

```mermaid
flowchart TD
    Start[Modify/Create Resource] --> Type{New Resource?}
    Type -- Yes --> FW[Use Plugin Framework]
    Type -- No --> Check[Check Existing Framework]
    Check --> SDK[SDKv2: schema.Resource]
    Check --> FW2[Framework: resource.Resource]
    FW --> AutoFlex[Utilize AutoFlex]
    FW2 --> AutoFlex
```

Sources: [AGENTS.md:75-81](AGENTS.md#L75-L81), [AGENTS.md:95-110](AGENTS.md#L95-L110)

## Tooling and Automation

### Scaffolding with `skaff`
The `skaff` tool automates the creation of new list resources, generating the necessary Go files, test files, and website documentation templates. It supports both Framework and SDKv2 implementations.
Sources: [skaff/list/list.go:68-80](skaff/list/list.go#L68-L80)

The `Create` function in `skaff/list/list.go` performs the following actions:
*  Validates capitalization of resource names.
*  Converts names to snake_case for provider resource naming.
*  Lookups service metadata (e.g., HumanFriendly name, SDK package).
*  Writes templates for the resource implementation, basic tests, and Markdown documentation.

Sources: [skaff/list/list.go:85-115](skaff/list/list.go#L85-L115)

### Makefile Alignment with `makelign`
The `makelign` tool validates that the `GNUmakefile` remains in alignment with project documentation. This ensures that the `makefile-cheat-sheet.md` and `continuous-integration.md` accurately reflect available targets.
Sources: [tools/makelign/README.md:5-15](tools/makelign/README.md#L5-L15)

| Finding Code | Severity | Description |
|---|---|---|
| `phony-missing` | ERROR | Target has a recipe but is missing from `.PHONY`. |
| `cheatsheet-ghost` | ERROR | Cheat sheet documents a non-existent target. |
| `ci-flag-mismatch` | ERROR | `## [CI]` prefix disagrees with the cheat sheet CI column. |
| `phony-order` | WARN | `.PHONY` list is not alphabetized. |

Sources: [tools/makelign/README.md:20-40](tools/makelign/README.md#L20-L40)

## Pull Request Requirements

The project uses a structured labeling system and AI personas to manage the PR lifecycle.

### Persona-Based Contributions
Developers may interact with specialized AI personas defined in the `Agent Registry`:
*  **@contributor**: Handles bug fixes, enhancements, and documentation corrections.
*  **@maintainer**: Reviews contributions and maintains provider-level features.
*  **@tcm**: Triages issues and PRs, engaging with the community.

Sources: [AGENTS.md:20-35](AGENTS.md#L20-L35)

### PR Check-list
*  **Atomicity**: Each commit must be small, atomic, and single-purpose.
*  **Changelog**: Every new feature or bug fix requires a `.changelog/<PR_NUMBER>.txt` entry.
*  **Documentation**: New resources must include documentation in `website/docs/`.
*  **Labeling**: PRs are categorized by size (e.g., `size/S`, `size/M`) and functional area (e.g., `autoflex`, `resource-import`) via GitHub labels.

Sources: [AGENTS.md:144-150](AGENTS.md#L144-L150), [infrastructure/repository/labels-workflow.tf:10-250](infrastructure/repository/labels-workflow.tf#L10-L250)

## Summary

The Developer Setup & Workflow for the Terraform AWS Provider centers on a scoped, Makefile-driven approach to manage a massive codebase across dual frameworks. By utilizing specialized tooling like `skaff` for scaffolding and `makelign` for build system integrity, the project maintains high standards for both code and documentation. Success in this workflow requires adherence to Go 1.26+ idioms, strict framework separation, and mandatory verification steps via `make quick-fix` before submission.
