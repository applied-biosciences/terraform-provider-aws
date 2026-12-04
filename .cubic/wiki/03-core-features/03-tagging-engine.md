---
title: "Resource Tagging Engine"
wiki_page_id: "tagging-engine"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/tags/tags.go](internal/tags/tags.go)
- [internal/tags/key_value_tags.go](internal/tags/key_value_tags.go)
- [internal/generate/tagstests/main.go](internal/generate/tagstests/main.go)
- [internal/generate/tagresource/main.go](internal/generate/tagresource/main.go)
- [internal/generate/tagresource/README.md](internal/generate/tagresource/README.md)
- [internal/service/sagemaker/flow_definition.go](internal/service/sagemaker/flow_definition.go)
</details>

# Resource Tagging Engine

The Resource Tagging Engine provides a unified interface for managing AWS resource tags across different services. It handles the reconciliation of resource-level tags and provider-level default tags to ensure consistent behavior. The engine uses the `keyvaluetags` package to normalize inconsistencies between various AWS service APIs.

Sources: [internal/generate/tagresource/README.md](internal/generate/tagresource/README.md), [internal/service/sagemaker/flow_definition.go:191-192](internal/service/sagemaker/flow_definition.go#L191-L192)

## Core Components

The tagging system consists of schema definitions, reconciliation logic, and code generators that automate the creation of tagging resources and tests.

### Schema Definitions
Resources implement tagging by including the standard `tags` and `tags_all` attributes in their schema.
*  **`tags`**: A map of strings provided by the user for a specific resource.
*  **`tags_all`**: A computed map of strings containing both resource-specific tags and provider-level default tags.

Sources: [internal/service/sagemaker/flow_definition.go:191-192](internal/service/sagemaker/flow_definition.go#L191-L192), [internal/generate/tagstests/main.go:500-510](internal/generate/tagstests/main.go#L500-L510)

### Logic Flow for Tag Resolution
The engine merges tags from multiple levels before sending them to the AWS SDK.

```mermaid
flowchart TD
    A[Provider Default Tags] --> C{Tag Merger}
    B[Resource Specific Tags] --> C
    C --> D[tags_all State]
    D --> E[AWS API Request]
    E --> F[Resource Creation/Update]
```

This diagram shows how the provider reconciles configuration inputs into the final state sent to AWS.

## Tag Resource Generator
The `tagresource` package generates Terraform resources that manage individual tags for existing AWS resources. This is useful for services where tags must be managed independently of the primary resource lifecycle.

### Configuration Parameters
The generator uses several flags to customize the generated code:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `GetTagFunc` | `findTag` | Name of the function to retrieve an existing tag. |
| `IDAttribName` | `resource_arn` | Attribute used as the unique identifier for the parent resource. |
| `UpdateTagsFunc` | `updateTags` | Function used to push tag changes to the AWS API. |

Sources: [internal/generate/tagresource/main.go:19-23](internal/generate/tagresource/main.go#L19-L23)

## Automated Tag Testing
The engine includes a specialized test generator in `internal/generate/tagstests`. It scans Go source files for `@Tags` and `@Testing` annotations to produce standardized acceptance tests.

### Annotation-Driven Testing
The generator looks for specific comments on resource factory functions:
*  **`@Tags`**: Indicates a resource supports standard tagging.
*  **`@Testing(tagsTest=true)`**: Forces the generation of tagging tests for resources managing tags manually.
*  **`skipEmptyTags`**: Excludes tests for empty tag values if the service API has a minimum length requirement.

Sources: [internal/generate/tagstests/main.go:400-450](internal/generate/tagstests/main.go#L400-L450)

### Test Generation Workflow

```mermaid
sequenceDiagram
    participant G as Generator
    participant V as Visitor
    participant F as File System
    G->>F: Scan Directory (.)
    F-->>V: Go Source Files
    V->>V: Process Annotations (@Tags)
    V->>G: Resource Metadata
    G->>F: Write _tags_gen_test.go
    G->>F: Write testdata/main_gen.tf
```

This sequence illustrates how the tagging test suite is automatically expanded when new resources are added.

Sources: [internal/generate/tagstests/main.go:55-100](internal/generate/tagstests/main.go#L55-L100)

## Implementation in Services
Services like SageMaker and Kendra integrate the tagging engine by calling standard utility functions during CRUD operations.

1.  **Schema Hook**: The resource schema includes `names.AttrTags` and `names.AttrTagsAll`.
2.  **Creation**: During the Create call, `getTagsIn(ctx)` retrieves the combined tag map.
3.  **Reading**: The `Read` operation flattens tags returned from the AWS API back into the Terraform state.

Sources: [internal/service/sagemaker/flow_definition.go:191-192](internal/service/sagemaker/flow_definition.go#L191-L192), [internal/service/sagemaker/flow_definition.go:207](internal/service/sagemaker/flow_definition.go#L207)

## Summary
The Resource Tagging Engine abstracts the complexity of AWS tagging APIs. It ensures that features like "Default Tags" work across all supported services while providing developers with automation tools to maintain high test coverage with minimal manual effort.
