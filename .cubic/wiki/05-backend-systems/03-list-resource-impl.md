---
title: "List Resource Implementation"
wiki_page_id: "list-resource-impl"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [skaff/list/list.go](skaff/list/list.go)
- [internal/service/iam/policy_list.go](internal/service/iam/policy_list.go)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [mkdocs.yml](mkdocs.yml)
</details>

# List Resource Implementation

List Resources provide a mechanism within the Terraform AWS Provider to discover and iterate over existing AWS resources. Unlike standard Terraform resources that manage the lifecycle of a specific object, List Resources focus on querying the AWS API to return a collection of resources based on specific criteria. This implementation supports both the Terraform Plugin Framework and the legacy SDKv2 through a muxed provider architecture.

Sources: [AGENTS.md:101-105](AGENTS.md#L101-L105), [mkdocs.yml:41](mkdocs.yml#L41)

## Architecture and Frameworks

The provider utilizes a dual-framework approach for List Resources. New implementations use the Terraform Plugin Framework, while older resources may still utilize SDKv2. The `skaff` tool automates the creation of these resources by generating the necessary Go files, test configurations, and documentation templates.

### Component Interaction
The following diagram illustrates the relationship between the scaffolding tool, the provider frameworks, and the service-specific implementations.

```mermaid
flowchart TD
    Skaff[skaff tool] -->|Generates| GoImpl[Resource Go File]
    Skaff -->|Generates| TestFile[Acceptance Test]
    Skaff -->|Generates| DocFile[Markdown Doc]
    
    GoImpl --> Framework[Plugin Framework]
    GoImpl --> SDKv2[SDKv2]
    
    Framework --> AWS_API[AWS SDK v2 for Go]
    SDKv2 --> AWS_API
```

Sources: [AGENTS.md:101-105](AGENTS.md#L101-L105), [skaff/list/list.go:88-130](skaff/list/list.go#L88-L130)

## Scaffolding List Resources

The `skaff/list` package provides the `Create` function to generate a new list resource. It requires a resource name (e.g., `DBInstance`) and determines the service package based on the current working directory.

### Template Data Structure
The `TemplateData` struct captures the metadata required to populate code templates:

| Field | Description |
|---|---|
| `ListResource` | Properly capitalized name (e.g., DBInstance) |
| `ListResourceSnake` | Snake case name for filenames and HCL (e.g., db_instance) |
| `SDKPackage` | The AWS SDK v2 Go package name |
| `Service` | Upper case provider service name |
| `ProviderResourceName` | Full Terraform resource name (e.g., aws_iam_policy) |

Sources: [skaff/list/list.go:41-58](skaff/list/list.go#L41-L58), [skaff/list/list.go:88-110](skaff/list/list.go#L88-L110)

### Generation Workflow
1. **Validation**: The tool ensures the resource name is capitalized and the snake case name is lowercase.
2. **Service Lookup**: It identifies the AWS service metadata using the `names/data` package.
3. **File Writing**: It executes templates to create the implementation file (`_list.go`), test file (`_list_test.go`), and website documentation.
4. **Test Data**: It creates a `testdata` directory containing `main.tf` and `query.tfquery.hcl` for acceptance testing.

Sources: [skaff/list/list.go:60-130](skaff/list/list.go#L60-L130)

## Implementation Logic

A List Resource implementation typically defines a struct that embeds framework utilities and implements the `List` method.

### IAM Policy Example
The `policyListResource` demonstrates the standard pattern for a framework-based list resource. It uses a paginator to fetch resources from AWS and streams the results back to Terraform.

```mermaid
sequenceDiagram
    participant T as Terraform
    participant L as ListResource (IAM)
    participant A as AWS API (IAM)
    
    T->>L: List(request)
    L->>A: ListPolicies(input)
    loop Pagination
        A-->>L: Page of Policies
        L->>L: resourcePolicyFlatten()
        Note over L: Set Result DisplayName
        L-->>T: yield(ListResult)
    end
```

Sources: [internal/service/iam/policy_list.go:61-115](internal/service/iam/policy_list.go#L61-L115)

### Key Functions and Methods
- **`ListResourceConfigSchema`**: Defines the attributes available for filtering the list (e.g., `path_prefix` for IAM policies).
- **`List`**: The primary execution block. It expands the Terraform configuration into an AWS SDK input, initializes a paginator, and iterates through results.
- **`yield`**: A Go iterator function used to stream individual `ListResult` objects back to the framework.
- **`IncludeResource`**: A conditional check within the `List` method. If true, the provider performs additional API calls (e.g., `GetPolicyVersion`) to populate full resource data beyond the basic list summary.

Sources: [internal/service/iam/policy_list.go:46-59](internal/service/iam/policy_list.go#L46-L59), [internal/service/iam/policy_list.go:61-115](internal/service/iam/policy_list.go#L61-L115)

## Testing and Documentation

List resources require comprehensive acceptance tests and documentation to be considered complete.

### Acceptance Testing
The `skaff` tool generates three standard test configurations:
- `list_basic`: A standard listing test.
- `list_include_resource`: Tests the retrieval of full resource attributes.
- `list_region_override`: Tests listing resources in a specific AWS region.

Sources: [skaff/list/list.go:116-124](skaff/list/list.go#L116-L124)

### Documentation
Documentation is generated as Markdown files in `website/docs/list-resources/`. These files follow a specific naming convention: `{service}_{resource}.html.markdown`.

Sources: [skaff/list/list.go:126-130](skaff/list/list.go#L126-L130), [mkdocs.yml:81](mkdocs.yml#L81)

## Summary

List Resource Implementation in the Terraform AWS Provider leverages the `skaff` tool to maintain consistency across services. By utilizing the Terraform Plugin Framework and Go iterators, these resources efficiently stream AWS resource data to Terraform for discovery and management. The implementation ensures that both basic metadata and full resource details can be retrieved through the `IncludeResource` mechanism.

Sources: [AGENTS.md:101-105](AGENTS.md#L101-L105), [internal/service/iam/policy_list.go:90-105](internal/service/iam/policy_list.go#L90-L105)
