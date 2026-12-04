---
title: "Acceptance Testing Framework"
wiki_page_id: "acctest-framework"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](AGENTS.md)
- [internal/service/codecommit/approval_rule_template_test.go](internal/service/codecommit/approval_rule_template_test.go)
- [internal/service/m2/application_test.go](internal/service/m2/application_test.go)
- [internal/service/ssm/association_test.go](internal/service/ssm/association_test.go)
- [internal/service/quicksight/theme_tags_gen_test.go](internal/service/quicksight/theme_tags_gen_test.go)
- [tools/makelign/README.md](tools/makelign/README.md)
</details>

# Acceptance Testing Framework

The Acceptance Testing Framework provides the infrastructure to verify Terraform AWS Provider resources by executing real AWS API operations. It utilizes the Go standard `testing` package along with the `terraform-plugin-testing` library to manage resource lifecycles, apply configurations, and validate the resulting state against actual AWS cloud infrastructure.

Sources: [AGENTS.md:65-68](AGENTS.md#L65-L68), [internal/service/m2/application_test.go:1-20](internal/service/m2/application_test.go#L1-L20)

## Architecture and Core Components

Acceptance tests are organized by service within the `internal/service/{service}/` directory and follow a naming convention of `{thing}_test.go`. The framework orchestrates a sequence of "Apply" and "Check" phases to ensure data consistency between Terraform state and AWS.

### Test Lifecycle Flow

The following diagram illustrates the execution flow of a standard acceptance test:

```mermaid
flowchart TD
    Start([Start Test]) --> PreCheck[Execute PreCheck]
    PreCheck --> ProviderFactories[Initialize Provider Factories]
    ProviderFactories --> Step1[Apply HCL Configuration]
    Step1 --> VerifyExists[Check Resource Exists via AWS SDK]
    VerifyExists --> VerifyAttrs[Validate State Attributes]
    VerifyAttrs --> StepN[Optional: Update Configuration]
    StepN --> StepVerify[Repeat Verification]
    StepVerify --> Destroy[CheckDestroy: Verify Cleanup]
    Destroy --> End([End Test])
```

The framework starts by validating the testing environment through `PreCheck`, then iteratively applies configurations and verifies the state before ensuring all resources are deleted during the cleanup phase.

Sources: [internal/service/codecommit/approval_rule_template_test.go:27-50](internal/service/codecommit/approval_rule_template_test.go#L27-L50), [internal/service/m2/application_test.go:33-65](internal/service/m2/application_test.go#L33-L65)

### Main Framework Structs

| Component | Description |
| :--- | :--- |
| `resource.TestCase` | The primary test definition containing provider factories, destroy checks, and steps. |
| `resource.TestStep` | A single configuration apply event with associated verification functions. |
| `resource.TestCheckFunc` | A function that interacts with the AWS SDK to verify resource state. |
| `ProtoV5ProviderFactories` | Map of provider factories used to initialize the provider under test. |

Sources: [internal/service/codecommit/approval_rule_template_test.go:30-33](internal/service/codecommit/approval_rule_template_test.go#L30-L33), [internal/service/m2/application_test.go:37-41](internal/service/m2/application_test.go#L37-L41)

## Test Implementation Patterns

Developers implement specific patterns to handle resource creation, updates, and accidental deletion (disappearance).

### Resource Existence Verification
Tests use "Exists" check functions that retrieve provider metadata to access service-specific AWS SDK clients. These functions call the AWS API (e.g., `FindApprovalRuleTemplateByName`) to confirm the resource actually exists in the cloud.

```go
func testAccCheckApprovalRuleTemplateExists(ctx context.Context, t *testing.T, n string) resource.TestCheckFunc {
	return func(s *terraform.State) error {
		rs, ok := s.RootModule().Resources[n]
		if !ok {
			return fmt.Errorf("Not found: %s", n)
		}
		conn := acctest.ProviderMeta(ctx, t).CodeCommitClient(ctx)
		_, err := tfcodecommit.FindApprovalRuleTemplateByName(ctx, conn, rs.Primary.ID)
		return err
	}
}
```

Sources: [internal/service/codecommit/approval_rule_template_test.go:136-150](internal/service/codecommit/approval_rule_template_test.go#L136-L150)

### Disappearance Testing
Disappearance tests verify that Terraform correctly handles resources deleted outside of Terraform. The test applies a configuration, manually deletes the resource using the AWS SDK, and then verifies that a subsequent `plan` shows a "Create" action rather than a "No-op".

Sources: [internal/service/ssm/association_test.go:68-80](internal/service/ssm/association_test.go#L68-L80), [internal/service/m2/application_test.go:121-135](internal/service/m2/application_test.go#L121-L135)

### Tagging Verification
The framework includes specialized support for verifying tags, including `tags_all` and overlapping provider-level tags. Generated tests often use `statecheck` and `plancheck` to ensure tags are correctly identified and applied during creation and updates.

Sources: [internal/service/quicksight/theme_tags_gen_test.go:35-70](internal/service/quicksight/theme_tags_gen_test.go#L35-L70)

## Execution and Tooling

Acceptance tests are executed via the `GNUmakefile` using specific targets.

*  `make t`: Runs acceptance tests.
*  `make testacc`: Comprehensive execution of acceptance tests against real AWS resources.

Note: Running these commands creates actual billing events in the connected AWS account.

Sources: [AGENTS.md:155-156](AGENTS.md#L155-L156), [tools/makelign/README.md:1-15](tools/makelign/README.md#L1-L15)

### Environment Pre-Validation
The `PreCheck` function ensures necessary environment variables are set and that the AWS account has the required services or IAM roles. For example, some tests verify the presence of execution roles before starting.

Sources: [internal/service/m2/application_test.go:222-234](internal/service/m2/application_test.go#L222-L234), [internal/service/ssm/association_test.go:429-441](internal/service/ssm/association_test.go#L429-L441)

## Conclusion

The Acceptance Testing Framework ensures the reliability of the Terraform AWS Provider by enforcing a strict verification cycle involving real-world API calls. By combining `resource.TestCase` structures with robust SDK-based checks, the framework validates both the initial creation of resources and their ongoing management through updates and external state changes.
