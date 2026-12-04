# applied-biosciences/terraform-provider-aws Wiki

> This directory is machine-managed by cubic. Edit wiki content through [cubic wiki settings](https://www.cubic.dev/wiki/applied-biosciences/terraform-provider-aws) and custom instructions.

Wiki version: 1
Source commit: eaaaff075aefe4454b500bacb017abae1655460f
Source branch: main
Generated: 2026-12-04T05:54:59.971Z

## Contents

### Overview

- [Provider Overview](01-overview/01-provider-overview.md)
- [Developer Setup & Workflow](01-overview/02-developer-workflow.md)

### System Architecture

- [Provider Muxing Architecture](02-system-architecture/01-muxing-architecture.md)
- [Plugin Framework Integration](02-system-architecture/02-plugin-framework.md)
- [Plugin SDKv2 Integration](02-system-architecture/03-plugin-sdkv2.md)

### Core Features

- [Resource Identity Management](03-core-features/01-resource-identity.md)
- [Error Handling with SmartErr](03-core-features/02-smarterr.md)
- [Resource Tagging Engine](03-core-features/03-tagging-engine.md)
- [AutoFlex Data Conversion](03-core-features/04-autoflex.md)

### Data Management & Flow

- [AWS API Connection Management](04-data-management/01-aws-connections.md)
- [State Change Waiters & Retries](04-data-management/02-waiters-retries.md)
- [Terraform State Migration](04-data-management/03-state-migration.md)

### Provider Components

- [Service Package Structure](05-backend-systems/01-service-package.md)
- [Data Source Implementation](05-backend-systems/02-data-source-impl.md)
- [List Resource Implementation](05-backend-systems/03-list-resource-impl.md)

### Model Integration & AI Agents

- [AI Agent Personas](06-model-integration/01-ai-personas.md)
- [Automated Pull Request Review](06-model-integration/02-pr-review-agents.md)
- [Documentation Generation & Fixes](06-model-integration/03-doc-generation.md)

### Deployment & Infrastructure

- [Building and Releasing](07-deployment/01-build-release.md)
- [CI/CD and Linting](07-deployment/02-ci-cd-linting.md)

### Extensibility & Customization

- [Code Generation Utilities](08-extensibility/01-code-gen.md)
- [Custom Plan Modifiers](08-extensibility/02-plan-modifiers.md)
- [Custom Validators](08-extensibility/03-custom-validators.md)

### Testing Strategies

- [Acceptance Testing Framework](09-testing/01-acctest-framework.md)
- [Resource Sweepers](09-testing/02-sweepers.md)
- [State & Query Checking](09-testing/03-state-query-check.md)
