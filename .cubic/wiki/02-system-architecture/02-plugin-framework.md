---
title: "Plugin Framework Integration"
wiki_page_id: "plugin-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [internal/framework/README.md](internal/framework/README.md)
- [internal/framework/types/README.md](internal/framework/types/README.md)
- [internal/framework/validators/README.md](internal/framework/validators/README.md)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/kafkaconnect/custom_plugin_test.go](internal/service/kafkaconnect/custom_plugin_test.go)

</details>

# Plugin Framework Integration

The Terraform Plugin Framework integration enables the provider to map AWS API resources to Terraform constructs using modern Go idioms and enhanced functionality. This system operates alongside the legacy Plugin SDKv2 via a muxed provider architecture to support both existing and newly developed resources.

The framework provides structured utilities for resource implementation, including custom types, validators, and automated data conversion tools like AutoFlex. New resources developed for the provider must use this framework to ensure consistency and leverage advanced features like plan modifiers and refined diagnostic handling.
Sources: [AGENTS.md:68-70](AGENTS.md#L68-L70), [internal/framework/README.md:1-7](internal/framework/README.md#L1-L7)

## Architecture Overview

The integration uses a dual-framework approach where the Terraform Plugin SDKv2 and the Terraform Plugin Framework coexist. This is achieved through a muxed provider that routes requests to the appropriate implementation based on the resource type.

```mermaid
flowchart TD
    TF[Terraform Core] --> Mux[Muxed Provider]
    Mux --> SDKv2[Plugin SDKv2]
    Mux --> FW[Plugin Framework]
    FW --> AF[AutoFlex]
    FW --> CV[Custom Validators]
    FW --> CT[Custom Types]
    SDKv2 --> Legacy[Legacy Resources]
    FW --> Modern[New Resources]
```

This diagram illustrates the dual-framework architecture and how the Plugin Framework handles modern resource implementations.
Sources: [AGENTS.md:68-74](AGENTS.md#L68-L74), [AGENTS.md:114-118](AGENTS.md#L114-L118)

### Key Components

The framework integration is organized into specialized packages within `internal/framework/`.

| Component | Description |
|---|---|
| `flex` | Contains flatteners and expanders, including the AutoFlex system. |
| `types` | Implements custom Terraform types for specialized data handling. |
| `validators` | Provides implementations for attribute validation logic. |
| `provider/framework` | Handles framework-specific initialization, configuration, and interceptors. |
Sources: [internal/framework/README.md:5-8](internal/framework/README.md#L5-L8), [internal/framework/types/README.md:5-7](internal/framework/types/README.md#L5-L7), [internal/framework/validators/README.md:5-7](internal/framework/validators/README.md#L5-L7), [AGENTS.md:89-97](AGENTS.md#L89-L97)

## Resource Lifecycle

New resources implemented with the Plugin Framework follow a standard pattern that interacts with the AWS SDK for Go v2 and Terraform state.

```mermaid
sequenceDiagram
    participant T as Terraform
    participant R as Resource Implementation
    participant A as AWS API
    
    T->>R: Read(request)
    R->>R: Load model from state
    R->>A: Describe/Get Resource
    A-->>R: API Response
    alt Not Found
        R->>T: Remove from state
    else Found
        R->>R: AutoFlex response into model
        R->>T: Write model to state
    end
```

This sequence shows the standard `Read` operation flow for framework-based resources.
Sources: [AGENTS.md:144-153](AGENTS.md#L144-L153), [internal/service/kafkaconnect/custom_plugin_test.go:148-158](internal/service/kafkaconnect/custom_plugin_test.go#L148-L158)

### Lifecycle Implementation Pattern
Framework resources implement the `resource.Resource` interface. The implementation follows these standard steps:
1.  **Read model:** Retrieve the current resource state from the Terraform request.
2.  **AWS API Call:** Perform the necessary operation using the AWS SDK v2 client.
3.  **Error Handling:** Use `retry.NotFound()` to identify missing resources and handle eventual consistency.
4.  **Data Conversion:** Use AutoFlex to flatten API responses into the Terraform model.
5.  **State Synchronization:** Update the Terraform state with the processed model.
Sources: [AGENTS.md:144-153](AGENTS.md#L144-L153)

## Data Handling and Validation

The framework enhances data integrity through specialized types and validators located in `internal/framework/types` and `internal/framework/validators`.

### AutoFlex
AutoFlex is a primary utility for converting data between AWS SDK Go v2 structures and Terraform Framework models. It reduces manual boilerplate for flattening (converting API responses to state) and expanding (converting state to API requests).
Sources: [AGENTS.md:115](AGENTS.md#L115), [AGENTS.md:141](AGENTS.md#L141)

### Validation and Diagnostics
The framework uses `fwdiag` for diagnostic reporting. Validators check attribute constraints before operations proceed to the AWS API, ensuring that invalid configurations are caught early in the Terraform plan or apply phases.
Sources: [AGENTS.md:86](AGENTS.md#L86), [internal/framework/validators/README.md:7](internal/framework/validators/README.md#L7)

## Development Guidelines

When contributing to the repository, developers must adhere to framework-specific rules to maintain stability.

*  **Framework Selection:** Use the Plugin Framework for all new resources. If modifying an existing resource, stay within the framework it already uses (SDKv2 or Framework).
*  **Testing:** Acceptance tests for framework resources utilize `ProtoV5ProviderFactories` and the `terraform-plugin-testing` framework.
*  **Service Integration:** Resources are implemented within `internal/service/{service}/` and must include relevant finders, waiters, and sweepers.
Sources: [AGENTS.md:114-118](AGENTS.md#L114-L118), [internal/service/kafkaconnect/custom_plugin_test.go:27-32](internal/service/kafkaconnect/custom_plugin_test.go#L27-L32)

### Workflow Labels
The project uses GitHub labels to track framework-related tasks and migrations.

| Label | Description |
|---|---|
| `autoflex` | Pertains to AutoFlex functionality. |
| `flex` | Pertains to Flatteners and Expanders. |
| `terraform-plugin-migration` | Related to the migration from SDKv2 to the Plugin Framework. |
Sources: [infrastructure/repository/labels-workflow.tf:13-16](infrastructure/repository/labels-workflow.tf#L13-L16), [infrastructure/repository/labels-workflow.tf:85-88](infrastructure/repository/labels-workflow.tf#L85-L88), [infrastructure/repository/labels-workflow.tf:190-193](infrastructure/repository/labels-workflow.tf#L190-L193)

## Summary

The Plugin Framework Integration represents the modern standard for resource development in the Terraform AWS Provider. By utilizing the `internal/framework` packages, developers can leverage AutoFlex for efficient data mapping, implement robust custom validators, and ensure compatibility with the AWS SDK for Go v2 while maintaining coexistence with legacy SDKv2 resources.
Sources: [AGENTS.md:68-74](AGENTS.md#L68-L74), [internal/framework/README.md:7](internal/framework/README.md#L7)
