# Orchestration Rules: Aggregation

## Dependency Calls

- Design notes suggest calling independent domains in parallel; verify call flows and thread/resource limits in active code before editing.
- Referenced domains: Benefit, Wage, Authen (endpoints/schemas unverified here).

## Timeout, Error & Fallback

- **Timeout:** Verify exact configured timeouts.
- **Retry:** Verify per client and operation type; never retry non-idempotent operations without impact analysis.
- **Fallback:** Verify per dependency; never mask failures as fake success responses.

## Observability

- Preserve distributed traces/logs to pinpoint failing dependencies; never log tokens or PII.
