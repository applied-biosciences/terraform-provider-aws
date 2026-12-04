---
title: "Custom Validators"
wiki_page_id: "custom-validators"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/framework/validators/README.md](internal/framework/validators/README.md)
- [internal/service/iam/validate_framework.go](internal/service/iam/validate_framework.go)
- [internal/service/bedrockagent/data_source.go](internal/service/bedrockagent/data_source.go)
- [internal/service/bedrockagentcore/harness.go](internal/service/bedrockagentcore/harness.go)
- [internal/service/bedrock/evaluation_job.go](internal/service/bedrock/evaluation_job.go)
- [internal/service/appflow/flow.go](internal/service/appflow/flow.go)
</details>

# Custom Validators

Custom Validators enforce specific data integrity rules for AWS resource attributes beyond standard type checking. The project utilizes these validators within the Terraform Plugin Framework and the legacy SDKv2 to ensure configuration values meet AWS API constraints before transmission. 

Sources: [internal/framework/validators/README.md:6](internal/framework/validators/README.md#L6), [internal/service/iam/validate_framework.go:12-17](internal/service/iam/validate_framework.go#L12-L17)

## Framework Validator Architecture

The Terraform Plugin Framework uses specialized validator structures that implement interfaces such as `validator.String` or `validator.Object`. These validators allow the provider to intercept the plan phase and return detailed diagnostics if the user configuration is invalid.

Sources: [internal/service/iam/validate_framework.go:19-70](internal/service/iam/validate_framework.go#L19-L70), [internal/service/bedrockagent/data_source.go:143-162](internal/service/bedrockagent/data_source.go#L143-L162)

### String Validators
String validators check for patterns, lengths, and specific character constraints. For example, IAM policy paths must follow strict slash conventions.

- **Path Slashes**: `pathBeginsAndEndsWithSlashValidator` validates that a string starts and ends with a forward slash.
- **Consecutive Slashes**: `pathContainsNoConsecutiveSlashesValidator` ensures a string does not contain `//`.
- **Discriminators**: `tfstringvalidator.DiscriminatorRequires` enforces that specific configuration blocks are present based on the value of a "type" or "strategy" attribute.

Sources: [internal/service/iam/validate_framework.go:21-70](internal/service/iam/validate_framework.go#L21-L70), [internal/service/bedrockagent/data_source.go:155-162](internal/service/bedrockagent/data_source.go#L155-L162)

### Object and Block Validators
Object validators manage relationships between multiple attributes within a nested structure.

- **Exclusivity**: `tfobjectvalidator.ExactlyOneOfChildren` and `tfobjectvalidator.AtMostOneOfChildren` ensure that conflicting configuration options are not provided simultaneously.
- **Contextual Requirements**: `listvalidator.ConflictsWith` prevents the use of specific blocks when another block is defined.

Sources: [internal/service/bedrockagentcore/harness.go:128-132](internal/service/bedrockagentcore/harness.go#L128-L132), [internal/service/bedrockagent/data_source.go:143-150](internal/service/bedrockagent/data_source.go#L143-L150), [internal/service/bedrockagent/data_source.go:640-645](internal/service/bedrockagent/data_source.go#L640-L645)

## Validation logic flow

The following diagram illustrates how the Terraform Plugin Framework executes custom validation during the resource lifecycle.

```mermaid
flowchart TD
    A[User HCL Config] --> B{Plan Phase}
    B --> C[Framework Schema Check]
    C --> D[Custom Attribute Validators]
    D --> E{Validation Pass?}
    E -- No --> F[Append Diagnostics/Errors]
    E -- Yes --> G[Proceed to Resource Plan]
    F --> H[Return Error to User]
```

The diagram shows the sequence from configuration input to diagnostic return.

## Key Validator Implementations

| Validator Name | Applied To | Logic Description |
| :--- | :--- | :--- |
| `pathBeginsAndEndsWithSlashValidator` | String | Appends diagnostic if value does not start and end with `/`. |
| `pathContainsNoConsecutiveSlashesValidator` | String | Prohibits the sequence `//` in paths. |
| `DiscriminatorRequires` | String | Uses a map to require specific path expressions based on an enum value. |
| `ExactlyOneOfChildren` | Object/Block | Requires exactly one child attribute to be populated. |
| `AtMostOneOfChildren` | Object/Block | Limits population to zero or one child attribute. |

Sources: [internal/service/iam/validate_framework.go:21-70](internal/service/iam/validate_framework.go#L21-L70), [internal/service/bedrockagent/data_source.go:143-162](internal/service/bedrockagent/data_source.go#L143-L162), [internal/service/bedrockagentcore/harness.go:128-132](internal/service/bedrockagentcore/harness.go#L128-L132)

## Implementation Example: IAM Path Validation

The IAM service uses a combination of built-in and custom validators to enforce path standards.

```go
var validPolicyPathFramework = stringvalidator.All([]validator.String{
	stringvalidator.LengthBetween(1, 512),
	pathBeginsAndEndsWithSlashValidator{},
	pathContainsNoConsecutiveSlashesValidator{},
	stringvalidator.RegexMatches(regexache.MustCompile(`^[A-Za-z0-9\.,\+@=_/-]*$`), "value must contain uppercase or lowercase alphanumeric characters..."),
}...)
```

Sources: [internal/service/iam/validate_framework.go:12-17](internal/service/iam/validate_framework.go#L12-L17)

### Implementation of `pathContainsNoConsecutiveSlashesValidator`
This validator inspects the string value for the forbidden `//` sequence.

```go
func (v pathContainsNoConsecutiveSlashesValidator) ValidateString(ctx context.Context, request validator.StringRequest, response *validator.StringResponse) {
	if request.ConfigValue.IsNull() || request.ConfigValue.IsUnknown() {
		return
	}

	value := request.ConfigValue.ValueString()

	if strings.Contains(value, "//") {
		response.Diagnostics.Append(validatordiag.InvalidAttributeValueDiagnostic(
			request.Path,
			v.Description(ctx),
			value,
		))
	}
}
```

Sources: [internal/service/iam/validate_framework.go:58-70](internal/service/iam/validate_framework.go#L58-L70)

## Legacy SDKv2 Validation

The project also maintains legacy validators using `ValidateFunc` and `ValidateDiagFunc`. These functions typically use regular expressions or helper functions from the `verify` and `validation` packages.

- **Regex Validation**: `validation.StringMatch` verifies strings against complex patterns, such as S3 URIs or ARN formats.
- **Length Constraints**: `validation.StringLenBetween` sets minimum and maximum character limits.
- **Mutual Exclusion**: `RequiredWith` ensures interdependent attributes are supplied together.

Sources: [internal/service/appflow/flow.go:45-75](internal/service/appflow/flow.go#L45-L75), [internal/service/sagemaker/space.go:61-70](internal/service/sagemaker/space.go#L61-L70), [internal/service/appflow/flow.go:1330-1340](internal/service/appflow/flow.go#L1330-L1340)

Custom validators allow the provider to maintain high data quality and provide immediate feedback to users, reducing failed AWS API calls due to malformed input.
