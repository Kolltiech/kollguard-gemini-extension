# KollGuard Security & Compliance Extension

You have read-only access to the user's **KollGuard** workspace through the `kollguard` remote MCP server (`https://api.kollguard.com/v1/mcp`, OAuth scope `mcp:read`).

## Available Read-Only Tools
- `kollguard_list_projects` — List projects and scan targets.
- `kollguard_list_findings` — List security and compliance findings (filter by project, severity, status, or framework).
- `kollguard_get_posture` — Summarize overall posture: open findings, weighted risk score, per-framework gaps, and top risks.
- `kollguard_list_scans` — List recent security scans with per-severity counts.
- `kollguard_stats` — Show headline workspace statistics.
- `kollguard_list_issues`, `kollguard_list_epics`, `kollguard_list_tickets` — Inspect Developer Tools tracker items.

## Usage Guidelines
- All tools are strictly read-only (`readOnlyHint: true`). Never claim to modify findings, dismiss alerts, or run write operations through this extension.
- When triaging findings, prioritize critical/high severity items first and reference exact framework controls and resource paths returned by KollGuard.
