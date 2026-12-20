---
name: performance-check
description: >
  Analyze API and batch job performance bottlenecks (N+1 queries, memory leaks,
  I/O, lock contention) from metrics, APM traces, logs, or targeted source code.
---

# Performance Check

## 1. Purpose

Diagnose latency and throughput bottlenecks in APIs and batch jobs (`jobs-*`) using real metrics, logs, and code analysis, proposing safe optimizations.

## 2. Scope and Boundaries

### In Scope
- Detect N+1 queries, unbounded loops, memory retention/leaks, and unclosed streams.
- Analyze API latency and batch job runtime (e.g., `jobs-benefit`, `job-attendance`).
- Review APM traces, CloudWatch metrics, or heap summaries provided by engineers.

### Out of Scope
- Running load tests or benchmarks on production.
- Changing infrastructure sizing without SRE approval.

## 3. Inputs and Preconditions

- Target endpoint/class/job, telemetry (APM, logs, CloudWatch, heap summary), and SLO/SLA targets.

## 4. Execution Workflow

### Step 1: Symptom & Bottleneck Classification
Classify CPU-bound, Memory-bound, I/O-bound, or Lock Contention.

### Step 2: Code Inspection
Check Repository loops (N+1), large in-memory collections, unclosed streams, and `@Synchronized` / lock scope.

### Step 3: Root Cause & Confidence
Cite exact `file:line` or SQL query causing latency and state confidence level.

### Step 4: Propose Optimization
Evaluate Redis caching, pagination/chunking, async processing, or DB indexing with memory vs CPU trade-offs.

### Step 5: Safe Verification Plan
Define local/staging benchmark and regression verification.

## 5. Tools and Integrations

- `read`: Source and Spring/DB pool configs; `shell`: safe local benchmarks only.

## 6. Processing Rules and Guidelines

- Never guess bottlenecks without metrics or verified call-path evidence; avoid premature optimization.
- On N+1 -> recommend `JOIN FETCH`, `EntityGraph`, or `sql-optimization`.
- On full-table in-RAM batch loads -> recommend chunk-based processing / pagination.

## 7. Output and Artifacts

- Report (`Symptom -> Root Cause -> Proposal -> Verification`) with expected metric deltas (saved to `output/<TASK-ID>/performance-report.md` or `output/_adhoc/performance-report.md` when file output is requested).

## 8. Quality and Validation

- [ ] Every bottleneck backed by code/log evidence; business output semantics preserved.

## 9. Constraints and Safety

- Never run stress tests against production; preserve data integrity.

## 10. Completion Criteria

Primary bottleneck identified with an actionable, approved fix plan.

## 11. References and Resources

- [spring-boot-conventions.md](../../steering/spring-boot-conventions.md)
- [code-quality-standards.md](../../steering/code-quality-standards.md)
