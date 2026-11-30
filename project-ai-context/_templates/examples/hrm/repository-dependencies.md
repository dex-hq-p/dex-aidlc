# Illustrative Repository Dependency View

> **ILLUSTRATIVE ONLY**

```mermaid
flowchart LR
    HRGateway[hrm-gateway]
    HRAggregation[hrm-aggregation]
    EmployeeRepo[employee-service]
    BenefitRepo[benefit-service]
    OrganizationRepo[organization-service]
    Shared[hrm-shared-library]
    OpenAPI[hrm-aggregation-openapi]

    Shared -. build-time dependency .-> HRAggregation
    Shared -. build-time dependency .-> EmployeeRepo
    Shared -. build-time dependency .-> BenefitRepo
    Shared -. build-time dependency .-> OrganizationRepo
    OpenAPI -. defines contract .-> HRAggregation
```
