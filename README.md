# cafe-agent-harness

Cafe Agent harness

## MCP Servers

Configs live in [`mcp/`](./mcp), one JSON + readme pair per server:

| Server | Config | Docs |
| --- | --- | --- |
| Atlassian (Jira / Confluence) — [mcp-atlassian](https://github.com/sooperset/mcp-atlassian), Personal Access Token auth | [`mcp/atlassian.mcp.json`](./mcp/atlassian.mcp.json) | [`mcp/atlassian.readme.md`](./mcp/atlassian.readme.md) |
| Figma — [cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) via bunx, drives the Figma desktop app through a plugin + local WebSocket relay (no token) | [`mcp/figma.mcp.json`](./mcp/figma.mcp.json) | [`mcp/figma.readme.md`](./mcp/figma.readme.md) |
| GitHub — official [github-mcp-server](https://github.com/github/github-mcp-server) via Docker | [`mcp/github.mcp.json`](./mcp/github.mcp.json) | [`mcp/github.readme.md`](./mcp/github.readme.md) |
| Notion — official [notion-mcp-server](https://github.com/makenotion/notion-mcp-server) via npx, integration token auth | [`mcp/notion.mcp.json`](./mcp/notion.mcp.json) | [`mcp/notion.readme.md`](./mcp/notion.readme.md) |

## Skills

Project skills live in [`skills/`](./skills):

| Skill | Description |
| --- | --- |
| [`atlassian-crud`](./skills/atlassian-crud/SKILL.md) | CRUD workflows for Jira issues and Confluence pages via mcp-atlassian, including checking which tools are available in the current session |
| [`github-crud`](./skills/github-crud/SKILL.md) | Meaningful commits, pull requests that summarize the branch's commits, review comments with suggestions, and the basic GitHub development cycle via github-mcp-server (gh CLI fallback) |
| [`notion-crud`](./skills/notion-crud/SKILL.md) | CRUD workflows for Notion pages, databases, blocks, and comments via notion-mcp-server, including checking which tools are available in the current session |
