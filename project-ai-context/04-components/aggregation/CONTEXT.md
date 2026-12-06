---
id: component:aggregation
title: Aggregation (BFF)
entity_type: service
status: draft
owner: TBD
last_verified: null
sources: []
---

# Service Context: Aggregation (BFF)

## 1. Role

Orchestrates data across domains (e.g., Benefit, Wage, Authen) for Frontend consumers. Verify exact dependencies and response contracts in source code.

## 2. Boundaries

- **Allowed:** Call domain APIs, aggregate/merge payloads, format dates, and compute display totals without altering domain semantics.
- **Prohibited:** Owning core business decisions (e.g., never compute coupon rules in BFF; delegate to the Benefit domain).

## 3. Detailed Docs

- API calls, timeouts, retries, and fallbacks: [orchestration-rules.md](./orchestration-rules.md).
- Payload merging and DTO formatting: [aggregation-logic.md](./aggregation-logic.md).
