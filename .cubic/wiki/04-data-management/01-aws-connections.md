---
title: "AWS API Connection Management"
wiki_page_id: "aws-connections"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [internal/conns/awsclient.go](internal/conns/awsclient.go)
- [internal/conns/config.go](internal/conns/config.go)
- [internal/conns/apicall/apicall.go](internal/conns/apicall/apicall.go)
- [AGENTS.md](AGENTS.md)
- [README.md](README.md)
</details>

# AWS API Connection Management

AWS API Connection Management handles the global state and configuration required for the Terraform AWS Provider to interact with AWS services. It encapsulates provider-level configuration, credentials, and the initialization of service-specific clients.

The system resides primarily within the `internal/conns` package, providing a unified `AWSClient` that manages authenticated sessions and service clients across both the Terraform Plugin SDKv2 and the Terraform Plugin Framework. Sources: [AGENTS.md:73-75](AGENTS.md#L73-L75), [internal/conns/awsclient.go](internal/conns/awsclient.go)

## Provider Configuration and State

The provider stores its global state and configuration in the `internal/conns` directory. This sub-system manages the lifecycle of the connection from initialization through resource CRUD operations. Sources: [AGENTS.md:73-75](AGENTS.md#L73-L75), [internal/conns/config.go](internal/conns/config.go)

### Connection Components

The connection architecture involves several key layers that transition from high-level Terraform configuration to low-level AWS SDK calls.

| Component | Description |
| :--- | :--- |
| `Config` | Holds the raw provider configuration values provided in HCL. |
| `AWSClient` | The primary struct used by resources to access AWS service clients. |
| `apicall` | Utilities for managing individual AWS API requests and interceptors. |

Sources: [internal/conns/config.go](internal/conns/config.go), [internal/conns/awsclient.go](internal/conns/awsclient.go), [internal/conns/apicall/apicall.go](internal/conns/apicall/apicall.go)

### Initialization Flow

When the provider starts, it validates configuration and initializes the client session.

```mermaid
flowchart TD
    Start[Terraform Provider Init] --> Config[Load Provider Config]
    Config --> Validate[Validate Credentials & Region]
    Validate --> ClientInit[Initialize AWSClient]
    ClientInit --> ServiceClients[Cache Service SDK Clients]
    ServiceClients --> Ready[Provider Ready for Resources]
```

The provider initializes the `AWSClient` to store credentials and regional settings used by all managed resources. Sources: [internal/conns/awsclient.go](internal/conns/awsclient.go), [internal/conns/config.go](internal/conns/config.go)

## Client Architecture

The `AWSClient` acts as the central registry for AWS SDK for Go v2 service clients. It ensures that service-specific clients are configured with the correct regional endpoints and authentication headers.

### Client Interaction Sequence

The following diagram illustrates how a resource implementation interacts with the connection management layer to perform an operation.

```mermaid
sequenceDiagram
    participant Resource as Resource Implementation
    participant Client as AWSClient
    participant SDK as AWS SDK v2
    participant AWS as AWS API
    
    Resource->>Client: Request Service Client (e.g., SNSClient)
    Client-->>Resource: Return Configured SDK Client
    Resource->>SDK: Call API Operation (e.g., CreateTopic)
    SDK->>AWS: Authenticated HTTP Request
    AWS-->>SDK: API Response
    SDK-->>Resource: Go Struct Response
```

Resource implementations request specific service clients from the `AWSClient` during execution. Sources: [internal/conns/awsclient.go](internal/conns/awsclient.go), [internal/service/sns/topic_subscription_test.go:497](internal/service/sns/topic_subscription_test.go#L497)

## API Call Management

Individual requests to AWS are managed through the `apicall` package. This layer provides hooks for intercepting requests, which is essential for logging, testing, and debugging provider behavior. Sources: [internal/conns/apicall/apicall.go](internal/conns/apicall/apicall.go), [AGENTS.md:79-82](AGENTS.md#L79-L82)

### Interceptor Support

Interceptors allow the provider to modify or log requests before they reach the AWS wire.

*  **Global Interceptors**: Applied to every call made by the provider.
*  **Service Interceptors**: Specific to an individual AWS service (e.g., S3 or EC2).

Sources: [internal/conns/apicall/apicall.go](internal/conns/apicall/apicall.go), [AGENTS.md:79-82](AGENTS.md#L79-L82)

## Summary

AWS API Connection Management provides a structured way to handle the complexities of AWS authentication and service client lifecycle. By centralizing this logic in `internal/conns`, the provider ensures consistent behavior across hundreds of AWS services and two different Terraform plugin frameworks. Sources: [AGENTS.md:68-75](AGENTS.md#L68-L75), [README.md](README.md)
