---
title: "Data Source Implementation"
wiki_page_id: "data-source-impl"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [skaff/datasource/datasource.go](skaff/datasource/datasource.go)
- [AGENTS.md](AGENTS.md)
- [internal/service/iam/policy_document_data_source.go](internal/service/iam/policy_document_data_source.go)
- [internal/generate/tagstests/main.go](internal/generate/tagstests/main.go)
- [internal/service/appintegrations/data_integration_test.go](internal/service/appintegrations/data_integration_test.go)

</details>

# Data Source Implementation

Data sources allow Terraform to fetch and use information defined outside of Terraform, or defined by another separate Terraform configuration. In the AWS Provider, data sources map AWS API read operations to Terraform data structures, providing a read-only view of infrastructure components.

The provider utilizes a dual-framework architecture, supporting both the legacy Terraform Plugin SDKv2 and the modern Terraform Plugin Framework. New data sources must use the Plugin Framework to leverage enhanced features like improved type safety and better diagnostic reporting.

Sources: [AGENTS.md:144-149](AGENTS.md#L144-L149), [skaff/datasource/datasource.go:21-25](skaff/datasource/datasource.go#L21-L25)

## Architecture and Frameworks

The AWS Provider maintains data sources across two distinct frameworks. Modification of existing data sources requires using the framework currently implemented for that specific resource, while all new implementations must follow the Plugin Framework patterns.

### Dual Framework Support
| Framework | Component Type | Implementation Interface | File Naming Convention |
| :--- | :--- | :--- | :--- |
| **SDKv2** | Legacy | `schema.Resource` | `internal/service/{service}/{thing}_data_source.go` |
| **Plugin Framework** | Modern | `datasource.DataSource` | `internal/service/{service}/{thing}_data_source.go` |

Sources: [AGENTS.md:144-150](AGENTS.md#L144-L150), [AGENTS.md:175-180](AGENTS.md#L175-L180)

### Scaffold Generation (skaff)
The project uses a tool named `skaff` to automate the creation of data source boilerplates. The `skaff/datasource` package generates the Go implementation file, the corresponding test file, and the Markdown documentation.

```mermaid
flowchart TD
    A[skaff Create Command] --> B{Input Validation}
    B -->|Success| C[Lookup AWS Service Data]
    C --> D[Populate TemplateData]
    D --> E[Generate _data_source.go]
    D --> F[Generate _data_source_test.go]
    D --> G[Generate .html.markdown]
```

The generator ensures consistent naming standards, such as converting PascalCase names (e.g., `DBInstance`) to snake_case for filenames (e.g., `db_instance_data_source.go`).

Sources: [skaff/datasource/datasource.go:48-98](skaff/datasource/datasource.go#L48-L98)

## Core Logic Implementation

### SDKv2 Data Sources
In the legacy SDKv2, a data source is defined by a `schema.Resource` struct. It primarily relies on the `Read` or `ReadWithoutTimeout` function to populate the Terraform state.

Example: `aws_iam_policy_document` logic:
1. **Schema Definition**: Defines inputs (arguments) and outputs (attributes).
2. **Read Execution**: The `dataSourcePolicyDocumentRead` function processes user-provided statements, merges documents, and generates a JSON string.
3. **State Management**: Uses `d.Set()` to store results and `d.SetId()` to uniquely identify the data instance.

Sources: [internal/service/iam/policy_document_data_source.go:27-40](internal/service/iam/policy_document_data_source.go#L27-L40), [internal/service/iam/policy_document_data_source.go:142-263](internal/service/iam/policy_document_data_source.go#L142-L263)

### Logical Flow of a Read Operation
The following sequence describes how a data source interacts with the AWS SDK to retrieve information.

```mermaid
sequenceDiagram
    participant T as Terraform Core
    participant P as AWS Provider
    participant A as AWS API
    T->>P: ReadRequest (Inputs/Filters)
    P->>P: Map Terraform Inputs to SDK Input
    P->>A: Call AWS API (e.g., GetResource/DescribeResource)
    A-->>P: Return API Response
    P->>P: Flatten SDK Response to Terraform Model
    P-->>T: ReadResponse (Computed Attributes)
```

Sources: [AGENTS.md:185-193](AGENTS.md#L185-L193), [internal/service/iam/policy_document_data_source.go:142-150](internal/service/iam/policy_document_data_source.go#L142-L150)

## Testing Requirements

Every data source implementation requires acceptance tests to verify correct interaction with real AWS services. These tests are located in `_test.go` files within the service package.

### Test Structure
Tests typically utilize the `resource.ParallelTest` helper and include the following checks:
*  **PreCheck**: Ensures necessary environment variables (like `AWS_ACCESS_KEY_ID`) are set.
*  **TestStep**: Defines the HCL configuration to apply.
*  **Check**: Uses `resource.ComposeTestCheckFunc` to verify that attributes returned by the data source match expected values or existing resource attributes.

Sources: [internal/service/appintegrations/data_integration_test.go:20-56](internal/service/appintegrations/data_integration_test.go#L20-L56), [AGENTS.md:120-125](AGENTS.md#L120-L125)

### Attribute Verification
Common test checks include:
*  `resource.TestCheckResourceAttrPair`: Ensures a data source attribute matches a resource attribute (e.g., matching ARNs).
*  `resource.TestCheckResourceAttrSet`: Verifies that a computed attribute has been populated.

Sources: [internal/service/appintegrations/data_integration_test.go:47-52](internal/service/appintegrations/data_integration_test.go#L47-L52)

## Code Generation for Tests
For resources supporting tags, the provider uses internal generators to create standardized tagging tests. The `internal/generate/tagstests` tool scans for `@SDKDataSource` or `@FrameworkDataSource` annotations to determine which data sources require generated test coverage.

Sources: [internal/generate/tagstests/main.go:90-120](internal/generate/tagstests/main.go#L90-L120)

## Conclusion
Data source implementation in the AWS Provider is a structured process involving framework selection, automated scaffolding with `skaff`, and rigorous acceptance testing. By adhering to the dual-framework strategy and utilizing the provided utility packages, developers ensure that data sources remain consistent, maintainable, and reliable across the extensive range of AWS services.
