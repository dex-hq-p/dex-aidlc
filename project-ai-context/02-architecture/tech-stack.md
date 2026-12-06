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

Canonical baseline of languages, frameworks, core libraries, databases, and pinned versions across the repository estate. Verify exact versions from build files (`pom.xml`, `build.gradle`, `package.json`, `Dockerfile`, CI configs) before marking `verified`.

> If a specific repository differs from this baseline, record its override in `05-repositories/repository-catalog.yaml` (`technologies`).

## 1. Backend & Shared Library (`aggregation`, domain services, `jobs-*`, `be-library`)

| Layer / Tool | Technology | Version | Evidence (`pom.xml` / `build.gradle`) | Status |
|---|---|---|---|---|
| Language / JDK | TBD | TBD | TBD | unknown |
| Framework | TBD | TBD | TBD | unknown |
| Build Tool | TBD (Maven / Gradle) | TBD | TBD | unknown |
| Persistence / ORM | TBD | TBD | TBD | unknown |
| Validation / Mapping | TBD | TBD | TBD | unknown |
| API Docs / Contract | TBD (OpenAPI) | TBD | TBD | unknown |
| Testing | TBD (JUnit / Mockito) | TBD | TBD | unknown |

## 2. Frontend

| Layer / Tool | Technology | Version | Evidence (`package.json`) | Status |
|---|---|---|---|---|
| Node.js | TBD | TBD | TBD | unknown |
| UI Framework | TBD | TBD | TBD | unknown |
| Language | TBD (TypeScript) | TBD | TBD | unknown |
| Bundler | TBD | TBD | TBD | unknown |
| Component Library | TBD | TBD | TBD | unknown |
| Server / Client State | TBD | TBD | TBD | unknown |
| Linter / Testing | TBD | TBD | TBD | unknown |

## 3. Data, Cache & Messaging (`flyway-*`, databases, brokers)

| Component | Technology | Version | Evidence | Status |
|---|---|---|---|---|
| Relational DB | TBD (PostgreSQL) | TBD | TBD | unknown |
| DB Migration | TBD (Flyway) | TBD | TBD | unknown |
| Cache | TBD (Redis) | TBD | TBD | unknown |
| Event Broker | TBD (Kafka) | TBD | TBD | unknown |

## 4. Runtime, CI/CD & Quality

| Area | Technology | Version | Evidence | Status |
|---|---|---|---|---|
| Container Base Image | TBD | TBD | TBD | unknown |
| Ingress / Proxy | TBD (Nginx) | TBD | TBD | unknown |
| Compute / Orchestration | TBD (ECS / EKS) | TBD | TBD | unknown |
| CI/CD & Quality Gate | TBD | TBD | TBD | unknown |
