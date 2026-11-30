# Shared Library Catalog Record

## Status

`unknown` — no target source repository or build structure was supplied.

## Purpose

A shared library is a build-time dependency. It must not be modeled as a runtime service.

## Required discovery

Create `module-catalog.yaml` only after inspecting real Maven or Gradle modules.
For each module record:

- module ID and Gradle/Maven name;
- parent module;
- purpose;
- technical type;
- domain association;
- direct module dependencies;
- consuming repositories;
- exported packages/classes;
- evidence and commit SHA.
