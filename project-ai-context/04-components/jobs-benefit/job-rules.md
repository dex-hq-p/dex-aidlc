# Job Rules: Jobs-Benefit

## ExpireCouponJob

- Design notes state daily expiration scan at 00:00.
- Verify timezone, expiration criteria, status updates, and rerun behavior before editing.
- Read [Coupon rules](../../03-domains/benefit/sub-benefits/coupon/rules.md).

## MonthlyChildcareJob

- Design notes state 1st-of-month execution to calculate childcare allowances.
- Verify timezone, billing cycle, eligibility, duplicate-calculation prevention, and partial failure handling.
- Read [Childcare rules](../../03-domains/benefit/sub-benefits/childcare/rules.md).

## General Operations

- Verify idempotency, retry, logging, and alerting from code/config.
- Never rerun production batch jobs or mutate production data outside approved operational procedures.
