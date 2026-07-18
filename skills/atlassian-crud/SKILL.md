---
name: atlassian-crud
description: >
  Create, read, update, and delete Jira issues and Confluence pages through the
  mcp-atlassian MCP server, and check which Atlassian tools are actually available
  in the current session. Use this whenever the user mentions Jira, Confluence,
  Atlassian, tickets, issues, epics, sprints, boards, JQL, CQL, wiki pages, or asks
  what Atlassian operations are possible — even if they don't name the MCP server.
---

# Atlassian CRUD (Jira + Confluence)

Work with Jira and Confluence via the `mcp-atlassian` MCP server configured in
`mcp/atlassian.mcp.json`. All tools are prefixed `jira_*` or `confluence_*`.

## Step 1: Check available functions first

Tool availability varies per session — the server may be filtered by `ENABLED_TOOLS`
or locked down with `READ_ONLY_MODE=true` (which disables every write operation).
Before promising or attempting an operation:

1. If the MCP tools are deferred, load the ones you need in ONE ToolSearch call, e.g.
   `ToolSearch("select:mcp__mcp-atlassian__jira_search,mcp__mcp-atlassian__jira_create_issue")`,
   or search by keyword (`ToolSearch("+jira issue")`) to discover what's exposed.
2. If a needed tool isn't available, check `mcp/atlassian.mcp.json` for `ENABLED_TOOLS` /
   `READ_ONLY_MODE` in the `env` block and tell the user what's restricting it.
3. A write tool failing with a permissions error usually means read-only mode or an
   insufficient token — report it, don't retry.

Full tool catalogs (names + descriptions, write ops marked):
- Jira: read `references/jira-tools.md`
- Confluence: read `references/confluence-tools.md`

## Jira CRUD

| Operation | Tools |
| --- | --- |
| **Create** | `jira_create_issue` (single), `jira_batch_create_issues` (many) |
| **Read** | `jira_get_issue` (by key), `jira_search` (JQL), `jira_get_project_issues` |
| **Update** | `jira_update_issue` (fields), `jira_transition_issue` (status), `jira_assign_issue`, `jira_add_comment` |
| **Delete** | `jira_delete_issue` |

Practical notes:
- Before creating, discover required fields with `jira_get_create_fields` and valid
  issue types with `jira_get_project_issue_types` — blind creates often fail on
  required custom fields.
- Status changes go through `jira_transition_issue`, not `jira_update_issue`; list
  legal transitions first with `jira_get_transitions`.
- Prefer `jira_search` with a precise JQL (`project = X AND status = "In Progress"`)
  over pulling whole projects.
- Deleting an issue is irreversible — confirm with the user before calling
  `jira_delete_issue` unless they explicitly asked for the deletion.

## Confluence CRUD

| Operation | Tools |
| --- | --- |
| **Create** | `confluence_create_page`, `confluence_create_page_from_template`, `confluence_copy_page` |
| **Read** | `confluence_get_page`, `confluence_search` (CQL), `confluence_get_page_children`, `confluence_get_space_page_tree` |
| **Update** | `confluence_update_page` (whole page), `confluence_update_page_section` (one section), `confluence_add_comment`, `confluence_add_label` |
| **Delete** | `confluence_delete_page`, `confluence_delete_attachment` |

Practical notes:
- Page updates are versioned; fetch the current page with `confluence_get_page`
  first so you edit the latest content rather than clobbering someone's changes.
- For a targeted edit, prefer `confluence_update_page_section` over rewriting the
  whole page with `confluence_update_page`.
- Find pages with CQL via `confluence_search`
  (e.g. `space = DEV AND title ~ "runbook"`).
- Deleting a page removes it and its comments — confirm with the user first unless
  the deletion was explicitly requested.

## Reporting results

After a write, report the concrete identifier back (issue key like `PROJ-123`, or
page title + URL/ID) so the user can verify in the Atlassian UI. If an operation
fails, quote the server's error — Jira/Confluence errors usually name the missing
field or permission.
