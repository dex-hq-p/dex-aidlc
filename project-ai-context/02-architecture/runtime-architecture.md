# Runtime Architecture

## Requirements

Document runtime behavior using evidence from:

- Kubernetes manifests;
- ingress configuration;
- service discovery;
- application configuration;
- REST controllers and clients;
- event producers and consumers;
- datasource configuration;
- approved operational records.

## Standard request flow

```mermaid
sequenceDiagram
    actor Client
    participant Ingress
    participant Gateway
    participant Aggregation
    participant Domain
    participant Database

    Client->>Ingress: HTTP request
    Ingress->>Gateway: routed request
    Gateway->>Aggregation: routed/authorized request
    Aggregation->>Domain: REST request
    Domain->>Database: persistence operation
    Database-->>Domain: result
    Domain-->>Aggregation: response
    Aggregation-->>Gateway: composed response
    Gateway-->>Ingress: response
    Ingress-->>Client: response
```

Mark each arrow with repository and implementation evidence before publication.
