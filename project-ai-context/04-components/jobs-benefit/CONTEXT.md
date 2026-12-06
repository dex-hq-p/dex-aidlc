---
id: component:jobs-benefit
title: Jobs-Benefit
entity_type: job
domain: domain:benefit
status: draft
owner: TBD
last_verified: null
sources: []
---

# Job Context: Jobs-Benefit

## 1. Role

Executes batch jobs for the Benefit domain. Per design notes, this service exposes no public API; verify against actual implementation.

## 2. Jobs

| Job | Design Schedule | Responsibility |
|---|---|---|
| `ExpireCouponJob` | Daily at 00:00 | Mark expired coupons |
| `MonthlyChildcareJob` | 1st of each month | Calculate monthly childcare allowances |

Verify exact cron schedules, timezone, triggers, and rerun behavior in config/runtime.

## 3. Dependencies & Required Reading

- **Database:** Design notes indicate shared DB with Benefit (schema managed via `flyway-benefit` if separated); verify schema ownership, credentials, and access scope.
- Read [Benefit domain rules](../../03-domains/benefit/domain-rules.md) before modifying logic.
- For childcare tasks, read [Childcare rules](../../03-domains/benefit/sub-benefits/childcare/rules.md).
- For coupon tasks, read [Coupon rules](../../03-domains/benefit/sub-benefits/coupon/rules.md).
