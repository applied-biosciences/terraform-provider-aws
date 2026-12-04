---
title: "Building and Releasing"
wiki_page_id: "build-release"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [tools/makelign/README.md](tools/makelign/README.md)
- [mkdocs.yml](mkdocs.yml)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/wellarchitected/generate.go](internal/service/wellarchitected/generate.go)
- [skaff/list/list.go](skaff/list/list.go)
- [internal/generate/tagstests/main.go](internal/generate/tagstests/main.go)
</details>

# Building and Releasing

The Building and Releasing system manages the lifecycle of the Terraform AWS Provider, encompassing code generation, validation, compilation, and documentation deployment. The system relies on Go 1.26+, the AWS SDK for Go v2, and a build architecture centered around GNU Make to orchestrate complex generation and testing workflows across thousands of AWS resources.

Development follows a structured workflow where code is generated from metadata, verified through automated linters, and triaged using a specialized GitHub labeling system. Maintainers utilize automated tools to ensure the `GNUmakefile` remains aligned with documentation and CI requirements.

## Build Architecture and Tooling

The provider uses a dual-framework architecture, supporting both the legacy Terraform Plugin SDKv2 and the modern Terraform Plugin Framework. The build process integrates these through a muxed provider approach.

### Primary Build Components

| Component | Description |
| :--- | :--- |
| **GNU Make** | Orchestrates build, test, and generation commands via `GNUmakefile`. |
| **Go Code Generators** | Located in `internal/generate/`, these produce boilerplate for tags, service packages, and identity tests. |
| **makelign** | Validates alignment between `GNUmakefile`, the Makefile cheat sheet, and CI documentation. |
| **skaff** | Provides scaffolding tools for generating new resources, data sources, and list resources. |

Sources: [AGENTS.md:65-75](AGENTS.md#L65-L75), [tools/makelign/README.md:6-12](tools/makelign/README.md#L6-L12), [skaff/list/list.go:68-80](skaff/list/list.go#L68-L80)

### Build Orchestration Flow

The following diagram illustrates the relationship between source metadata, code generation, and the final binary build.

```mermaid
flowchart TD
    Metadata[Service Metadata] -->|make gen| Generators[Code Generators]
    Generators -->|internal/generate/| GeneratedCode[Generated Go Files]
    ManualCode[Manual Implementations] -->|internal/service/| BuildProcess
    GeneratedCode --> BuildProcess[GNU Make Build]
    BuildProcess --> Binary[AWS Provider Binary]
    BuildProcess --> Docs[MKDocs Documentation]
    
    subgraph Validation
        Binary --> Linter[make quick-fix]
        Docs --> SwissShepherd[make swissshepherd]
    end
```

The diagram shows how metadata drives the generation of Go files, which are then combined with manual code to create the provider binary and documentation, followed by validation steps. 
Sources: [AGENTS.md:144-158](AGENTS.md#L144-L158), [internal/service/wellarchitected/generate.go:6-8](internal/service/wellarchitected/generate.go#L6-L8)

## Code Generation Workflow

Code generation is a prerequisite for building the provider. It automates the creation of resource schemas, tagging logic, and acceptance test structures.

### Service-Level Generation
Each service directory contains a `generate.go` file with directives. Running `make gen PKG=<service>` triggers the following:
1.  **Tagging Logic**: Generates `_tags_gen.go` for resource tagging support.
2.  **Service Package**: Generates boilerplate for service initialization.
3.  **Identity Tests**: Produces standard tests for resource identification.

Sources: [internal/service/wellarchitected/generate.go:6-8](internal/service/wellarchitected/generate.go#L6-L8), [internal/generate/tagstests/main.go:81-105](internal/generate/tagstests/main.go#L81-L105)

### Scaffolding (skaff)
The `skaff` tool automates the creation of new provider components. For list resources, it executes templates to create:
1.  The resource implementation (`_list.go`).
2.  The acceptance test file (`_list_test.go`).
3.  Documentation templates in the `website/docs/list-resources/` directory.

Sources: [skaff/list/list.go:107-130](skaff/list/list.go#L107-L130)

## Quality Assurance and Alignment

Before a release, the codebase must pass strict validation checks to ensure that the build system and documentation are synchronized.

### Makefile Validation (makelign)
The `makelign` tool performs automated checks on the `GNUmakefile` to prevent technical debt.

| Error Code | Validation Rule |
| :--- | :--- |
| `phony-missing` | Ensures every target with a recipe is listed in `.PHONY`. |
| `cheatsheet-ghost` | Catches documented targets that do not exist in the Makefile. |
| `ci-flag-mismatch` | Validates that CI prefixes in the Makefile match the CI cheat sheet. |
| `phony-order` | Warns if the `.PHONY` list is not alphabetized. |

Sources: [tools/makelign/README.md:17-45](tools/makelign/README.md#L17-L45)

### Verification Sequence
The "quick-fix" target serves as the final verification pass. It applies:
1.  Code formatting and import optimization.
2.  Linting and Semgrep security scans.
3.  Copyright header corrections.
4.  Build verification.

Sources: [AGENTS.md:155-158](AGENTS.md#L155-L158)

## Release Management and Triage

The project uses a comprehensive GitHub labeling system to manage the release pipeline and prioritize technical debt versus new features.

```mermaid
graph TD
    PR[Pull Request] --> Triage{TCM Persona}
    Triage -->|Bug| BugL[bug label]
    Triage -->|New Feature| FeatureL[new-resource label]
    Triage -->|Breaking| BreakingL[breaking-change label]
    
    BugL --> Release[Next Minor Release]
    FeatureL --> Release
    BreakingL --> MajorRelease[Next Major Release]
    
    subgraph Automation
        PR --> Size[size/XS to size/XXL]
        PR --> Stale[stale label]
    end
```

This diagram depicts the triage process where the TCM (Triage/Community Manager) persona applies labels that determine the release target, while automated systems manage PR sizing and inactivity.
Sources: [infrastructure/repository/labels-workflow.tf:14-110](infrastructure/repository/labels-workflow.tf#L14-L110), [AGENTS.md:23-28](AGENTS.md#L23-L28)

### Label Categorization
Labels are defined in HCL and synchronized to the repository to drive the release workflow.
*  **Release Impact**: `breaking-change`, `regression`, `bug`, `enhancement`.
*  **Development Phase**: `needs-triage`, `waiting-response`, `prioritized`.
*  **Automated Sizing**: Labels from `size/XS` to `size/XXL` categorize PRs based on the number of lines changed.

Sources: [infrastructure/repository/labels-workflow.tf:144-180](infrastructure/repository/labels-workflow.tf#L144-L180)

## Documentation Deployment

Documentation is built using MkDocs with the Material theme. The structure is defined in `mkdocs.yml`, organizing content into:
1.  **Contribute Guides**: Instructions for adding new services, resources, or regions.
2.  **Developer Reference**: Deep dives into error handling, retries, and provider design.
3.  **CI/CD Reference**: Information on GitHub Actions caching and Makefile usage.

The build process includes `swissshepherd` to verify that documentation examples remain aligned with the actual provider code.
Sources: [mkdocs.yml:13-75](mkdocs.yml#L13-L75), [AGENTS.md:160-161](AGENTS.md#L160-L161)

The Building and Releasing system ensures the Terraform AWS Provider remains stable and well-documented despite its massive scale. By using code generation for consistency and automated alignment tools like `makelign`, the project maintains a high bar for quality across both legacy and modern implementation frameworks.
