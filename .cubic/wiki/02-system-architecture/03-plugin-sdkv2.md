---
title: "Plugin SDKv2 Integration"
wiki_page_id: "plugin-sdkv2"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/sdkv2/README.md](internal/sdkv2/README.md)
- [AGENTS.md](AGENTS.md)
- [internal/service/kafkaconnect/custom_plugin.go](internal/service/kafkaconnect/custom_plugin.go)
- [internal/service/codebuild/project.go](internal/service/codebuild/project.go)
- [internal/service/kafkaconnect/custom_plugin_test.go](internal/service/kafkaconnect/custom_plugin_test.go)
</details>

# Plugin SDKv2 Integration

Plugin SDKv2 Integration refers to the use of the `terraform-plugin-sdk/v2` within the Terraform AWS Provider to manage legacy resources and data sources. This provider employs a dual-framework architecture, maintaining existing resources with SDKv2 while utilizing the newer Terraform Plugin Framework for new implementations.

The integration provides the necessary structures for defining resource schemas, handling CRUD (Create, Read, Update, Delete) operations, and managing state transitions using the `schema.Resource` type. It operates alongside the Plugin Framework through a muxed (multiplexed) provider configuration.

Sources: [internal/sdkv2/README.md](internal/sdkv2/README.md), [AGENTS.md:126-135](AGENTS.md#L126-L135)

## Dual Framework Architecture

The project operates both the Terraform Plugin SDKv2 and the Terraform Plugin Framework simultaneously. This strategy ensures backward compatibility for older resources while allowing new features to benefit from modern framework capabilities.

*  **SDKv2 Usage**: Legacy resources utilize `schema.Resource`, `*schema.ResourceData` for data access (`d.Get()`, `d.Set()`), and `diag.Diagnostics` for error reporting.
*  **Framework Usage**: New resources utilize `resource.Resource`, plan modifiers, and AutoFlex.

Sources: [AGENTS.md:126-135](AGENTS.md#L126-L135)

### Implementation Selection
When you modify an existing resource, you must use the framework it currently implements. You must use the Terraform Plugin Framework only when creating entirely new resources.

Sources: [AGENTS.md:131-133](AGENTS.md#L131-L133)

## Resource Definition and Schema

Resources in the SDKv2 integration are defined by returning a pointer to `schema.Resource`. This structure defines the operational lifecycle and the data attributes available to the user.

### Resource Lifecycle Handlers
The resource configuration maps specific functions to lifecycle events:
*  `CreateWithoutTimeout`: Handles initial resource creation.
*  `ReadWithoutTimeout`: Retrieves current state from the AWS API.
*  `UpdateWithoutTimeout`: Modifies existing resource attributes or tags.
*  `DeleteWithoutTimeout`: Removes the resource from AWS.

Sources: [internal/service/kafkaconnect/custom_plugin.go:39-44](internal/service/kafkaconnect/custom_plugin.go#L39-L44), [internal/service/codebuild/project.go:48-53](internal/service/codebuild/project.go#L48-L53)

### Schema Configuration
The `SchemaFunc` defines the attributes for a resource. SDKv2 uses `schema.Schema` to define types, requirements, and behaviors such as `ForceNew` or `Computed`.

| Attribute Property | Description |
| :--- | :--- |
| `Type` | Defines data type (e.g., `TypeString`, `TypeList`, `TypeSet`). |
| `Required` | Boolean indicating the user must provide the value. |
| `Optional` | Boolean indicating the value is not mandatory. |
| `Computed` | Boolean indicating the API provides the value. |
| `ForceNew` | Boolean indicating a change requires resource destruction and recreation. |
| `ValidateFunc` | Function to verify input format (e.g., `verify.ValidARN`). |

Sources: [internal/service/kafkaconnect/custom_plugin.go:53-118](internal/service/kafkaconnect/custom_plugin.go#L53-L118), [internal/service/codebuild/project.go:55-550](internal/service/codebuild/project.go#L55-L550)

## CRUD Operation Flow

SDKv2 resources follow a standard flow for interacting with AWS APIs. The `*schema.ResourceData` object acts as the primary interface for reading from the Terraform configuration and writing back to the state.

### Create Operation
1. Retrieve input values using `d.Get()`.
2. Map Terraform values to AWS SDK v2 input structures.
3. Call the AWS service client (e.g., `conn.CreateCustomPlugin`).
4. Set the resource ID using `d.SetId()` upon successful creation.
5. Wait for the resource to reach an "Active" or stable state using retry logic.

Sources: [internal/service/kafkaconnect/custom_plugin.go:121-150](internal/service/kafkaconnect/custom_plugin.go#L121-L150)

### Read Operation
1. Call the AWS "Describe" or "Get" API using the ID stored in the state.
2. If the resource is missing (NotFound), call `d.SetId("")` to remove it from state.
3. Map API response fields back to Terraform schema attributes using `d.Set()`.

Sources: [internal/service/kafkaconnect/custom_plugin.go:152-191](internal/service/kafkaconnect/custom_plugin.go#L152-L191)

### Sequence Diagram: Resource Creation
The following diagram illustrates the interaction between Terraform SDKv2, the provider resource implementation, and the AWS API during a create event.

```mermaid
sequenceDiagram
    participant T as Terraform Core
    participant R as SDKv2 Resource (Go)
    participant A as AWS API
    participant W as Waiter/Retry Loop

    T->>R: CreateWithoutTimeout(ctx, d, meta)
    R->>R: d.Get(attributes)
    R->>A: ServiceClient.CreateAction(input)
    A-->>R: Response (ARN/ID)
    R->>R: d.SetId(ARN)
    R->>W: WaitForState(target: ACTIVE)
    W->>A: DescribeAction(ARN)
    A-->>W: Status: CREATING
    W->>A: DescribeAction(ARN)
    A-->>W: Status: ACTIVE
    W-->>R: Success
    R->>R: ReadWithoutTimeout(ctx, d, meta)
    R-->>T: diags (Success)
```

Explanation: This diagram shows how the SDKv2 handler processes input, initiates an AWS request, waits for eventual consistency, and synchronizes the final state.
Sources: [internal/service/kafkaconnect/custom_plugin.go:121-150](internal/service/kafkaconnect/custom_plugin.go#L121-L150), [internal/service/kafkaconnect/custom_plugin.go:237-256](internal/service/kafkaconnect/custom_plugin.go#L237-L256)

## Eventual Consistency and Waiters

SDKv2 resources often require waiting for asynchronous AWS operations to complete. The provider uses the `internal/retry` package to implement state refresh functions.

### State Refreshers
A `StateChangeConf` is configured with:
*  `Pending`: States representing ongoing progress (e.g., `Creating`, `Deleting`).
*  `Target`: The desired final state (e.g., `Active`).
*  `Refresh`: A function that calls the API to check the current status.
*  `Timeout`: Maximum duration to wait before failing.

Sources: [internal/service/kafkaconnect/custom_plugin.go:237-270](internal/service/kafkaconnect/custom_plugin.go#L237-L270)

## Testing Infrastructure

Acceptance tests for SDKv2 resources use the `terraform-plugin-testing` framework. Tests verify that the provider can successfully apply HCL configurations and that the resulting state matches the expected values.

### Test Structure
A typical test case includes:
1.  **PreCheck**: Validates environmental requirements (e.g., AWS credentials).
2.  **CheckDestroy**: Ensures resources are actually removed from AWS after the test.
3.  **Steps**:
  *  `Config`: The HCL string to apply.
  *  `Check`: Verification functions (e.g., `TestCheckResourceAttr`).

Sources: [internal/service/kafkaconnect/custom_plugin_test.go:22-55](internal/service/kafkaconnect/custom_plugin_test.go#L22-L55)

### Resource Disappearance Testing
The provider includes specific tests to ensure that if a resource is deleted manually outside of Terraform, the provider correctly detects the disappearance during the next plan/apply. This uses the `acctest.CheckSDKResourceDisappears` helper.

Sources: [internal/service/kafkaconnect/custom_plugin_test.go:57-86](internal/service/kafkaconnect/custom_plugin_test.go#L57-L86)

## Summary

The Plugin SDKv2 Integration provides a robust foundation for the majority of existing resources in the Terraform AWS Provider. It manages the lifecycle of AWS resources through structured schema definitions, CRUD handlers, and specialized retry logic for eventual consistency. While new development shifts toward the Plugin Framework, SDKv2 remains critical for maintaining stability and support for existing infrastructure.
