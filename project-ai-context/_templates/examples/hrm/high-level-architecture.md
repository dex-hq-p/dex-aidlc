# Illustrative HRM High-Level Architecture

> **ILLUSTRATIVE ONLY**

```mermaid
flowchart LR
    Client[HRM Client]
    Ingress[Nginx Ingress]
    Gateway[API Gateway]
    Aggregation[Aggregation/BFF]
    Employee[Employee Service]
    Benefit[Benefit Service]
    Organization[Organization Service]
    EmployeeDB[(Employee PostgreSQL)]
    BenefitDB[(Benefit PostgreSQL)]
    OrganizationDB[(Organization PostgreSQL)]
    Kafka[(Kafka)]
    Library[Shared Library]
    K8s[Kubernetes]

    Client --> Ingress --> Gateway --> Aggregation
    Aggregation -->|REST| Employee
    Aggregation -->|REST| Benefit
    Aggregation -->|REST| Organization
    Employee --> EmployeeDB
    Benefit --> BenefitDB
    Organization --> OrganizationDB
    Employee <-->|events| Kafka
    Benefit <-->|events| Kafka
    Library -. build-time dependency .-> Aggregation
    Library -. build-time dependency .-> Employee
    Library -. build-time dependency .-> Benefit
    Library -. build-time dependency .-> Organization
    Gateway -->|deployment| K8s
    Aggregation -->|deployment| K8s
    Employee -->|deployment| K8s
    Benefit -->|deployment| K8s
    Organization -->|deployment| K8s
```
