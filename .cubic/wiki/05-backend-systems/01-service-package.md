---
title: "Service Package Structure"
wiki_page_id: "service-package"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [internal/generate/servicepackage/main.go](internal/generate/servicepackage/main.go)
- [names/README.md](names/README.md)
- [skaff/list/list.go](skaff/list/list.go)
- [skaff/resource/resource.go](skaff/resource/resource.go)
- [internal/generate/servicepackages/main.go](internal/generate/servicepackages/main.go)
</details>

# Service Package Structure

The service package structure organizes the Terraform AWS Provider by grouping resources, data sources, and supporting logic under per-service directories. Each service package resides within `internal/service/{service}/` and contains the implementation files, tests, and metadata required to map AWS API actions to Terraform constructs.

This structure supports a [Dual Framework](#dual-framework-implementation) approach, allowing the provider to maintain older resources using the Terraform Plugin SDKv2 while implementing new features using the Terraform Plugin Framework.
Sources: [AGENTS.md:126-130](AGENTS.md#L126-L130), [internal/generate/servicepackage/main.go:58-66](internal/generate/servicepackage/main.go#L58-L66)

## Directory Organization

Service packages follow a standardized file naming convention to ensure consistency across the large provider codebase. 

| File Pattern | Description |
| :--- | :--- |
| `{service}/{thing}.go` | Implementation of a specific resource or common logic. |
| `{service}/{thing}_test.go` | Acceptance tests for the corresponding resource. |
| `{service}/{thing}_data_source.go` | Implementation of a data source for the service. |
| `{service}/exports.go` | Functions and variables exposed for use by other packages. |
| `{service}/generate.go` | Instructions for code generation tools. |
| `{service}/sweep.go` | Resource sweepers used for cleaning up AWS environments after tests. |

Sources: [AGENTS.md:112-124](AGENTS.md#L112-L124), [skaff/resource/resource.go:102-110](skaff/resource/resource.go#L102-L110)

## Dual Framework Implementation

The provider utilizes two frameworks simultaneously. Developers must maintain the existing framework for a resource or use the Plugin Framework for new implementations.

*  **Terraform Plugin SDKv2**: Used for older resources. It relies on `schema.Resource` and manual state handling via `d.Set()` and `d.Get()`.
*  **Terraform Plugin Framework**: Used for newer resources. It utilizes `resource.Resource` interfaces, plan modifiers, and "AutoFlex" for data conversion.

Sources: [AGENTS.md:126-135](AGENTS.md#L126-L135), [internal/generate/servicepackage/main.go:58-66](internal/generate/servicepackage/main.go#L58-L66)

## Annotation-Driven Generation

The `internal/generate/servicepackage` tool scans service directories for specific Go annotations on factory functions. These annotations define how resources are registered and generated in `service_package_gen.go`.

### Common Annotations

| Annotation | Purpose |
| :--- | :--- |
| `@FrameworkResource` | Marks a function as a Plugin Framework resource factory. |
| `@SDKResource` | Marks a function as a Plugin SDKv2 resource factory. |
| `@Tags` | Configures transparent tagging support for the resource. |
| `@Region` | Specifies region overrides or marks a service/resource as global. |
| `@IdentityAttribute` | Defines attributes used for resource identity and imports. |

Sources: [internal/generate/servicepackage/main.go:235-340](internal/generate/servicepackage/main.go#L235-L340), [AGENTS.md:65-71](AGENTS.md#L65-L71)

### Generation Flow
The following diagram shows how the `servicepackage` generator processes Go source files to produce service metadata.

```mermaid
flowchart TD
    Scan[Scan Directory for .go files] --> Parse[Parse AST for Top-Level Functions]
    Parse --> CheckDoc[Check Function Comments for @Annotations]
    CheckDoc --> Extract[Extract ResourceDatum: Name, Global, Implementation]
    Extract --> BuildMap[Build Framework/SDK Resource Maps]
    BuildMap --> Template[Apply service_package_gen.go.gtpl]
    Template --> Write[Write service_package_gen.go]
```

Sources: [internal/generate/servicepackage/main.go:195-230](internal/generate/servicepackage/main.go#L195-L230), [internal/generate/servicepackage/main.go:375-400](internal/generate/servicepackage/main.go#L375-L400)

## Service Metadata and Names Package

The `names` package provides critical AWS service information stored in `data/names_data.hcl`. This data influences code generation, documentation, and client initialization.

### Key Metadata Fields
*  **v2_package**: The AWS SDK for Go v2 package name.
*  **is_global**: Indicates if the service is global (e.g., IAM, Route53).
*  **human_friendly**: The formal AWS service name used in documentation.
*  **provider_package_correct**: The standardized identifier for the service package in `internal/service/`.

Sources: [names/README.md:65-120](names/README.md#L65-L120), [internal/generate/servicepackage/main.go:132-150](internal/generate/servicepackage/main.go#L132-L150)

## Scaffolding with Skaff

The `skaff` tool automates the creation of new resource and list resource files within a service package. It uses predefined templates (`.gtpl`) to generate the initial Go code, acceptance tests, and documentation stubs.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Skaff as Skaff Tool
    participant Names as Names Data
    participant FS as File System

    Dev->>Skaff: skaff resource create --name DBInstance
    Skaff->>Names: Lookup service package data
    Names-->>Skaff: SDK Package, Human Name, etc.
    Skaff->>Skaff: Populate TemplateData
    Skaff->>FS: Write {name}.go
    Skaff->>FS: Write {name}_test.go
    Skaff->>FS: Write website documentation
```

Sources: [skaff/resource/resource.go:48-95](skaff/resource/resource.go#L48-L95), [skaff/list/list.go:68-125](skaff/list/list.go#L68-L125)

### Scaffolding Template Data
When creating a resource, `skaff` populates several variables derived from the service's context:
*  `Service`: The properly capitalized provider name (e.g., `AppRunner`).
*  `SDKPackage`: The Go v2 SDK package name.
*  `ProviderResourceName`: The full Terraform resource name (e.g., `aws_apprunner_service`).
*  `ARNNamespace`: The partition namespace used for Amazon Resource Names.

Sources: [skaff/resource/resource.go:27-46](skaff/resource/resource.go#L27-L46), [skaff/list/list.go:41-59](skaff/list/list.go#L41-L59)

## Summary

Service packages are the modular building blocks of the provider. They integrate with centralized code generators and naming data to maintain a consistent interface across hundreds of AWS services. By leveraging standardized directory layouts, annotations, and scaffolding tools, the structure allows the provider to scale while supporting concurrent development across two different plugin frameworks.
Sources: [AGENTS.md:104-111](AGENTS.md#L104-L111), [internal/generate/servicepackages/main.go:40-60](internal/generate/servicepackages/main.go#L40-L60)
