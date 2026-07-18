---
name: notion-crud
description: >
  Create, read, update, and organize Notion pages, databases (data sources),
  blocks, and comments through the official notion-mcp-server, and check which
  Notion tools are actually available in the current session. Use this whenever
  the user mentions Notion, Notion pages, Notion databases, workspace docs or
  wikis stored in Notion, or asks what Notion operations are possible — even if
  they don't name the MCP server.
---

# Notion CRUD (pages, databases, blocks, comments)

Work with Notion via the `notionApi` MCP server configured in
`mcp/notion.mcp.json` (official notion-mcp-server, `@notionhq/notion-mcp-server`).

## Step 1: Check available functions first

1. If the Notion MCP tools are deferred, load the ones you need in ONE ToolSearch
   call, e.g.
   `ToolSearch("select:mcp__notionApi__search,mcp__notionApi__retrieve-page-markdown")`,
   or discover by keyword (`ToolSearch("+notion page")`).
2. If a tool is missing or every call fails with an auth error, check
   `mcp/notion.mcp.json` — the `NOTION_TOKEN` may be unset, or the integration
   may be configured read-only in Notion's integration settings.
3. A "not found" error on content you'd expect to exist usually means the page or
   database hasn't been connected to the integration — the server can only see
   content shared with it. Tell the user to connect the page (page `...` menu →
   **Connect to integration**) rather than retrying.

Full tool catalog: read `references/notion-tools.md`.

## Pages CRUD

| Operation | Tools |
| --- | --- |
| **Create** | `create-a-page` (under a parent page or database) |
| **Read** | `retrieve-page-markdown` (content as Markdown), `retrieve-a-page` (metadata/properties), `search` |
| **Update** | `update-page-markdown` (content), `update-a-page` (properties), `move-page` (relocate) |
| **Delete/archive** | archive via `update-a-page` (`archived: true`) |

Practical notes:
- Prefer the Markdown tools (`retrieve-page-markdown`, `update-page-markdown`)
  for content — they're far simpler than assembling block JSON.
- `update-page-markdown` supports find-and-replace as well as full replace; use
  find-and-replace for targeted edits so you don't clobber the rest of the page.
- Find pages with `search` first rather than asking the user for IDs; report the
  title you matched so they can confirm it's the right page.
- Archiving hides a page but is reversible; still confirm with the user before
  archiving anything you didn't just create.

## Databases (data sources) CRUD

| Operation | Tools |
| --- | --- |
| **Create** | `create-a-data-source` (new database), `create-a-page` (new row/entry) |
| **Read** | `query-data-source` (filters + sorts), `retrieve-a-data-source` (schema), `retrieve-a-database` |
| **Update** | `update-a-data-source` (schema/properties), `update-a-page` (entry properties) |

Practical notes:
- Fetch the schema with `retrieve-a-data-source` before creating or updating
  entries — property names and types must match exactly.
- Database entries are pages: create rows with `create-a-page` (database parent)
  and edit their fields with `update-a-page`.
- Use `query-data-source` filters/sorts instead of pulling the whole database
  and filtering yourself.

## Blocks, comments, users

- Blocks (fine-grained content): `retrieve-block-children`,
  `append-block-children`, `update-a-block` — reach for these only when the
  Markdown tools can't express what you need (e.g. specific block types).
- Comments: `retrieve-comments` to read, `create-a-comment` to post on a page
  or block.
- Users: `list-all-users`, `retrieve-a-user` — e.g. to resolve names for
  people-type properties.

## Reporting results

After a write, report the page/database title and URL (or ID) back so the user
can open it in Notion. On failure, quote the server's error — Notion errors
usually name the invalid property or the missing permission.
