---
title: "Documentation Generation & Fixes"
wiki_page_id: "doc-generation"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [mkdocs.yml](mkdocs.yml)
- [tools/makelign/README.md](tools/makelign/README.md)
- [skaff/list/list.go](skaff/list/list.go)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
</details>

# Documentation Generation & Fixes

Documentation Generation & Fixes refers to the automated and manual processes used to maintain end-user documentation, contributor guides, and internal alignment within the Terraform AWS Provider repository. The system ensures that website documentation, Makefile targets, and code implementation remain synchronized.

The project uses specialized tools like `swissshepherd` for documentation verification and `makelign` for validating alignment between the `GNUmakefile` and its supporting guides. These tools prevent "documentation drift" where manual updates to code or configuration are not reflected in the user-facing docs.

## Documentation Structure and Personas

Documentation responsibilities are divided among specialized AI personas and manual contributor workflows.

### Documentation Personas
| Persona | Responsibility |
|---|---|
| **@contributor** | Makes clarifications and corrections to existing documentation. |
| **@maintainer** | Steward of internal and external quality; reviews all documentation contributions. |
| **@tcm** | Triages issues and PRs, providing technical and process answers to the community. |

Sources: [AGENTS.md:14-22](AGENTS.md#L14-L22)

### Navigation and Site Configuration
The contributor guide is built using MkDocs, with configuration defined in `mkdocs.yml`. It organizes content into major categories:
- **Contribute**: Guides for adding new services, resources, data sources, and documentation changes.
- **Developer Reference**: Deep dives into provider design, error handling, and naming standards.
- **Submit an Issue**: Lifecycle and reporting guidelines.

Sources: [mkdocs.yml:14-64](mkdocs.yml#L14-L64)

## Automated Documentation Generation

The project utilizes code generation tools to scaffold new documentation for resources and data sources, ensuring consistency in format and naming.

### Skaff Documentation Generation
The `skaff` tool automates the creation of Markdown documentation for new list resources. It uses Go templates to generate standard headers and structure based on service metadata.

```mermaid
flowchart TD
    A[Skaff Command] --> B{Service Lookup}
    B --> C[Fetch Service Metadata]
    C --> D[Populate TemplateData]
    D --> E[Execute websitedoc.gtpl]
    E --> F[Write website/docs/list-resources/...]
```

The diagram shows the logic flow for generating website documentation using the `skaff` tool.

Sources: [skaff/list/list.go:103-108](skaff/list/list.go#L103-L108)

### File Naming Conventions
Documentation files must follow strict naming patterns to be recognized by the provider's website build process:
- **Resources**: `website/docs/r/{service}_{thing}.html.markdown`
- **Data Sources**: `website/docs/d/{service}_{thing}.html.markdown`

Sources: [AGENTS.md:118-121](AGENTS.md#L118-L121)

## Makefile Alignment (makelign)

`makelign` is a specialized validation tool that ensures the `GNUmakefile` stays in alignment with its supporting documentation. It prevents the cheat sheet and CI documentation from becoming outdated when Makefile targets change.

### Validation Rules
`makelign` applies specific rules to maintain documentation integrity:

| Code | Severity | Meaning |
|---|---|---|
| `cheatsheet-ghost` | ERROR | The cheat sheet documents a target that does not exist in `GNUmakefile`. |
| `cheatsheet-missing`| WARN | A target with a `## description` comment is missing from the cheat sheet. |
| `ci-doc-missing` | WARN | A `## [CI]` target is not referenced in `continuous-integration.md`. |
| `ci-flag-mismatch` | ERROR | Disagreement between `## [CI]` prefix and the cheat sheet's `CI?` column. |

Sources: [tools/makelign/README.md:18-40](tools/makelign/README.md#L18-L40)

### Execution Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Make as GNUmakefile
    participant ML as makelign
    participant Docs as docs/makefile-cheat-sheet.md
    Dev->>Make: make makefile-lint
    Make->>ML: Run tool
    ML->>Make: Parse target rules
    ML->>Docs: Parse targets table
    ML-->>Dev: Print findings (ERROR/WARN)
```

The sequence diagram illustrates the validation process where `makelign` compares the actual Makefile targets against the documented cheat sheet.

Sources: [tools/makelign/README.md:46-52](tools/makelign/README.md#L46-L52)

## Documentation Fixes and Verification

The repository provides specific commands and skills for identifying and fixing documentation issues.

### Verification Workflow
1. **Initial Refresh**: Run `make swissshepherd-refresh` at the start of a session to update local documentation data.
2. **Verification**: Run `make swissshepherd` to verify that code changes align with current documentation.
3. **Fixing**: Use the `fixdocs` skill to resolve end-user documentation issues automatically.

Sources: [AGENTS.md:32](AGENTS.md#L32), [AGENTS.md:162-164](AGENTS.md#L162-L164)

### Workflow Labels
The project uses GitHub labels to track the status of documentation-related issues and PRs:
- **`documentation`**: Introduces or discusses updates to documentation.
- **`repository`**: Includes developer docs and changelog modifications.
- **`no-changelog-needed`**: Indicates a changelog entry is not necessary for the documentation change.

Sources: [infrastructure/repository/labels-workflow.tf:51-54](infrastructure/repository/labels-workflow.tf#L51-L54), [infrastructure/repository/labels-workflow.tf:143-146](infrastructure/repository/labels-workflow.tf#L143-L146), [infrastructure/repository/labels-workflow.tf:167-170](infrastructure/repository/labels-workflow.tf#L167-L170)

## Summary
Documentation Generation & Fixes in the Terraform AWS Provider repository is a multi-layered system combining Go-based scaffolding (`skaff`), alignment validation (`makelign`), and specialized AI skills. This architecture ensures that as the provider expands across hundreds of AWS services, the documentation remains technically accurate, properly formatted, and synchronized with the underlying automation scripts.
