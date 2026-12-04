---
title: "Code Generation Utilities"
wiki_page_id: "code-gen"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/generate/common/generator.go](internal/generate/common/generator.go)
- [internal/generate/servicepackage/main.go](internal/generate/servicepackage/main.go)
- [internal/generate/tags/main.go](internal/generate/tags/main.go)
- [internal/generate/tagstests/main.go](internal/generate/tagstests/main.go)
- [internal/generate/identitytests/main.go](internal/generate/identitytests/main.go)
- [internal/generate/paginator/main.go](internal/generate/paginator/main.go)
- [internal/generate/listpages/main.go](internal/generate/listpages/main.go)

</details>

# Code Generation Utilities

Code generation utilities automate the creation of boilerplate code, test configurations, and service-specific logic for the Terraform AWS Provider. These tools use Go templates and Abstract Syntax Tree (AST) scanning to ensure consistency across hundreds of AWS services. The primary entry point for triggering these utilities is the `make gen` command.

Sources: [internal/generate/tags/README.md](internal/generate/tags/README.md), [internal/generate/common/generator.go:1-20](internal/generate/common/generator.go#L1-L20)

## Core Generator Architecture

The `Generator` struct provides a standardized interface for file I/O, logging, and template execution. It manages the output destinations and ensures that generated Go code follows project standards using formatting tools.

### Component Interaction
The generator uses a "Destination" pattern to handle different file types. It differentiates between standard Go files, unformatted configuration files, and files requiring custom formatters.

```mermaid
flowchart TD
    G[Generator] --> NGD[NewGoFileDestination]
    G --> NUD[NewUnformattedFileDestination]
    G --> NFD[NewFileDestinationWithFormatter]
    NGD --> WF[writeFormatter: goodgo]
    WF --> GF[gofmt]
    WF --> GI[goimports]
    NFD --> CF[Custom Formatter]
```

The `goodgo` function formats Go source code using `gofmt` and `goimports` to manage package imports automatically.

Sources: [internal/generate/common/generator.go:37-75](internal/generate/common/generator.go#L37-L75), [internal/generate/common/generator.go:193-210](internal/generate/common/generator.go#L193-L210)

### Destination Interface Logic
The `Destination` interface defines how data is buffered and written to the filesystem.

| Method | Description |
| --- | --- |
| `BufferTemplate` | Parses and executes a single template with data. |
| `BufferTemplateSet` | Executes a pre-parsed set of templates. |
| `Write` | Flushes the buffered content to a disk file, applying formatters. |
| `CreateDirectories` | Ensures the target path exists before writing. |

Sources: [internal/generate/common/generator.go:77-106](internal/generate/common/generator.go#L77-L106)

## Service Package Generation

The Service Package generator scans resource and data source factory functions to register them within a service package. It identifies implementation types (Framework vs. SDK) and attributes like tagging support or global status.

### Annotation Parsing
The utility scans Go source files for specific comments (annotations) to determine resource metadata.

```mermaid
flowchart TD
    Scan[Scan Directory] --> AST[Parse Go AST]
    AST --> FindFunc[Find Top Level Funcs]
    FindFunc --> CheckDoc[Check Function Comments]
    CheckDoc --> Match[@Annotation]
    Match --> Action[Action]
    Match --> FR[FrameworkResource]
    Match --> SR[SDKResource]
    Match --> Tags[Tags]
```

Sources: [internal/generate/servicepackage/main.go:217-250](internal/generate/servicepackage/main.go#L217-L250), [internal/generate/servicepackage/main.go:323-380](internal/generate/servicepackage/main.go#L323-L380)

### Supported Resource Annotations
The visitor pattern identifies several resource types and properties:
- **FrameworkResource / FrameworkDataSource**: Resources using the Terraform Plugin Framework.
- **SDKResource / SDKDataSource**: Resources using the Terraform Plugin SDKv2.
- **Tags**: Indicates support for AWS resource tagging.
- **ArnFormat**: Defines the ARN structure for identity mapping.
- **Region**: Specifies if a resource is global or requires region overrides.

Sources: [internal/generate/servicepackage/main.go:400-580](internal/generate/servicepackage/main.go#L400-L580)

## Automated Test Generation

Two specialized generators create acceptance tests for resource identity and tagging functionality.

### Identity Test Generation
This utility generates tests to verify resource ARN and ID formats across different provider versions. It supports testing upgrades from versions prior to Resource Identity implementation.

- **PreIdentityVersion**: Tests compatibility with older provider versions (e.g., v5.100.0).
- **IdentityTestCases**: Generates multiple test scenarios based on template files.
- **RegionOverride**: Verifies resource behavior when region settings are overridden.

Sources: [internal/generate/identitytests/main.go:120-180](internal/generate/identitytests/main.go#L120-L180), [internal/generate/identitytests/main.go:245-280](internal/generate/identitytests/main.go#L245-L280)

### Tagging Test Generation
The tagging test generator ensures that resources correctly implement tag creation, updates, and removal. It scans for the `@Tags` annotation and generates corresponding `*_tags_gen_test.go` files and Terraform configuration data.

Sources: [internal/generate/tagstests/main.go:94-150](internal/generate/tagstests/main.go#L94-L150), [internal/generate/tagstests/main.go:450-480](internal/generate/tagstests/main.go#L450-L480)

## API Helper Generators

Utilities like `listpages` and `paginator` automate the integration with AWS SDK v2 pagination logic.

### ListPages Utility
The `listpages` utility generates wrapper functions for AWS "List" and "Describe" operations that require pagination. It parses the AWS SDK package to determine `ParamType` and `ResultType`.

| Parameter | Default | Description |
| --- | --- | --- |
| `-ListOps` | Required | Comma-separated list of AWS SDK operations. |
| `-Paginator` | `NextToken` | The name of the pagination token field. |
| `-InputPaginator` | - | Overrides the input token field name. |

Sources: [internal/generate/listpages/main.go:45-80](internal/generate/listpages/main.go#L45-L80), [internal/generate/listpages/main.go:110-140](internal/generate/listpages/main.go#L110-L140)

### Paginator Utility
The paginator utility specifically focuses on creating Go functions that implement the SDK's pagination interface. It uses the `FuncSpec` struct to map AWS SDK types to local implementation names.

Sources: [internal/generate/paginator/main.go:135-165](internal/generate/paginator/main.go#L135-L165)

## Conclusion

Code Generation Utilities provide the foundational automation required to maintain the scale of the Terraform AWS Provider. By leveraging AST scanning and standardized templates, the project ensures that resource identity, tagging, and API pagination remain consistent across hundreds of packages while reducing the manual effort required for service maintenance.
