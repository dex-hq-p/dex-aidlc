# Illustrative Employee Profile Flow

> **ILLUSTRATIVE ONLY**

```mermaid
sequenceDiagram
    actor Employee
    participant Gateway
    participant Aggregation
    participant EmployeeService
    participant OrganizationService
    participant EmployeeDB

    Employee->>Gateway: GET employee profile
    Gateway->>Aggregation: route authorized request
    Aggregation->>EmployeeService: GET /employees/{id}
    Aggregation->>OrganizationService: GET /organization/{id}
    EmployeeService->>EmployeeDB: read profile
    EmployeeDB-->>EmployeeService: profile
    OrganizationService-->>Aggregation: organization context
    EmployeeService-->>Aggregation: employee profile
    Aggregation-->>Gateway: composed response
    Gateway-->>Employee: profile
```
