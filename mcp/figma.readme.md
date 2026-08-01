# Figma MCP Server (Talk to Figma)

Figma MCP server configuration for the cafe-agent-harness. See [`figma.mcp.json`](./figma.mcp.json).

Runs [cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) via `bunx` (no permanent install needed). Unlike the other servers here, it does not talk to a REST API with a token — it drives the **Figma desktop app** through a Figma plugin, relayed over a local WebSocket server.

- Repository: https://github.com/grab/cursor-talk-to-figma-mcp
- Figma plugin: https://www.figma.com/community/plugin/1485687494525374295/cursor-talk-to-figma-mcp-plugin

## Architecture

```
Kiro  <--stdio-->  MCP server (bunx)  <--WebSocket-->  Figma plugin  -->  Figma document
```

Three pieces must be running for tools to work: the MCP server (started by Kiro), the local WebSocket relay, and the plugin inside Figma. All three join the same *channel*.

## Setup

1. Install [Bun](https://bun.sh) (provides `bunx`):

   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. Add the config from `figma.mcp.json` to your MCP settings (`~/.kiro/settings/mcp.json` for user-level, or `.kiro/settings/mcp.json` for workspace-level). No credentials are needed.

3. Start the WebSocket relay. Clone the repo once and run it from there:

   ```bash
   git clone https://github.com/grab/cursor-talk-to-figma-mcp
   cd cursor-talk-to-figma-mcp
   bun setup
   bun socket
   ```

   Leave this running while you use the Figma tools. On Windows + WSL, uncomment `hostname: "0.0.0.0"` in `src/socket.ts` first.

4. Install the [Figma plugin](https://www.figma.com/community/plugin/1485687494525374295/cursor-talk-to-figma-mcp-plugin) from the community page, or locally via Figma → **Plugins** → **Development** → **New Plugin** → **Link existing plugin** → pick `src/cursor_mcp_plugin/manifest.json`.

5. Open the Figma document, run the plugin, and note the channel it shows. Then have the agent call `join_channel` with that channel name. Every other tool fails until the channel is joined.

## Auto-approved tools

The `autoApprove` list covers read-only inspection plus the two most common create calls, so routine work runs without prompts:

| Tool | Purpose |
| --- | --- |
| `join_channel` | Connect to the plugin's channel (required first step) |
| `get_document_info` | Overview of the current document |
| `get_selection` | What the user currently has selected |
| `get_node_info` | Details for a specific node |
| `set_focus` | Select a node and scroll the viewport to it |
| `create_frame` | Create a container frame |
| `create_text` | Create a text node |

Everything else (deletes, resizes, styling, bulk text replacement, exports) still asks for confirmation. Adjust the list to taste — note that `delete_node` / `delete_multiple_nodes` modify the user's design irreversibly, so leaving them out is deliberate.

## Notes

- Tool names in this server are unprefixed (`create_frame`, not `figma_create_frame`), which can collide with other servers. Keep that in mind if you enable several design servers at once.
- The server has no read-only mode: once connected, the agent can modify the open document. Work on a duplicate or a branch if that matters.
- `export_node_as_image` currently returns base64 as text and has limited support.
- For large documents, prefer the batch tools (`set_multiple_text_contents`, `set_multiple_annotations`) and the chunking parameters in `scan_text_nodes`.
