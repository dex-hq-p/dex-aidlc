# Confluence Integration

- Configure endpoints and credentials via secret manager or environment variables; never commit secrets.
- After analysis/docs are confirmed, ask the user (in Vietnamese) whether to publish to Confluence, which template in `.kiro/templates/confluence/` to use (or none), and require exact Space Key, Page Title, or URL.
- Sanitize content before publishing: remove secrets, PII, and raw logs.
- Record actual returned Page URL; if declined or MCP is unavailable, store offline in the user-selected folder.
