---
id: architecture:tech-stack
title: Technology Stack & Versions
entity_type: architecture
status: draft
owner: TBD
last_verified: null
sources: []
---

# Technology Stack & Versions

Canonical **single source of truth** for all languages, frameworks, core libraries, databases, build/test/lint tools, cloud infrastructure, and pinned versions across the repository estate. Subagents in `team-ai-engineering/.kiro/agents/` do not define technologies; they read from this file and verify exact versions from build/config manifests (`pom.xml`, `build.gradle`, `package.json`, `Dockerfile`, CI configs) before marking `verified`.

> - If a specific repository differs from this baseline, record its override in `05-repositories/repository-catalog.yaml` (`technologies`).
> - For detailed runtime topology, cloud services, and pipeline configs, also check `09-infrastructure/`.

## 1. Backend & Shared Libraries (`aggregation`, domain services, `jobs-*`, `be-library`)

| Layer / Tool | Technology | Version | Build / Test / Lint Command | Evidence (Manifest) | Status |
|---|---|---|---|---|---|
| Language / Runtime | TBD | TBD | TBD | TBD | unknown |
| Framework | TBD | TBD | TBD | TBD | unknown |
| Build Tool | TBD | TBD | TBD | TBD | unknown |
| Persistence / ORM | TBD | TBD | — | TBD | unknown |
| Validation / Mapping | TBD | TBD | — | TBD | unknown |
| API Docs / Contract | TBD | TBD | — | TBD | unknown |
| Testing & Linter | TBD | TBD | TBD | TBD | unknown |

## 2. Frontend

| Layer / Tool | Technology | Version | Build / Test / Lint Command | Evidence (Manifest) | Status |
|---|---|---|---|---|---|
| Runtime / Package Manager | TBD | TBD | TBD | TBD | unknown |
| UI Framework | TBD | TBD | TBD | TBD | unknown |
| Language & Type Checking | TBD | TBD | TBD | TBD | unknown |
| Bundler | TBD | TBD | TBD | TBD | unknown |
| Component Library & Styling | TBD | TBD | — | TBD | unknown |
| Server / Client State & Forms | TBD | TBD | — | TBD | unknown |
| Linter & Testing | TBD | TBD | TBD | TBD | unknown |

## 3. Data, Cache & Messaging

| Component | Technology | Version | Migration / Schema Repo | Evidence | Status |
|---|---|---|---|---|---|
| Relational / Primary DB | TBD | TBD | TBD | TBD | unknown |
| DB Migration Tool | TBD | TBD | TBD | TBD | unknown |
| Cache | TBD | TBD | — | TBD | unknown |
| Event Broker | TBD | TBD | — | TBD | unknown |

## 4. Runtime, Infrastructure, CI/CD & Quality

| Area | Technology | Version | Config / Context Reference | Evidence | Status |
|---|---|---|---|---|---|
| Cloud Provider & Core Services | TBD | TBD | `09-infrastructure/` | TBD | unknown |
| Containerization & Base Image | TBD | TBD | TBD | TBD | unknown |
| Ingress / Reverse Proxy | TBD | TBD | TBD | TBD | unknown |
| Compute / Orchestration | TBD | TBD | TBD | TBD | unknown |
| CI/CD Pipeline | TBD | TBD | `09-infrastructure/devops-pipeline/` | TBD | unknown |
| Code Quality / Static Analysis | TBD | TBD | TBD | TBD | unknown |
