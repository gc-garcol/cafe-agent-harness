# Notion tools (notion-mcp-server)

Source: https://github.com/makenotion/notion-mcp-server (v2.x, ~22 tools)
Tools marked **[WRITE]** modify the workspace; they fail if the integration is
configured read-only in Notion's integration settings.

## Pages

- `retrieve-page-markdown` – Read page content as Markdown
- `retrieve-a-page` – Get page metadata and properties
- `create-a-page` – **[WRITE]** Create a page under a parent page or database
- `update-page-markdown` – **[WRITE]** Edit page content via Markdown (full replace or find-and-replace)
- `update-a-page` – **[WRITE]** Modify page properties (including `archived`)
- `move-page` – **[WRITE]** Relocate a page to a different parent

## Data sources / databases

- `query-data-source` – Query database entries with filters and sorts
- `retrieve-a-data-source` – Get data source schema and metadata
- `retrieve-a-database` – Get database metadata (including data source IDs)
- `list-data-source-templates` – List templates available in a data source
- `create-a-data-source` – **[WRITE]** Create a new database
- `update-a-data-source` – **[WRITE]** Modify data source schema/properties

## Blocks

- `retrieve-block-children` – Fetch child blocks of a page or block
- `append-block-children` – **[WRITE]** Add blocks to a page or parent block
- `update-a-block` – **[WRITE]** Modify a block's content/properties

## Comments

- `retrieve-comments` – Get comments on a page or block
- `create-a-comment` – **[WRITE]** Post a comment

## Users

- `retrieve-a-user` – Get a user's profile
- `list-all-users` – List workspace users

## Search

- `search` – Search the workspace for pages and data sources (only content
  connected to the integration is visible)
