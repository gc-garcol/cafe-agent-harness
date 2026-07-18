# Notion MCP Server

Notion MCP server configuration for the cafe-agent-harness. See [`notion.mcp.json`](./notion.mcp.json).

Runs the official [notion-mcp-server](https://github.com/makenotion/notion-mcp-server) via `npx` (no permanent install needed).

- Repository: https://github.com/makenotion/notion-mcp-server
- Notion integrations: https://www.notion.so/profile/integrations

## Setup

1. Create an internal integration at https://www.notion.so/profile/integrations and copy its secret token (`ntn_...`). Optionally restrict capabilities (e.g. read-only) in the **Configuration** tab.
2. Grant the integration access to content: in the integration's **Access** tab select the pages/databases it may use, or open a page in Notion and choose **Connect to integration** from the `...` menu. Pages not connected to the integration are invisible to the server.
3. Fill in the `env` value in `notion.mcp.json`:

| Variable | Description |
| --- | --- |
| `NOTION_TOKEN` | Integration secret token (`ntn_...`) |

## Notes

- Docker alternative: `docker run --rm -i -e NOTION_TOKEN mcp/notion` with the same env.
- Advanced: `OPENAPI_MCP_HEADERS` can replace `NOTION_TOKEN` to set Authorization and Notion API version headers directly.
- Do not commit real tokens to this file.
