---
name: sonarqube-run
description: >
  Run or guide SonarQube static analysis after explicit developer consent
  to send code/metadata to the SonarQube server.
---

# SonarQube Run

## 1. Purpose

Execute scoped SonarQube analysis safely with explicit developer consent and zero credential exposure.

## 2. Scope and Boundaries

### In Scope
- Ask developer consent (in Vietnamese) before running SonarQube or sending metadata externally.
- Confirm server URL, project key, and scan scope from external env/config.
- Report actual scan metrics and quality gate status.

### Out of Scope
- Running unapproved external scans or storing SonarQube tokens in the repo/shell history.

## 3. Inputs and Preconditions

- Target module path, explicit user consent, and external `SONAR_TOKEN` / server config.

## 4. Execution Workflow

### Step 1: Request Consent
Ask user (in Vietnamese) to confirm running SonarQube and sending code/metadata to the configured server.

### Step 2: Verify Config
Confirm project key and server config come from environment variables or secure profile (never hardcoded).

### Step 3: Execute Scan
Run configured scanner command (e.g., `mvn sonar:sonar` or `sonar-scanner`) without printing tokens.

### Step 4: Report Results
Report exact issues, coverage, and Quality Gate status; if tooling/config is missing, report that honestly instead of fabricating results.

## 5. Tools and Integrations

- `read` (non-secret build configs), `shell` (run scanner when approved).

## 6. Processing Rules and Guidelines

- NEVER run without user consent; NEVER put tokens in URLs, tracked files, or command arguments visible in history.

## 7. Output and Artifacts

- Summary of scan scope, Quality Gate verdict, and blockers (saved to `output/<TASK-ID>/sonarqube-report.md` or `output/_adhoc/sonarqube-report.md` when file output is requested).

## 8. Quality and Validation

- [ ] Explicit consent obtained; zero token exposure; factual metrics reported.

## 9. Constraints and Safety

- Follow `../../steering/code-quality-standards.md` and `../../steering/security-policy.md`.

## 10. Completion Criteria

Scan executed and reported accurately, or safely skipped if unconfigured/declined.

## 11. References and Resources

- [code-quality-standards.md](../../steering/code-quality-standards.md)
- [security-policy.md](../../steering/security-policy.md)
- [sonarqube integration](../../../integrations/sonarqube.md)
