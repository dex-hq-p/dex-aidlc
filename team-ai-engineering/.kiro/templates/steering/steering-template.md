---
# Select 1 of the 4 Inclusion Modes below and remove the others:

# 1. Always loaded:
# inclusion: always

# 2. File-match loaded:
# inclusion: fileMatch
# fileMatchPattern: "**/*.{extension}"

# 3. Auto-loaded (Kiro matches by name & description):
# inclusion: auto
# name: [steering-name]
# description: [When Kiro should activate this steering file]

# 4. Manual only:
# inclusion: manual

inclusion: always
---

# [Steering Title]

## 1. Purpose

State concisely why this steering file exists and what problem/scope it governs.

## 2. Scope

- **Applies to:** Target modules, services, or agents.
- **Covers:** Languages, frameworks, or file patterns.
- **Excludes:** Explicit out-of-scope areas.
- **Dependencies:** Related steering or `project-ai-context/` docs.

## 3. Context

Provide concise architectural context, tech stack, and constraints (link authoritative docs instead of duplicating them).

## 4. Principles

- **[Principle 1]:** Concise application rule.
- **[Principle 2]:** Concise application rule.

## 5. Rules and Standards

Use RFC 2119 keywords (`MUST`, `MUST NOT`, `SHOULD`, `MAY`):

### 5.1 [Rule Group 1]

- **MUST:** [Mandatory requirement].
- **MUST NOT:** [Prohibited practice].
- **SHOULD:** [Recommended practice].
- **MAY:** [Optional practice].

## 6. Implementation Guidelines

Actionable guidance on patterns, integration, error handling, logging, and performance.

## 7. Examples

### 7.1 Good Example

```[language]
// Compliant sample
```
*Why:* Brief explanation.

### 7.2 Bad Example

```[language]
// Non-compliant sample
```
*Why:* Violation and fix.

## 8. Constraints and Restrictions

- Non-negotiable technical guardrails (no unapproved deps, no breaking API changes, no bypassed auth, no duplicated domain logic).

## 9. Validation Checklist

- [ ] Architectural and naming conventions followed.
- [ ] Error handling and unit/integration tests included.
- [ ] Zero prohibited patterns or unapproved dependencies.

## 10. References

Relative paths only:
- [Related Doc 1](./relative-path.md)
- [Related Doc 2](../../relative-path.md)
