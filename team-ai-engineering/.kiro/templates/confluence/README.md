# Confluence Publishing Templates

Standard templates for publishing confirmed technical documents to Confluence.

## Agent Rules

1. Trigger ONLY after the user confirms the analysis/design document is ready.
2. **Ask the user (in Vietnamese):**
   - Do you want to publish this document to Confluence?
   - If yes: choose a template in `.kiro/templates/confluence/` or **"no template"** (keep current format), and provide Space Key, Page Title (or target URL).
3. If declined or MCP is unavailable, keep offline in the agreed storage directory.

## Available Templates

| File | Best For |
|---|---|
| [`feature-spec-confluence.md`](./feature-spec-confluence.md) | Feature analysis & technical design / refactor specs |
| [`bug-rca-confluence.md`](./bug-rca-confluence.md) | Bug / incident Root Cause Analysis (RCA) & resolution |
