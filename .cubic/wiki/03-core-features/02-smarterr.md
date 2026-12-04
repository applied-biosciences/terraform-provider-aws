---
title: "Error Handling with SmartErr"
wiki_page_id: "smarterr"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/smerr/smarterr.go](internal/smerr/smarterr.go)
- [.agents/skills/smarterr/SKILL.md](.agents/skills/smarterr/SKILL.md)
- [internal/errs/errs.go](internal/errs/errs.go)
- [AGENTS.md](AGENTS.md)
- [internal/service/appflow/flow.go](internal/service/appflow/flow.go)
</details>

# Error Handling with SmartErr

SmartErr is the primary error handling utility in the Terraform AWS Provider. It provides a structured way to handle and wrap errors, specifically optimized for working with AWS SDK for Go v2 and Terraform's diagnostic systems.

This system replaces legacy error handling patterns and is a non-negotiable convention for all code within the `internal/` directory. SmartErr ensures that errors are actionable, properly typed, and consistent across different AWS services.
Sources: [AGENTS.md:143](AGENTS.md#L143), [.agents/skills/smarterr/SKILL.md](.agents/skills/smarterr/SKILL.md)

## SmartErr Architecture and Core Components

SmartErr centers on the `smerr` package, which provides utilities for creating, wrapping, and identifying specific error types. It acts as a bridge between the raw errors returned by the AWS SDK and the diagnostic information Terraform requires.

### Key Logic and Flow
SmartErr logic typically follows a pattern of intercepting an error from an AWS API call, checking its type or code, and then either wrapping it for more context or returning a specific sentinel error.

```mermaid
flowchart TD
    A[AWS SDK Call] --> B{Error Returned?}
    B -- No --> C[Continue Process]
    B -- Yes --> D[smerr Assessment]
    D --> E{Is Specific Error?}
    E -- Resource Missing --> F[Wrap as NotFound]
    E -- Permission Denied --> G[Wrap as Unauthorized]
    E -- Generic --> H[Standard smerr Wrap]
    F & G & H --> I[Return to Terraform]
```

The diagram shows the flow from an initial AWS SDK call through the SmartErr assessment logic to the final return to the Terraform framework.
Sources: [internal/smerr/smarterr.go](internal/smerr/smarterr.go), [.agents/skills/smarterr/SKILL.md](.agents/skills/smarterr/SKILL.md)

### Core Functions and Utilities
The `smerr` package implements several key functions for error manipulation:

| Function | Purpose |
| --- | --- |
| `Wrap(err error)` | Wraps an existing error with additional context without losing the original error type. |
| `Is(err error, target error)` | Reports whether any error in the error's tree matches the target. |
| `As(err error, target any)` | Finds the first error in the error's tree that matches the target. |

Sources: [internal/smerr/smarterr.go](internal/smerr/smarterr.go)

## Integration with AWS SDK for Go v2

SmartErr is specifically designed to handle the error types returned by the AWS SDK for Go v2. It includes helpers to detect common AWS exceptions like `ResourceNotFoundException`.

### Error Identification
The system uses generic-based checks to identify specific AWS error types. This allows the provider to handle service-specific exceptions gracefully. For example, in resource deletion logic, SmartErr is used to check if a resource already disappeared before reporting an error.

```go
_, err := conn.DeleteFlow(ctx, &input)

if errs.IsA[*types.ResourceNotFoundException](err) {
    return diags
}
```

Sources: [internal/service/appflow/flow.go:1022-1028](internal/service/appflow/flow.go#L1022-L1028), [internal/errs/errs.go](internal/errs/errs.go)

## Error Handling in Resource CRUD

SmartErr is used throughout the resource lifecycle (Create, Read, Update, Delete) to ensure that Terraform state stays in sync with actual AWS resources.

### Read Logic and Missing Resources
During the `Read` operation, if SmartErr or associated retry logic detects that a resource is missing, the provider must remove it from the Terraform state.

```mermaid
sequenceDiagram
    participant T as Terraform
    participant P as Provider (SmartErr)
    participant A as AWS API
    T->>P: Read Resource
    P->>A: DescribeResource
    A-->>P: error: ResourceNotFound
    Note over P: smerr identifies NotFound
    P->>T: d.SetId("") (Remove from State)
    P-->>T: Return success/no error
```

The sequence diagram illustrates how SmartErr facilitates the "NotFound -> remove from state" pattern required for Terraform resources.
Sources: [AGENTS.md:162-171](AGENTS.md#L162-L171), [internal/service/appflow/flow.go:985-992](internal/service/appflow/flow.go#L985-L992)

### Delete Operations
In `Delete` operations, SmartErr checks for "already deleted" states. If the AWS API returns a `ResourceNotFoundException` during a delete attempt, SmartErr identifies this as a success case rather than a failure, preventing unnecessary error messages when a resource is already gone.
Sources: [internal/service/appflow/flow.go:1026-1028](internal/service/appflow/flow.go#L1026-L1028)

## Implementation Guidelines

The repository enforces strict rules for using SmartErr:
1. **Load Skills**: Developers should load the `smarterr` skill before editing files.
2. **Return Early**: Functions should return immediately upon encountering a fatal error identified by SmartErr.
3. **No Accumulation**: Do not accumulate diagnostics past the first fatal error identified.
4. **Retry Integration**: SmartErr often works in tandem with the `retry` package to distinguish between transient network errors and permanent AWS exceptions.

Sources: [AGENTS.md:143-145](AGENTS.md#L143-L145), [.agents/skills/smarterr/SKILL.md](.agents/skills/smarterr/SKILL.md)

## Conclusion

SmartErr provides the standard for error handling within the Terraform AWS Provider. By wrapping AWS SDK errors and providing clean interfaces for type checking, it enables consistent resource lifecycle management and ensures that end users receive accurate, actionable information when infrastructure operations fail.
