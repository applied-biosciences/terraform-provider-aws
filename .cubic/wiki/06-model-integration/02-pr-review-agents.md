---
title: "Automated Pull Request Review"
wiki_page_id: "pr-review-agents"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [tools/makelign/README.md](tools/makelign/README.md)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/codebuild/webhook_test.go](internal/service/codebuild/webhook_test.go)
- [mkdocs.yml](mkdocs.yml)
- [internal/service/codecommit/approval_rule_template_test.go](internal/service/codecommit/approval_rule_template_test.go)
</details>

# Automated Pull Request Review

Automated Pull Request Review in the Terraform AWS Provider project ensures code quality, consistency, and compliance with project standards before human intervention. The system uses a multi-layered approach involving AI coding agents, continuous integration (CI) linting tools, and repository workflow automation.

The review process validates Go code conventions, resource schema shapes, and lifecycle management patterns across two distinct Terraform plugin frameworks. It also automates administrative tasks such as PR sizing, triage labeling, and changelog management.

## AI Agent Architecture

The project employs specialized AI personas to perform technical reviews. These agents invoke specific "skills" based on the file paths modified in a Pull Request.

### Personas and Skills
Each persona has a defined perspective and set of responsibilities. Personas use the `review-pr` skill as a router to dispatch technical checks to leaf skills.

| Persona | Responsibility |
|---|---|
| `@contributor` | Makes code clarifications, bugfixes, and documentation updates. |
| `@maintainer` | Stewards internal and external quality; reviews all contributions. |
| `@tcm` | Triages incoming issues and PRs; suggests workarounds for bugs. |

Sources: [AGENTS.md:24-40](AGENTS.md#L24-L40), [AGENTS.md:46-75](AGENTS.md#L46-L75)

### Skill Routing Logic
The `review-pr` skill analyzes modified files and routes the review to specific modules. This ensures that a PR changing resource schemas receives a different evaluation than a PR updating documentation.

```mermaid
graph TD
    PR_Created[PR Created/Updated] --> Router[review-pr Skill]
    Router -->|internal/service/**/*.go| Schema[review-schema]
    Router -->|internal/service/**/*_test.go| Tests[review-tests]
    Router -->|internal/service/**/*_gen.go| Gen[review-generated]
    Router -->|website/docs/**/*.markdown| Docs[review-docs]
    Router -->|Go Logic| Lifecycle[review-lifecycle]
    Lifecycle --> Validation[Review CRUD & Errors]
```

Sentence explanation: The diagram shows how the `review-pr` skill routes specific file changes to specialized review skills for validation.
Sources: [AGENTS.md:46-75](AGENTS.md#L46-L75)

## Automated Validation Tools

The project uses custom internal tools to enforce documentation and build alignment. These tools run within the CI environment and block merging if violations occur.

### Makelign
`makelign` validates that the project's `GNUmakefile` matches the supporting documentation. It prevents silent shadowing of targets and ensures the "Makefile Cheat Sheet" remains accurate.

*  **Phony Detection**: Errors if a target has a recipe but is missing from the `.PHONY` list.
*  **Documentation Alignment**: Detects when documented targets do not exist in the Makefile.
*  **CI Synchronization**: Flags mismatches between the Makefile's `## [CI]` prefix and the documentation's CI columns.

Sources: [tools/makelign/README.md:8-30](tools/makelign/README.md#L8-L30)

### Makefile CI Error Codes
| Code | Severity | Description |
|---|---|---|
| `phony-missing` | ERROR | Recipe exists but target is not in .PHONY list. |
| `ci-flag-mismatch` | ERROR | Makefile CI prefix disagrees with documentation. |
| `cheatsheet-order` | WARNING | The cheat sheet table is not alphabetized. |

Sources: [tools/makelign/README.md:32-55](tools/makelign/README.md#L32-L55)

## Pull Request Labeling and Triage

Repository automation manages labels to categorize PRs by size and status. This allows maintainers to prioritize reviews efficiently.

### PR Sizing
Automation automatically assigns size labels based on the volume of changes.
*  **XS to XXL**: Labels range from `size/XS` for tiny changes to `size/XXL` for massive refactors.
*  **Workflow Management**: Labels like `needs-triage` identify PRs awaiting a maintainer response.

Sources: [infrastructure/repository/labels-workflow.tf:170-222](infrastructure/repository/labels-workflow.tf#L170-L222), [infrastructure/repository/labels-workflow.tf:128-131](infrastructure/repository/labels-workflow.tf#L128-L131)

### Workflow Status Labels
*  **waiting-response**: Indicates the maintainer is waiting for community or contributor feedback.
*  **breaking-change**: Highlights changes that introduce incompatible functionality, usually deferred to major releases.
*  **no-changelog-needed**: Signals that a PR does not require a `.changelog/` entry.

Sources: [infrastructure/repository/labels-workflow.tf:26-29](infrastructure/repository/labels-workflow.tf#L26-L29), [infrastructure/repository/labels-workflow.tf:144-147](infrastructure/repository/labels-workflow.tf#L144-L147), [infrastructure/repository/labels-workflow.tf:244-247](infrastructure/repository/labels-workflow.tf#L244-L247)

## Build Policies and Triggers

Review automation integrates with AWS CodeBuild to manage pull request build environments.

### CodeBuild Webhook Integration
The system configures webhooks to trigger builds on `PULL_REQUEST_UPDATED` events. Filters can exclude specific branch patterns, such as `refs/heads/master`, from triggering unnecessary builds.

```mermaid
sequenceDiagram
    participant GH as GitHub PR
    participant WH as CodeBuild Webhook
    participant CP as Build Policy
    GH->>WH: PR Updated
    WH->>CP: Check Approval Policy
    alt Requires Approval
        CP-->>WH: Build Paused
        Note over CP: Wait for Authorised Comment
    else No Approval Required
        CP-->>WH: Proceed
    end
    WH->>WH: Start Build
```

Sentence explanation: This sequence diagram illustrates the decision flow when a PR update triggers a CodeBuild webhook subject to build policies.
Sources: [internal/service/codebuild/webhook_test.go:136-155](internal/service/codebuild/webhook_test.go#L136-L155), [internal/service/codebuild/webhook_test.go:275-296](internal/service/codebuild/webhook_test.go#L275-L296)

### PR Build Policy Configuration
Project configuration allows for fine-grained control over build approvals.
*  **requires_comment_approval**: Can be set to `AllPullRequests` or `ForkPullRequests`.
*  **approver_roles**: Restricts build triggers to specific GitHub roles such as `ADMIN`, `MAINTAINER`, or `WRITE`.

Sources: [internal/service/codebuild/webhook_test.go:343-355](internal/service/codebuild/webhook_test.go#L343-L355)

## Acceptance Testing Requirements

The project enforces a "verification hard exit" for all PRs. A review is not complete until verification is successful.

### Mandatory Verification Steps
1.  **Build and Lint**: Every PR must build without errors and be lint-free.
2.  **Acceptance Tests**: Run with `make testacc` to create real AWS resources for functional validation.
3.  **Swiss Shepherd**: Validate that changes align with end-user documentation using `make swissshepherd`.
4.  **Quick-Fix**: The final pass applies formatting (`make fmt`), imports, and semgrep fixes.

Sources: [AGENTS.md:143-154](AGENTS.md#L143-L154), [AGENTS.md:180-210](AGENTS.md#L180-L210)

### Acceptance Test Sequence

```mermaid
flowchart TD
    Start[PR Submission] --> Gen[make gen PKG=service]
    Gen --> Test[make test PKG=service]
    Test --> TestAcc[make testacc PKG=service]
    TestAcc --> QuickFix[make quick-fix PKG=service]
    QuickFix --> shepherd[make swissshepherd]
    shepherd --> Exit[Verification Complete]
```

Sentence explanation: This flowchart details the sequence of CLI commands required to verify a PR within the repository workflow.
Sources: [AGENTS.md:180-210](AGENTS.md#L180-L210)

## Summary

Automated Pull Request Review leverages AI personas to perform logic and schema validation, while custom tools like `makelign` ensure documentation and build configuration consistency. Repository-level automation manages PR triage via size and status labels, and CodeBuild policies gate build execution based on role-based approvals. These systems collectively enforce a high standard of quality before human maintainers approve and merge contributions.
