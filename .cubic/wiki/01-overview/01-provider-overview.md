---
title: "Provider Overview"
wiki_page_id: "provider-overview"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [mkdocs.yml](mkdocs.yml)
- [internal/service/iam/README.md](internal/service/iam/README.md)
- [internal/service/lambda/README.md](internal/service/lambda/README.md)
</details>

# Provider Overview

The Terraform AWS Provider enables Terraform to manage AWS resources by mapping AWS API actions to Terraform resources, data sources, and ephemeral resources. It is written in Go and utilizes the AWS SDK for Go v2 to interact with Amazon Web Services. The provider follows a dual-framework architecture, integrating both the legacy Terraform Plugin SDKv2 and the newer Terraform Plugin Framework.

Sources: [AGENTS.md:9-12](AGENTS.md#L9-L12), [README.md:16-18](README.md#L16-L18)

## System Architecture

The provider operates as a binary that communicates with Terraform CLI via a multiplexed (muxed) interface. This architecture allows the provider to support resources built on different versions of the Terraform Plugin SDK simultaneously. The core logic resides in the `internal/` directory, which contains shared utilities, service-specific implementations, and provider configuration logic.

### Framework Integration
The provider employs two distinct frameworks for resource management:
*  **Terraform Plugin SDKv2**: Used for older, existing resources. It relies on `schema.Resource` and the `*schema.ResourceData` object for state management.
*  **Terraform Plugin Framework**: Used for all new resources. It leverages modern Go features, plan modifiers, and the AutoFlex system for data flattening and expansion.

Sources: [AGENTS.md:90-100](AGENTS.md#L90-L100), [AGENTS.md:112-117](AGENTS.md#L112-L117)

### Component Relationship
The following diagram illustrates the relationship between Terraform CLI, the provider's internal frameworks, and the AWS SDK.

```mermaid
flowchart TD
    TF_CLI[Terraform CLI] --> MUX[Muxed Provider]
    MUX --> SDKv2[Plugin SDKv2]
    MUX --> Framework[Plugin Framework]
    SDKv2 --> AWS_SDK[AWS SDK for Go v2]
    Framework --> AWS_SDK
    AWS_SDK --> AWS_API[AWS Cloud APIs]
```

The provider uses a multiplexer to route requests to the appropriate framework based on the resource definition. 
Sources: [AGENTS.md:92-94](AGENTS.md#L92-L94)

## Project Structure

The codebase is organized to separate provider-wide logic from individual AWS service implementations.

### Directory Layout
| Path | Description |
| :--- | :--- |
| `internal/conns/` | Manages provider-level global state and AWS configurations. |
| `internal/provider/` | Contains initialization logic for both SDKv2 and Plugin Framework. |
| `internal/service/` | Houses per-service resource implementations (e.g., IAM, Lambda). |
| `internal/framework/` | Provides utilities for the Plugin Framework, including AutoFlex and custom validators. |
| `internal/retry/` | Implements operation retry functionality and state waiters. |

Sources: [AGENTS.md:104-142](AGENTS.md#L104-L142)

### Service Implementation
Each AWS service (e.g., `iam`, `lambda`, `mwaa`) is isolated within its own package under `internal/service/`. This modularity allows developers to focus on specific AWS APIs without impacting the entire provider.

```mermaid
flowchart TD
    subgraph Service_Package [internal/service/service_name/]
        Resource[resource.go]
        Test[resource_test.go]
        Gen[generate.go]
        Sweep[sweep.go]
    end
    Resource --> AWS_SDK
```

A standard service package includes resource definitions, acceptance tests, code generation instructions, and resource sweepers.
Sources: [AGENTS.md:154-160](AGENTS.md#L154-L160), [internal/service/iam/README.md](internal/service/iam/README.md), [internal/service/lambda/README.md](internal/service/lambda/README.md)

## Development Workflow

The provider utilizes a Go-based build system managed via a GNU Makefile. Development requires Go 1.26 or higher.

### Core Commands
*  **Testing**: Use `make test PKG=<service>` for unit tests and `make testacc PKG=<service>` for acceptance tests.
*  **Generation**: Use `make gen PKG=<service>` to update generated code after changing service annotations.
*  **Verification**: `make quick-fix PKG=<service>` performs linting, formatting, and static analysis.

Sources: [AGENTS.md:188-216](AGENTS.md#L188-L216)

### Resource Implementation Pattern
New resources follow a standard lifecycle using the Plugin Framework. The implementation typically involves reading the model from the Terraform state, calling the AWS SDK, and updating the state based on the API response.

```go
func (r *thingResource) Read(ctx context.Context, req resource.ReadRequest, resp *resource.ReadResponse) {
    // 1. Read model from state
    // 2. Call AWS API
    // 3. Handle NotFound -> remove from state
    // 4. AutoFlex response into model
    // 5. Write model to state
}
```

Sources: [AGENTS.md:168-176](AGENTS.md#L168-L176)

## Summary

The Terraform AWS Provider serves as the bridge between HashiCorp Terraform and Amazon Web Services. By utilizing a dual-framework approach and a highly modularized service structure, it maintains compatibility with legacy resources while providing a modern development path for new AWS features. The project relies on the AWS SDK for Go v2 and extensive automated testing to ensure resource consistency across the vast AWS ecosystem.

Sources: [README.md:16-18](README.md#L16-L18), [AGENTS.md:9-12](AGENTS.md#L9-L12)
