---
title: "Terraform State Migration"
wiki_page_id: "state-migration"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [internal/service/elasticache/replication_group.go](internal/service/elasticache/replication_group.go)
- [mkdocs.yml](mkdocs.yml)
- [infrastructure/repository/labels-workflow.tf](infrastructure/repository/labels-workflow.tf)
- [internal/service/workmail/domain_identity_gen_test.go](internal/service/workmail/domain_identity_gen_test.go)
</details>

# Terraform State Migration

Terraform State Migration encompasses the processes and tools used to transition AWS provider resources between different schema versions and Terraform plugin frameworks. This system ensures that infrastructure managed by older versions of the provider remains compatible with newer logic, specifically when moving from the Legacy SDKv2 to the modern Plugin Framework.

The provider manages these transitions through `StateUpgraders` for version-to-version changes and specialized import logic for framework-level migrations. This architectural approach prevents breaking changes when attributes are renamed, defaults are removed, or data structures are refactored.

## Framework Migration Architecture

The provider utilizes a dual-framework architecture, concurrently supporting the Terraform Plugin SDKv2 and the Terraform Plugin Framework. Migration between these frameworks is a core engineering initiative to adopt newer features like plan modifiers and AutoFlex.

### Dual Framework Support
The provider maintains a "muxed" state where resources from both frameworks coexist. Developers follow specific rules when choosing a framework:
*  **New Resources:** Must use the Terraform Plugin Framework.
*  **Existing Resources:** Use the framework already implemented for that resource.

Sources: [AGENTS.md:120-125](AGENTS.md#L120-L125), [mkdocs.yml:104](mkdocs.yml#L104)

```mermaid
flowchart TD
    Start[Migration Request] --> Type{Resource Type}
    Type -- New --> Framework[Plugin Framework]
    Type -- Existing --> Current{Current Framework}
    Current -- SDKv2 --> SDKv2[Stay on SDKv2]
    Current -- Framework --> Framework
    SDKv2 -.-> Initiative[Future Migration Initiative]
    Initiative --> Framework
```

The diagram shows the logic for selecting the target framework during development and migration tasks.

## State Upgraders and Versioning

Resources implement `StateUpgraders` to handle schema transitions without requiring a resource recreation (ForceNew). This is critical when default values are removed or when attribute behaviors change across provider versions.

### Version Transition Logic
As seen in the `aws_elasticache_replication_group` resource, state versioning tracks the evolution of a resource's schema. The provider defines `SchemaVersion` and a corresponding list of `StateUpgraders` to map older state data to the current schema.

| Version | Context | Migration Action |
| :--- | :--- | :--- |
| 1 | v5.27.0 | Writes default `auth_token_update_strategy` to state to preserve backward compatibility. |
| 2 | v6.0.0 | Removes default `auth_token_update_strategy` when `auth_token` is unset to prevent diffs. |
| 3 | v6.x.x | Current stable schema version for the replication group resource. |

Sources: [internal/service/elasticache/replication_group.go:420-445](internal/service/elasticache/replication_group.go#L420-L445)

### Migration Implementation
The `MigrateState` function serves as a compatibility layer for Terraform 0.12 and later, ensuring that `terraform.InstanceState` is correctly handled during provider initialization.

```go
// Example of state versioning in ElastiCache
SchemaVersion: 3,
StateUpgraders: []schema.StateUpgrader{
    {
        Type:    resourceReplicationGroupConfigV1().CoreConfigSchema().ImpliedType(),
        Upgrade: replicationGroupStateUpgradeFromV1,
        Version: 1,
    },
    {
        Type:    resourceReplicationGroupConfigV2().CoreConfigSchema().ImpliedType(),
        Upgrade: replicationGroupStateUpgradeFromV2,
        Version: 2,
    },
},
```

Sources: [internal/service/elasticache/replication_group.go:420-435](internal/service/elasticache/replication_group.go#L420-L435)

## Resource Identity and Import Migration

Migrating resources into Terraform state via the `import` block or command requires robust identity mapping. The provider uses `Resource Identity` to standardize how resources are identified across framework boundaries.

### Identity Mapping Components
State migration during import relies on several identity attributes to uniquely locate AWS resources:
*  **Account ID:** The AWS account owning the resource.
*  **Region:** The geographic location (supports region overrides).
*  **Service-Specific IDs:** Unique identifiers like `organization_id` or `domain_name`.

Sources: [internal/service/workmail/domain_identity_gen_test.go:45-55](internal/service/workmail/domain_identity_gen_test.go#L45-L55)

```mermaid
sequenceDiagram
    participant T as Terraform CLI
    participant P as AWS Provider
    participant A as AWS API
    T->>P: Import Block (Resource Identity)
    P->>P: Map Identity Attributes (Account, Region, ID)
    P->>A: DescribeResource(mapped_identity)
    A-->>P: Resource Data
    P->>P: AutoFlex Data to Framework Model
    P-->>T: Write to State
```

The sequence diagram illustrates the flow of data during a Resource Identity-based import migration. Sources: [internal/service/workmail/domain_identity_gen_test.go:85-110](internal/service/workmail/domain_identity_gen_test.go#L85-L110)

## Migration Tooling and Workflow

The project provides specialized tools and workflows to facilitate state and framework migrations.

### Automated Scaffolding (skaff)
The `skaff` tool generates boilerplate code for resources, ensuring they adhere to the latest Plugin Framework standards. This reduces manual effort when migrating legacy SDKv2 resources to the newer framework.
Sources: [skalf/list/list.go:1-50](skalf/list/list.go#L1-L50), [mkdocs.yml:102](mkdocs.yml#L102)

### Workflow Labels
The repository uses GitHub labels to track migration progress and technical debt:
*  `aws-sdk-go-migration`: Tracks the transition to AWS SDK for Go v2.
*  `terraform-plugin-migration`: Tracks the transition from SDKv2 to Plugin Framework.
*  `technical-debt`: Identifies areas requiring refactoring to meet modern standards.

Sources: [infrastructure/repository/labels-workflow.tf:20-25](infrastructure/repository/labels-workflow.tf#L20-L25), [infrastructure/repository/labels-workflow.tf:140-150](infrastructure/repository/labels-workflow.tf#L140-L150)

## Summary

Terraform State Migration in the AWS provider is a structured transition from legacy SDKv2 patterns to the Terraform Plugin Framework. By utilizing `StateUpgraders`, `Resource Identity`, and automated tools like `skaff`, the provider maintains stability for existing infrastructure while enabling modern features like Go v2 SDK support and AutoFlex. These migrations ensure that state data remains consistent even as the underlying provider architecture evolves.
