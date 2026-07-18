# MCP Servers

MCP server configuration for the cafe-agent-harness. See [`atlassian.mcp.json`](./atlassian.mcp.json).

## Atlassian (Jira / Confluence)

Uses [mcp-atlassian](https://mcp-atlassian.soomiles.com/docs/installation), run via `uvx` (no permanent install needed).

- Installation: https://mcp-atlassian.soomiles.com/docs/installation
- Authentication — Personal Access Token (Server/Data Center): https://mcp-atlassian.soomiles.com/docs/authentication#personal-access-token-server/data-center
- GitHub documentation: https://github.com/sooperset/mcp-atlassian/tree/35b1da00c920810e7d4119cdd9fcc5b46eec5b0e#documentation

### Setup

1. Create a Personal Access Token in Jira/Confluence: profile (avatar) → **Profile** → **Personal Access Tokens**. Copy the token immediately after generation.
2. Fill in the `env` values in `atlassian.mcp.json`:

| Variable | Description |
| --- | --- |
| `JIRA_URL` | Your Jira Server/Data Center base URL, e.g. `https://jira.your-company.com` |
| `JIRA_PERSONAL_TOKEN` | Jira Personal Access Token |
| `CONFLUENCE_URL` | Your Confluence base URL, e.g. `https://confluence.your-company.com` |
| `CONFLUENCE_PERSONAL_TOKEN` | Confluence Personal Access Token |

### Notes

- If your server uses a self-signed certificate, add `JIRA_SSL_VERIFY=false` and/or `CONFLUENCE_SSL_VERIFY=false` to the `env` block.
- For Atlassian Cloud, use API tokens instead (`JIRA_USERNAME` + `JIRA_API_TOKEN`, `CONFLUENCE_USERNAME` + `CONFLUENCE_API_TOKEN`) — see the installation docs.
- Do not commit real tokens to this file.
