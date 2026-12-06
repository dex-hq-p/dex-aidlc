---
id: domain:benefit
title: Benefit
entity_type: domain
status: draft
owner: TBD
last_verified: null
sources: []
---

# Domain Context: Benefit

## 1. Overview

Provides employee benefit packages. Per design notes, requests enter from Aggregation (BFF). Verify actual flows and API contracts in the implementation repositories.

## 2. Sub-benefits

- [Coupon](./sub-benefits/coupon/CONTEXT.md): discount codes / vouchers.
- [Birth](./sub-benefits/birth/CONTEXT.md): childbirth allowance.
- [Family-event](./sub-benefits/family-event/CONTEXT.md): marriage and bereavement benefits.
- [Childcare](./sub-benefits/childcare/CONTEXT.md): childcare allowance.

## 3. General Rules

- Per design notes: employees on probation are ineligible for benefits.
- Details: [domain-rules.md](./domain-rules.md).

## 4. Dependencies

- See [dependencies.md](./dependencies.md); verify exact contracts against active source code and APIs.
