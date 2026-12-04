---
title: "Custom Plan Modifiers"
wiki_page_id: "plan-modifiers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/framework/planmodifiers/emptied.go](internal/framework/planmodifiers/emptied.go)
- [internal/service/sagemaker/hyper_parameter_tuning_job.go](internal/service/sagemaker/hyper_parameter_tuning_job.go)
- [internal/service/kafka/channel.go](internal/service/kafka/channel.go)
- [internal/service/bedrockagentcore/memory_strategy.go](internal/service/bedrockagentcore/memory_strategy.go)
- [internal/service/cloudfront/multitenant_distribution.go](internal/service/cloudfront/multitenant_distribution.go)
- [internal/service/bedrock/guardrail.go](internal/service/bedrock/guardrail.go)
</details>

# Custom Plan Modifiers

Custom Plan Modifiers allow the Terraform AWS Provider to adjust the planned state of resource attributes before the plan is finalized. They manage how attributes transition between the configuration, state, and the proposed plan, particularly for handling server-side computed values and resource replacement requirements.

Sources: [internal/service/sagemaker/hyper_parameter_tuning_job.go:102-115](internal/service/sagemaker/hyper_parameter_tuning_job.go#L102-L115), [internal/service/kafka/channel.go:129-140](internal/service/kafka/channel.go#L129-L140)

## Core Functionality

Plan modifiers implement logic to determine if an attribute change requires a resource replacement or if a value should be carried over from the existing state. The Terraform Plugin Framework uses these modifiers during the `PlanResourceChange` phase.

### Common Modifier Types

The provider utilizes several standard and custom modifiers to handle different data types and lifecycle requirements.

| Modifier | Purpose |
| :--- | :--- |
| `RequiresReplace()` | Forces resource destruction and recreation if the attribute value changes. |
| `UseStateForUnknown()` | Copies the existing state value into the plan if the value is unknown (null) in the configuration. |
| `RequiresReplaceIfConfigured()` | Only triggers replacement if the user has explicitly set a value in the configuration. |
| `UseNonNullStateForUnknown()` | Specifically ensures a non-null state value is preserved when the plan is unknown. |

Sources: [internal/service/sagemaker/hyper_parameter_tuning_job.go:120-130](internal/service/sagemaker/hyper_parameter_tuning_job.go#L120-L130), [internal/service/kafka/channel.go:133-145](internal/service/kafka/channel.go#L133-L145), [internal/service/cloudfront/multitenant_distribution.go:110-120](internal/service/cloudfront/multitenant_distribution.go#L110-L120)

## Lifecycle Logic Flow

When Terraform generates a plan, custom plan modifiers evaluate the difference between the prior state and the proposed configuration.

```mermaid
flowchart TD
    Start[Plan Generation] --> ConfigCheck{Value in Config?}
    ConfigCheck -- Yes --> ChangeCheck{Value Changed?}
    ConfigCheck -- No --> StateCheck{Value in State?}
    
    ChangeCheck -- Yes --> ModAction[Apply Modifier Logic]
    ChangeCheck -- No --> Keep[Keep Planned Value]
    
    StateCheck -- Yes --> UseState[UseStateForUnknown Logic]
    StateCheck -- No --> Computed[Server Computed / Null]
    
    ModAction --> Replace{RequiresReplace?}
    Replace -- Yes --> ForceNew[Mark Resource for Replacement]
    Replace -- No --> UpdateInPlace[Update In-Place]
```

This diagram shows the decision process plan modifiers follow to determine attribute status.
Sources: [internal/service/sagemaker/hyper_parameter_tuning_job.go:102-130](internal/service/sagemaker/hyper_parameter_tuning_job.go#L102-L130), [internal/service/kafka/channel.go:140-155](internal/service/kafka/channel.go#L140-L155)

## Specialized Behavior Modifiers

### Requires Replace if Emptied
This specific logic ensures that if a block or list is completely removed from a configuration (emptied), the resource is marked for replacement. This is critical for AWS APIs that do not support "clearing" a field once it has been populated.

Sources: [internal/framework/planmodifiers/emptied.go](internal/framework/planmodifiers/emptied.go), [internal/service/bedrockagentcore/memory_strategy.go:167-175](internal/service/bedrockagentcore/memory_strategy.go#L167-L175)

### Default Value From Path
Used to synchronize two attributes within a resource. For example, if one attribute is deprecated, the plan modifier can ensure the new attribute inherits the value of the old one during the planning phase to maintain backward compatibility.

Sources: [internal/service/bedrockagentcore/memory_strategy.go:117-125](internal/service/bedrockagentcore/memory_strategy.go#L117-L125)

### Force New logic in SageMaker
SageMaker resources frequently use `RequiresReplace()` on naming and configuration attributes because the underlying AWS API does not allow modifications to an active job.

```go
names.AttrName: schema.StringAttribute{
    Required: true,
    Validators: []validator.String{
        stringvalidator.RegexMatches(regexache.MustCompile(`^[a-zA-Z0-9](-*[a-zA-Z0-9]){0,31}$`), "must be 1-32 characters long"),
    },
    PlanModifiers: []planmodifier.String{
        stringplanmodifier.RequiresReplace(),
    },
},
```

Sources: [internal/service/sagemaker/hyper_parameter_tuning_job.go:102-110](internal/service/sagemaker/hyper_parameter_tuning_job.go#L102-L110)

## Implementation in Resource Schemas

Plan modifiers are assigned directly to attributes in the `Schema` function of a resource.

### Configuration Example: Kafka Channel
The MSK Channel resource uses `UseStateForUnknown()` for the `destination_type` attribute. This allows the provider to display the current type (computed by AWS) in the plan without the user needing to define it in HCL.

Sources: [internal/service/kafka/channel.go:120-125](internal/service/kafka/channel.go#L120-L125)

### Configuration Example: CloudFront Distribution
Multi-tenant distributions use `RequiresReplaceIfConfigured()` for `compression_type`. This avoids unnecessary resource replacements when the server returns a default value that wasn't explicitly defined in the configuration.

Sources: [internal/service/cloudfront/multitenant_distribution.go:130-145](internal/service/cloudfront/multitenant_distribution.go#L130-L145)

## Sequence of Modifier Execution

The following sequence illustrates how the framework interacts with a custom plan modifier during the lifecycle of a resource change.

```mermaid
sequenceDiagram
    participant T as Terraform Core
    participant F as Plugin Framework
    participant M as Plan Modifier
    participant S as Resource State

    T->>F: Request Plan (PriorState, Config)
    F->>M: PlanString(ctx, req, resp)
    M->>S: Access Prior State Value
    alt Value changed and RequiresReplace
        M-->>F: Set RequiresReplace = true
    else Value null in Config and UseStateForUnknown
        M-->>F: Copy Prior State to Plan
    end
    F-->>T: Return Final Proposed Plan
```

This sequence shows the interaction between Terraform core and the custom logic residing in modifiers.
Sources: [internal/service/sagemaker/hyper_parameter_tuning_job.go:102-115](internal/service/sagemaker/hyper_parameter_tuning_job.go#L102-L115), [internal/service/cloudfront/multitenant_distribution.go:110-120](internal/service/cloudfront/multitenant_distribution.go#L110-L120)

## Summary

Custom Plan Modifiers are essential for aligning Terraform's declarative model with the imperative nature of AWS APIs. By utilizing `RequiresReplace`, `UseStateForUnknown`, and specialized "emptied" modifiers, the provider accurately reflects whether an AWS resource can be updated in-place or must be recreated, while ensuring server-computed values are preserved across plan cycles.
