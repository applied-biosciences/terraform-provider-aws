---
title: "Resource Sweepers"
wiki_page_id: "sweepers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/sweep/sweep.go](internal/sweep/sweep.go)
- [internal/service/glue/sweep.go](internal/service/glue/sweep.go)
- [internal/service/sagemaker/sweep.go](internal/service/sagemaker/sweep.go)
- [internal/service/dms/sweep.go](internal/service/dms/sweep.go)
- [internal/service/ecs/sweep.go](internal/service/ecs/sweep.go)
- [internal/service/iot/sweep.go](internal/service/iot/sweep.go)
- [AGENTS.md](AGENTS.md)
</details>

# Resource Sweepers

Resource Sweepers are specialized utility functions within the Terraform AWS Provider tasked with discovering and deleting residual AWS resources created during acceptance testing. They prevent cost accumulation and resource leakage in AWS accounts used for development by identifying resources, typically those prefixed with `tf-acc-test`, and invoking their respective deletion logic.

Each AWS service implementation includes a `sweep.go` file that registers sweepers for specific resource types. These sweepers integrate with the `terraform-plugin-testing` framework to provide a clean state before or after test execution. Sources: [internal/sweep/sweep.go:21](internal/sweep/sweep.go#L21), [AGENTS.md:79](AGENTS.md#L79)

## Core Architecture

The sweeping system relies on a central orchestrator and per-service registration logic. Sweepers utilize a shared regional client cache to avoid redundant re-initialization of AWS connections during large-scale cleanup operations.

### Sweeper Registration and Discovery

Sweepers are registered using two primary methods depending on the underlying framework:
1.  **awsv2.Register**: Used for modern resources to map a resource name to a `SweeperFn`.
2.  **resource.AddTestSweepers**: Used to hook into the `terraform-plugin-testing` helper.

Registration often includes a list of dependencies. For example, the IoT service ensures that policy attachments are swept before the policies themselves. Sources: [internal/service/iot/sweep.go:21-82](internal/service/iot/sweep.go#L21-L82), [internal/service/ecs/sweep.go:24-52](internal/service/ecs/sweep.go#L24-L52)

```mermaid
graph TD
    subgraph Registration
        R1[RegisterSweepers Func] --> R2[awsv2.Register]
        R1 --> R3[resource.AddTestSweepers]
    end
    R2 --> S1[Sweeper Function]
    R3 --> S1
    S1 --> P[Paginator]
    P --> L[List Resources]
    L --> F[Filter by Prefix/Status]
    F --> O[SweepOrchestrator]
    O --> D[Delete Resource]
```

The diagram shows the flow from registration to the final deletion of a resource.

### Shared Client Management

The `SharedRegionalSweepClient` function manages regional `conns.AWSClient` instances. It requires credentials provided via environment variables (e.g., `AWS_ACCESS_KEY_ID`) and supports cross-account cleanup via `ASSUME_ROLE_ARN`. Sources: [internal/sweep/sweep.go:33-100](internal/sweep/sweep.go#L33-L100)

## Implementation Patterns

Sweepers follow a consistent pattern: list resources, filter for test-generated items, and execute deletion.

### Resource Discovery and Filtering

Sweepers use AWS SDK paginators to iterate through all resources in a region. Most sweepers filter resources using the `sweep.ResourcePrefix`, which is defined as `tf-acc-test`. Sources: [internal/sweep/sweep.go:21](internal/sweep/sweep.go#L21), [internal/service/glue/sweep.go:174-177](internal/service/glue/sweep.go#L174-L177)

| Service Component | Discovery Method | Filter Criteria |
| :--- | :--- | :--- |
| **Glue Dev Endpoint** | `GetDevEndpointsPaginator` | Name prefix `tf-acc-test` |
| **SageMaker Apps** | `ListAppsPaginator` | Status is not `Deleted` |
| **IoT Domain Config**| `ListDomainConfigurationsInput`| Name does not start with `iot:` |
| **App Runner Config**| `ListAutoScalingConfigurations`| `IsDefault` is false |

Sources: [internal/service/glue/sweep.go:173](internal/service/glue/sweep.go#L173), [internal/service/sagemaker/sweep.go:121](internal/service/sagemaker/sweep.go#L121), [internal/service/iot/sweep.go:503](internal/service/iot/sweep.go#L503), [internal/service/apprunner/sweep.go:61](internal/service/apprunner/sweep.go#L61)

### Orchestration and Deletion

The `SweepOrchestrator` manages the concurrent deletion of `Sweepable` resources. It uses a synchronization group to wait for all deletion operations to complete. Sources: [internal/sweep/sweep.go:108-124](internal/sweep/sweep.go#L108-L124)

```mermaid
sequenceDiagram
    participant O as SweepOrchestrator
    participant G as tfsync.Group
    participant S as Sweepable Resource
    O->>G: Go(ctx, deleteFunc)
    activate G
    G->>S: Delete(ctx)
    S-->>G: Error/Success
    deactivate G
    O->>G: Wait(ctx)
    G-->>O: Combined Results
```

The sequence diagram illustrates how the orchestrator manages multiple concurrent deletion tasks. Sources: [internal/sweep/sweep.go:114-124](internal/sweep/sweep.go#L114-L124)

## Service-Specific Logic

### Glue Service Sweepers
The Glue service registers sweepers for various components including catalogs, databases, crawlers, and jobs. For `aws_glue_catalog_database`, the sweeper uses a custom resource ID format generated from the Catalog ID and Database Name. Sources: [internal/service/glue/sweep.go:22-38](internal/service/glue/sweep.go#L22-L38)

### SageMaker Service Sweepers
SageMaker sweepers handle complex dependencies. For instance, the `aws_sagemaker_domain` sweeper depends on `aws_efs_mount_target` and `aws_efs_file_system`. It explicitly sets retention policies to `Delete` during the sweep to ensure the underlying EFS volume is removed. Sources: [internal/service/sagemaker/sweep.go:33-40](internal/service/sagemaker/sweep.go#L33-L40), [internal/service/sagemaker/sweep.go:167](internal/service/sagemaker/sweep.go#L167)

### IoT Service Sweepers
The IoT service implementation demonstrates complex dependency chaining. Certificates depend on policy attachments and thing-principal attachments. Policies cannot be swept until all targets are detached. Sources: [internal/service/iot/sweep.go:22-30](internal/service/iot/sweep.go#L22-L30)

### Error Handling in Sweeping
Sweepers often encounter "Resource In Use" or "Not Found" errors. The `awsv2.SkipSweepError(err)` utility determines if an error is terminal or if the sweeper should proceed (e.g., when a resource was already deleted by another process). Sources: [internal/service/dms/sweep.go:90](internal/service/dms/sweep.go#L90), [internal/service/iot/sweep.go:128](internal/service/iot/sweep.go#L128)

## Summary

Resource Sweepers are a critical maintenance component of the Terraform AWS Provider. By automating the discovery and deletion of test resources, they ensure that the AWS development environment remains cost-effective and uncluttered. They leverage AWS SDK paginators, a shared client cache, and concurrent orchestration to provide robust cleanup capabilities across dozens of AWS services.
