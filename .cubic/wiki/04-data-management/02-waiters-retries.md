---
title: "State Change Waiters & Retries"
wiki_page_id: "waiters-retries"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/retry/state.go](internal/retry/state.go)
- [internal/service/sagemaker/wait.go](internal/service/sagemaker/wait.go)
- [internal/service/sagemaker/status.go](internal/service/sagemaker/status.go)
- [internal/service/lambda/event_source_mapping_test.go](internal/service/lambda/event_source_mapping_test.go)
- [AGENTS.md](AGENTS.md)
</details>

# State Change Waiters & Retries

State Change Waiters and Retries manage asynchronous resource transitions in the Terraform AWS Provider. They ensure that operations such as resource creation, updates, and deletions reach a stable, terminal state before Terraform continues execution. This system handles the eventual consistency and delayed provisioning common in AWS API operations.

The provider implements these mechanisms using the `internal/retry` package, specifically via `StateChangeConf` structures. These structures define how to poll an API, identify valid intermediate states, and recognize successful or failed final states.

Sources: [internal/retry/state.go](internal/retry/state.go), [AGENTS.md:126-128](AGENTS.md#L126-L128)

## Core Architecture and Components

The system relies on polling logic that periodically checks the status of a resource. The primary actor is the `StateChangeConf` struct, which orchestrates the polling loop.

### StateChangeConf Configuration
The `StateChangeConf` struct contains the parameters required to monitor a state transition.

| Parameter | Type | Description |
|---|---|---|
| `Pending` | `[]string` | A list of states that indicate the transition is still in progress. |
| `Target` | `[]string` | A list of states that indicate a successful transition. |
| `Refresh` | `StateRefreshFunc` | A function that fetches the current status of the resource. |
| `Timeout` | `time.Duration` | The maximum time allowed for the transition to complete. |
| `MinTimeout` | `time.Duration` | The minimum amount of time to wait between checks. |
| `Delay` | `time.Duration` | Initial delay before the first status check. |
| `ContinuousTargetOccurence` | `int` | Number of consecutive Target state matches required before finishing. |

Sources: [internal/retry/state.go:19-40](internal/retry/state.go#L19-L40), [internal/service/sagemaker/wait.go:42-50](internal/service/sagemaker/wait.go#L42-L50)

### StateRefreshFunc Logic
The `StateRefreshFunc` is a callback that returns the current state of a resource. It returns a result object, a state string, and any errors encountered during the refresh. If a resource is not found (deleted), it typically returns an empty string as the state.

Sources: [internal/service/sagemaker/status.go:12-25](internal/service/sagemaker/status.go#L12-L25), [internal/retry/state.go:13-14](internal/retry/state.go#L13-L14)

## Data Flow and Transitions

The following diagram illustrates how the `StateChangeConf` logic processes state transitions during a wait operation.

```mermaid
flowchart TD
    Start([Start Wait]) --> Delay[Initial Delay]
    Delay --> Refresh[Call Refresh Function]
    Refresh --> CheckErr{Error?}
    CheckErr -- Yes --> HandleErr[Set Last Error]
    HandleErr --> CheckTimeout{Timed Out?}
    CheckErr -- No --> CheckTarget{State in Target?}
    
    CheckTarget -- Yes --> Continuous{Matches >= Occurence?}
    Continuous -- No --> Increment[Increment Match Count]
    Increment --> Sleep[Sleep Before Next Poll]
    Continuous -- Yes --> Success([Success])
    
    CheckTarget -- No --> CheckPending{State in Pending?}
    CheckPending -- Yes --> Sleep
    CheckPending -- No --> Failure([Return Error])
    
    Sleep --> CheckTimeout
    CheckTimeout -- Yes --> TimeoutErr([Timeout Error])
    CheckTimeout -- No --> Refresh
```

The logic differentiates between "Pending" states (continuing), "Target" states (finished), and unexpected states (immediate failure).

Sources: [internal/retry/state.go:42-120](internal/retry/state.go#L42-L120), [internal/service/sagemaker/wait.go:52-60](internal/service/sagemaker/wait.go#L52-L60)

## Sagemaker Implementation Examples

Sagemaker resources use various timeout constants and specific status mapping functions to implement waiters.

### Timeout Constants
Specific timeouts are defined based on resource complexity.
- `notebookInstanceInServiceTimeout`: 60 minutes
- `mlflowTrackingServerTimeout`: 45 minutes
- `featureGroupCreatedTimeout`: 20 minutes
- `flowDefinitionActiveTimeout`: 2 minutes

Sources: [internal/service/sagemaker/wait.go:16-40](internal/service/sagemaker/wait.go#L16-L40)

### Polling Implementation
A typical Sagemaker waiter implementation initializes `StateChangeConf` with specific AWS SDK types.

```go
func waitNotebookInstanceInService(ctx context.Context, conn *sagemaker.Client, notebookName string) error {
	stateConf := &retry.StateChangeConf{
		Pending: enum.Slice(
			notebookInstanceStatusNotFound,
			awstypes.NotebookInstanceStatusUpdating,
			awstypes.NotebookInstanceStatusPending,
			awstypes.NotebookInstanceStatusStopped,
		),
		Target:  enum.Slice(awstypes.NotebookInstanceStatusInService),
		Refresh: statusNotebookInstance(conn, notebookName),
		Timeout: notebookInstanceInServiceTimeout,
	}

	outputRaw, err := stateConf.WaitForStateContext(ctx)
    // Error handling and failure reason processing...
}
```

Sources: [internal/service/sagemaker/wait.go:42-53](internal/service/sagemaker/wait.go#L42-L53)

## Error Handling and Retries in Tests

In acceptance tests, `tfresource.Retry` is used to handle eventual consistency when the AWS API may return `ResourceInUseException` or when a state has not yet propagated.

```mermaid
sequenceDiagram
    participant Test as "Acceptance Test"
    participant API as "AWS API"
    participant Wait as "tfresource.Retry"
    
    Test->>Wait: Call Retry (Timeout 10m)
    loop Polling
        Wait->>API: Update Resource
        API-->>Wait: Error: ResourceInUse
        Note over Wait: Identify RetryableError
        Wait->>Wait: Sleep
        Wait->>API: Update Resource
        API-->>Wait: Success
    end
    Wait-->>Test: Complete
```

Sources: [internal/service/lambda/event_source_mapping_test.go:887-909](internal/service/lambda/event_source_mapping_test.go#L887-L909)

## Conclusion

The State Change Waiter system provides a standardized way to handle asynchronous AWS operations. By using `StateChangeConf`, developers can define precise state transitions, handle intermittent API errors, and ensure resources are ready for use. This infrastructure is critical for maintaining stability across the provider's lifecycle operations.
