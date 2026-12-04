---
title: "Provider Muxing Architecture"
wiki_page_id: "muxing-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
- [mkdocs.yml](mkdocs.yml)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/appmesh/README.md](internal/service/appmesh/README.md)
</details>

# Provider Muxing Architecture

The Provider Muxing Architecture allows the Terraform AWS Provider to operate using two distinct underlying frameworks simultaneously. It integrates the legacy Terraform Plugin SDKv2 with the modern Terraform Plugin Framework. This "muxed" state enables the provider to maintain older resources while developing new features with updated capabilities.

Muxing ensures that Terraform CLI interacts with a single provider binary, even though the internal logic routes requests to different framework implementations based on the resource type. This approach supports a gradual migration path for the large volume of resources in the AWS provider.

Sources: [AGENTS.md:61-63](AGENTS.md#L61-L63), [mkdocs.yml:68-69](mkdocs.yml#L68-L69)

## Dual Framework Integration

The architecture handles two separate categories of resources within the `internal/service/` directory. Developers must match the framework of the resource they are modifying or use the Plugin Framework for all new resource creation.

### Framework Specifications

| Framework | Implementation Target | Key Interfaces/Utilities |
| :--- | :--- | :--- |
| **SDKv2** | Legacy/Existing Resources | `schema.Resource`, `d.Set()`, `d.Get()` |
| **Plugin Framework** | New Resources | `resource.Resource`, Plan Modifiers, AutoFlex |

Sources: [AGENTS.md:89-94](AGENTS.md#L89-L94), [AGENTS.md:143-150](AGENTS.md#L143-L150)

### Request Routing Logic

When a user executes a Terraform command, the muxed provider determines which framework handles the resource request.

```mermaid
flowchart TD
    A[Terraform CLI] --> B[Muxed Provider Entrypoint]
    B --> C{Resource Type?}
    C -- SDKv2 Resource --> D[SDKv2 Logic]
    C -- Framework Resource --> E[Plugin Framework Logic]
    D --> F[AWS SDK for Go v2]
    E --> G[AWS SDK for Go v2]
```

The diagram shows how the provider acts as a router between the two frameworks before calling the AWS SDK.
Sources: [AGENTS.md:61-63](AGENTS.md#L61-L63), [AGENTS.md:89-94](AGENTS.md#L89-L94)

## Core Components

### Internal Utilities and Packages
The architecture relies on shared packages located in `internal/` to bridge the gap between frameworks and maintain consistency.

*  **`internal/conns/`**: Manages provider-level global state and AWS service connections for both frameworks.
*  **`internal/provider/`**: Handles provider initialization, configuration, and framework-specific interceptors.
*  **`internal/framework/`**: Contains Plugin Framework-specific utilities, including AutoFlex for automated data flattening and expansion.
*  **`internal/sdkv2/`**: Contains legacy SDKv2 utilities.

Sources: [AGENTS.md:104-135](AGENTS.md#L104-L135)

### Code Generation
Code generators in `internal/generate/` facilitate the creation of boilerplate code for both frameworks. Generators process annotations in service packages to produce `_gen.go` files, ensuring that resource identities and schemas adhere to provider standards regardless of the underlying framework.

Sources: [AGENTS.md:117](AGENTS.md#L117), [AGENTS.md:213-214](AGENTS.md#L213-L214)

## Service-Level Structure

Each AWS service (e.g., AppMesh, MQ, SQS) resides in its own package under `internal/service/`. These packages can contain a mix of SDKv2 and Plugin Framework resources, though individual files usually focus on one resource type.

```mermaid
classDiagram
    class ServicePackage {
        +generate.go
        +exports.go
        +sweep.go
    }
    class SDKv2Resource {
        +schema.Resource
        +Create()
        +Read()
    }
    class FrameworkResource {
        +resource.Resource
        +Schema()
        +Read()
    }
    ServicePackage --> SDKv2Resource : contains
    ServicePackage --> FrameworkResource : contains
```

The class diagram illustrates the logical grouping of different framework implementations within a single service package.
Sources: [AGENTS.md:124-130](AGENTS.md#L124-L130), [internal/service/appmesh/README.md](internal/service/appmesh/README.md)

## Implementation Workflow

The muxing architecture imposes specific requirements on contributors to ensure stability across frameworks:

1.  **Framework Identification**: Identify if a resource uses `schema.Resource` (SDKv2) or `resource.Resource` (Framework).
2.  **Resource Identity**: Add resource identity support as defined in `internal/generate/`.
3.  **Validation**: Use framework-specific diagnostic utilities (`internal/errs/fwdiag` or `internal/errs/sdkdiag`) to return errors to the user.
4.  **Testing**: Execute acceptance tests using the `terraform-plugin-testing` framework, which supports both muxed implementations.

Sources: [AGENTS.md:64-67](AGENTS.md#L64-L67), [AGENTS.md:108-111](AGENTS.md#L108-L111), [infrastructure/repository/labels-workflow.tf:217-220](infrastructure/repository/labels-workflow.tf#L217-L220)

## Summary

The Provider Muxing Architecture is the foundational mechanism that allows the Terraform AWS Provider to transition from SDKv2 to the Plugin Framework. By abstracting the dual-framework complexity behind a unified internal utility layer and a shared AWS SDK for Go v2 connection pool, the project maintains high availability for thousands of resources while adopting modern Terraform features.
