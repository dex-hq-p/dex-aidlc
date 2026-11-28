# Prompt Template: Tạo hoặc Cập nhật Kiro Steering File

> **Hướng dẫn sử dụng:** Sao chép nội dung prompt dưới đây, điền các giá trị trong dấu ngoặc nhọn `{{...}}` theo nhu cầu cụ thể của bạn, và gửi cho AI Agent (hoặc nạp vào workflow/subagent) để tạo mới hoặc cập nhật một Steering File chuẩn Kiro.

---

```text
You are an AI Architecture Engineer responsible for designing and maintaining Kiro Steering Files.

Your task is to create or update the following Steering File following the Steering File Authoring Standard:
- Target File: {{STEERING_FILE_NAME}}.md (e.g., api-design-standards.md)
- Primary Responsibility: {{PRIMARY_RESPONSIBILITY}}
- Target Technology / Scope: {{TECHNOLOGY_OR_SCOPE}}
- Target Inclusion Mode: {{INCLUSION_MODE}} (always | fileMatch | auto | manual)
{{#if INCLUSION_MODE == "fileMatch"}}
- File Match Pattern: {{FILE_MATCH_PATTERN}} (e.g., "**/*.java" or "**/*.{ts,tsx}")
{{/if}}
{{#if INCLUSION_MODE == "auto"}}
- Auto Trigger Name: {{STEERING_NAME}}
- Auto Trigger Description: {{ACTIVATION_DESCRIPTION}}
{{/if}}

Related Context & Authoritative Sources to Read First:
- Architecture Context: {{PATH_TO_ARCHITECTURE_DOC}}
- Existing Code / Pattern Samples: {{PATH_TO_SAMPLE_CODE}}
- Related Steering Files: {{RELATED_STEERING_FILES}}

---

### Execution Protocol:

Before authoring:
1. Analyze the existing repository structure and read the specified context files.
2. Inspect existing conventions, architectural patterns, and configurations.
3. Verify that no duplicate or conflicting rules exist in other Steering Files.
4. Confirm that the chosen Inclusion Mode is the narrowest appropriate scope.

When authoring:
1. Place valid Kiro YAML Frontmatter at the very top of the file:
   - For always:
     ---
     inclusion: always
     ---
   - For fileMatch:
     ---
     inclusion: fileMatch
     fileMatchPattern: "<pattern>"
     ---
   - For auto:
     ---
     inclusion: auto
     name: <name>
     description: <description>
     ---
   - For manual:
     ---
     inclusion: manual
     ---

2. Follow the standardized 10-section Markdown structure:
   # [Steering Title]
   ## 1. Purpose
   ## 2. Scope
   ## 3. Context
   ## 4. Principles
   ## 5. Rules and Standards (use RFC 2119 keywords: MUST, MUST NOT, SHOULD, MAY)
   ## 6. Implementation Guidelines
   ## 7. Examples (7.1 Good Example with explanation, 7.2 Bad Example with explanation)
   ## 8. Constraints and Restrictions
   ## 9. Validation Checklist
   ## 10. References (MUST use relative paths only, e.g. ./file.md or ../../folder/file.md)

3. Maintain Single Responsibility: one file = one primary responsibility = one clearly defined scope.
4. Rules must be concrete, actionable, and verifiable. Avoid vague statements like "write clean code".
5. Do not invent project conventions or architecture decisions; base everything on evidence.
6. Reference existing authoritative documentation instead of duplicating it.
7. Use lowercase kebab-case for naming (avoid generic names like rules.md, general.md, misc.md).

After authoring:
1. Validate YAML Frontmatter syntax and fields.
2. Verify all references use RELATIVE PATHS (no hardcoded absolute machine paths).
3. Verify consistency with other steering files.
4. Report the created/updated file, explain the design decisions, and confirm Quality Gate compliance.
```
