---
title: "CI/CD and Linting"
wiki_page_id: "ci-cd-linting"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tools/makelign/README.md](tools/makelign/README.md)
- [tools/makelign/main.go](tools/makelign/main.go)
- [AGENTS.md](AGENTS.md)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [tools/makelign/validate_test.go](tools/makelign/validate_test.go)
- [mkdocs.yml](mkdocs.yml)
</details>

# CI/CD and Linting

The CI/CD and linting systems ensure code quality and consistency across the Terraform AWS Provider repository. Every Pull Request (PR) must build, pass all tests, and remain lint-free before merging. Continuous Integration (CI) serves as the primary gate for builds, linting, and security scans like semgrep.

Sources: [AGENTS.md:123-125](AGENTS.md#L123-L125), [tools/makelign/README.md:15-18](tools/makelign/README.md#L15-L18)

## Development Workflow and Verification

Verification is a required criterion for every PR. You must use specific Makefile targets to maintain code standards during development.

### Quick-Fix and Verification
The `make quick-fix PKG=<service>` command serves as the final pass for developers. It executes the following actions:
- Applies code formatting.
- Organizes imports.
- Runs linters.
- Applies semgrep fixes.
- Runs `copyright-fix`.
- Verifies the package builds successfully.

Sources: [AGENTS.md:139-142](AGENTS.md#L139-L142)

### Package Scoping
Because the provider is large, you should scope commands to the specific package you changed. CI performs the final provider-wide validation.

```mermaid
flowchart TD
    Start[Edit Code] --> Gen[make gen PKG=service]
    Gen --> Test[make test PKG=service]
    Test --> Fix[make quick-fix PKG=service]
    Fix --> PR[Raise Pull Request]
    PR --> CI[CI Provider-wide Gates]
```

The diagram shows the standard progression from local development to CI verification.

Sources: [AGENTS.md:135-144](AGENTS.md#L135-L144)

## Makefile Alignment with Makelign

`makelign` is a specialized tool that validates the alignment between the project `GNUmakefile` and its supporting documentation. It parses four specific sources to ensure developers document targets correctly.

### Sources Validated
| # | Component | Source File |
|---|---|---|
| 1 | Target Rules | `GNUmakefile` |
| 2 | Phony Declarations | `GNUmakefile` |
| 3 | Targets Table | `docs/makefile-cheat-sheet.md` |
| 4 | Target References | `docs/continuous-integration.md` |

Sources: [tools/makelign/README.md:10-15](tools/makelign/README.md#L10-L15), [tools/makelign/main.go:10-15](tools/makelign/main.go#L10-L15)

### Validation Rules
The tool categorizes findings into errors and warnings. Errors fail CI builds by default.

#### Hard Errors
- **phony-missing**: A target has a recipe but is not in the `.PHONY` list.
- **phony-ghost**: A name is in `.PHONY` but no rule defines it.
- **cheatsheet-ghost**: The cheat sheet documents a non-existent target.
- **ci-flag-mismatch**: The `## [CI]` prefix in the Makefile disagrees with the cheat sheet.

#### Warnings
Warnings nudge developers toward best practices and fail CI only if the `-strict` flag is used.
- **cheatsheet-missing**: A documented target is missing from the cheat sheet.
- **ci-doc-missing**: A CI target is not referenced in the CI documentation.
- **phony-order**: The `.PHONY` list is not alphabetized.

Sources: [tools/makelign/README.md:21-45](tools/makelign/README.md#L21-L45), [tools/makelign/validate_test.go:85-135](tools/makelign/validate_test.go#L85-L135)

### Makelign Architecture

```mermaid
flowchart TD
    A[Parse GNUmakefile] --> E[makelign Validator]
    B[Parse Cheat Sheet] --> E
    C[Parse CI Docs] --> E
    E --> F{Findings?}
    F -- Errors --> G[Exit Code 1]
    F -- Warnings --> H{Strict Mode?}
    H -- Yes --> G
    H -- No --> I[Exit Code 0]
```

The `makelign` tool parses multiple documentation and configuration files to find alignment discrepancies.

Sources: [tools/makelign/main.go:101-135](tools/makelign/main.go#L101-L135)

## Repository Automation and Labels

The infrastructure manages CI/CD workflows and PR triaging using GitHub labels. These labels categorize issues and PRs related to linting and testing.

### Relevant Workflow Labels
- **linter**: Pertains to changes or issues with various repository linters.
- **tests**: Indicates expanded test coverage or enhancements to test infrastructure.
- **regression**: Pertains to degraded workflows from internal enhancements or upstream patches.
- **size/XS to size/XXL**: Categorizes PR size via automation to assist reviewers.

Sources: [infrastructure/repository/labels-workflow.tf:87-142](infrastructure/repository/labels-workflow.tf#L87-L142)

## Testing Infrastructure

Testing is integrated into the CI pipeline via the Go standard library and the `terraform-plugin-testing` framework.

- **Unit Tests**: Executed via `make test PKG=<service>`.
- **Acceptance Tests**: Executed via `make testacc` or `make t`. These create real AWS resources and require explicit approval.
- **Golden File Testing**: `makelign` uses golden fixtures under `testdata/golden/` to prevent rule regression.

Sources: [AGENTS.md:83-85](AGENTS.md#L83-L85), [AGENTS.md:139-140](AGENTS.md#L139-L140), [tools/makelign/validate_test.go:11-30](tools/makelign/validate_test.go#L11-L30)

Linting and CI/CD processes ensure that the Terraform AWS Provider remains stable and well-documented. By utilizing tools like `makelign` and automated workflows like `quick-fix`, the project maintains high standards across a massive codebase.
