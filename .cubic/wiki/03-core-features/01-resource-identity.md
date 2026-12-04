---
title: "Resource Identity Management"
wiki_page_id: "resource-identity"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/generate/identitytests/main.go](internal/generate/identitytests/main.go)
- [AGENTS.md](AGENTS.md)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/ssm/document_identity_gen_test.go](internal/service/ssm/document_identity_gen_test.go)
- [internal/service/datazone/glossary_term_identity_gen_test.go](internal/service/datazone/glossary_term_identity_gen_test.go)
- [internal/service/ssm/document.go](internal/service/ssm/document.go)
</details>

# Resource Identity Management

Resource Identity Management defines a standardized mechanism for identifying, importing, and verifying AWS resources within the Terraform AWS Provider. It ensures that every resource possesses a unique identity comprising attributes like Account ID, Region, and resource-specific identifiers, enabling consistent behavior across the [Dual Framework](#dual-framework) architecture.

Sources: [AGENTS.md:129-140](AGENTS.md#L129-L140), [internal/generate/identitytests/main.go:500-530](internal/generate/identitytests/main.go#L500-L530)

## Architecture and Core Logic

The system relies on code generation and specific Go annotations to enforce identity standards. A specialized generator in `internal/generate/identitytests` scans service packages for resource factory functions decorated with identity-related annotations. These annotations define the format of the Amazon Resource Name (ARN), the primary ID attribute, and whether the resource is global or regional.

Sources: [internal/generate/identitytests/main.go:76-110](internal/generate/identitytests/main.go#L76-L110), [AGENTS.md:188-195](AGENTS.md#L188-L195)

### Identity Data Structures

The generator uses the `ResourceDatum` structure to track the identity characteristics of a resource during the build process.

| Field | Purpose |
| :--- | :--- |
| `ARNFormat` | Specifies the template for constructing the resource's ARN. |
| `IsGlobal` | Indicates if the resource exists at the partition level rather than a specific region. |
| `IDAttrFormat` | Defines the format used for the primary identifier attribute. |
| `IdentityVersions` | Tracks changes to the identity implementation across provider versions. |

Sources: [internal/generate/identitytests/main.go:421-440](internal/generate/identitytests/main.go#L421-L440)

### Processing Flow

The following diagram illustrates how the identity generator processes source files to create automated identity tests:

```mermaid
flowchart TD
    Start[Scan Directory] --> FindFunc[Find Exported Funcs]
    FindFunc --> CheckAnnot[Parse @Identity Annotations]
    CheckAnnot -- Has Identity --> MapData[Map to ResourceDatum]
    MapData --> LoadTmpl[Load Go Test Templates]
    LoadTmpl --> GenTest[Generate *_identity_gen_test.go]
    GenTest --> GenConfig[Generate Terraform Test Data]
    GenConfig --> End[Finish Generation]
```

The generator identifies functions tagged with `@SDKResource` or `@FrameworkResource` and extracts identity metadata to ensure the resource adheres to the expected identity contract.

Sources: [internal/generate/identitytests/main.go:535-650](internal/generate/identitytests/main.go#L535-L650), [internal/service/ssm/document.go:48-52](internal/service/ssm/document.go#L48-L52)

## Identity Annotations

Developers use specific annotations in the Go source code to configure Resource Identity. These annotations inform both the runtime behavior of the resource and the automated test generation.

### Primary Annotations

*  **`@IdentityAttribute`**: Designates a specific schema attribute as the primary identifier (e.g., `name` or `id`).
*  **`@ArnFormat`**: Defines the ARN structure, often including keywords like `attribute` and `global`.
*  **`@Region`**: Configures regional behavior, including `global` flags and `overrideDeprecated` settings for legacy regional support.
*  **`@Testing`**: Provides metadata for test generation, such as `preIdentityVersion` to verify upgrades from older provider versions.

Sources: [internal/generate/identitytests/main.go:577-620](internal/generate/identitytests/main.go#L577-L620), [internal/service/ssm/document.go:51-52](internal/service/ssm/document.go#L51-L52)

### Implementation Example (SSM Document)

The `aws_ssm_document` resource demonstrates a standard identity configuration using these annotations:

```go
// @SDKResource("aws_ssm_document", name="Document")
// @Tags(identifierAttribute="id", resourceType="Document")
// @IdentityAttribute("name")
// @Testing(preIdentityVersion="v6.10.0")
func resourceDocument() *schema.Resource {
    // ...
}
```

Sources: [internal/service/ssm/document.go:48-52](internal/service/ssm/document.go#L48-L52)

## Automated Verification and Testing

The provider ensures identity integrity through generated acceptance tests. These tests verify four critical stages of the resource lifecycle:

1.  **Setup**: Creates the resource and validates that identity attributes (Account ID, Region, Name) are correctly populated in the state.
2.  **Import Command**: Verifies that the resource can be imported using the standard `terraform import` command with a generated ID.
3.  **Import Block (ID)**: Tests the HCL `import` block functionality using the primary ID.
4.  **Import Block (Resource Identity)**: Specifically tests the `import` block using the complex `resource_identity` mapping.

Sources: [internal/service/ssm/document_identity_gen_test.go:30-100](internal/service/ssm/document_identity_gen_test.go#L30-L100), [internal/service/datazone/glossary_term_identity_gen_test.go:35-105](internal/service/datazone/glossary_term_identity_gen_test.go#L35-L105)

### Test Sequence Diagram

This diagram shows the execution flow of a generated identity test for a regional resource:

```mermaid
sequenceDiagram
    participant Test as "Go Test Runner"
    participant TF as "Terraform CLI"
    participant Provider as "AWS Provider"
    participant AWS as "AWS API"

    Test->>TF: Apply (Step 1: Create)
    TF->>Provider: Create Resource
    Provider->>AWS: Create Call
    AWS-->>Provider: Success + ARN
    Provider-->>TF: State Update (Inc. Identity)
    Test->>Test: Check statecheck.ExpectIdentity()
    
    Test->>TF: Import (Step 2: Import ID)
    TF->>Provider: Read Resource
    Provider-->>TF: Attributes Match
    Test->>Test: ImportStateVerify: true

    Test->>TF: Plan (Step 4: Resource Identity)
    TF->>Provider: Resolve Identity
    Provider-->>TF: Plan Matches State
```

Sources: [internal/service/ssm/document_identity_gen_test.go:40-95](internal/service/ssm/document_identity_gen_test.go#L40-L95), [internal/generate/identitytests/main.go:120-150](internal/generate/identitytests/main.go#L120-L150)

## Integration with Provider Personas

Resource identity tasks are managed by specialized personas within the repository workflow.

*  **Skill `resource-identity`**: Provides the step-by-step instructions for adding identity support to a resource.
*  **Persona `@maintainer`**: Responsible for reviewing identity annotations and import-ID handlers to ensure internal quality.
*  **GitHub Label `resource-identity`**: Used to categorize issues and pull requests pertaining to the identity system.

Sources: [AGENTS.md:37-60](AGENTS.md#L37-L60), [infrastructure/repository/labels-workflow.tf:143-146](infrastructure/repository/labels-workflow.tf#L143-L146)

## Summary

Resource Identity Management centralizes the logic for resource identification within the Terraform AWS Provider. By leveraging code generation from Go annotations, the system provides a robust framework for verifying that resources correctly handle Account IDs, Regions, and ARNs. This standardization facilitates reliable resource imports and ensures consistency across the dual-framework architecture used by the project.

Sources: [AGENTS.md:12-25](AGENTS.md#L12-L25), [internal/generate/identitytests/main.go:10-30](internal/generate/identitytests/main.go#L10-L30)
