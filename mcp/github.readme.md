# GitHub MCP Server

GitHub MCP server configuration for the cafe-agent-harness. See [`github.mcp.json`](./github.mcp.json).

Runs the official [github-mcp-server](https://github.com/github/github-mcp-server) locally via Docker.

- Repository: https://github.com/github/github-mcp-server
- Available toolsets: https://github.com/github/github-mcp-server#available-toolsets
- Tools reference: https://github.com/github/github-mcp-server#tools

## Setup

1. Make sure Docker is installed and running.
2. Create a GitHub Personal Access Token at https://github.com/settings/tokens (GitHub → **Settings** → **Developer settings** → **Personal access tokens**). Grant only the scopes you need (e.g. `repo` for repository access).
3. Fill in the `env` value in `github.mcp.json`:

| Variable | Description |
| --- | --- |
| `GITHUB_PERSONAL_ACCESS_TOKEN` | Your GitHub Personal Access Token |

## Optional configuration

Add these to the `env` block as needed:

| Variable | Description |
| --- | --- |
| `GITHUB_TOOLSETS` | Comma-separated toolsets to enable, e.g. `repos,issues,pull_requests` (default: all) |
| `GITHUB_TOOLS` | Enable specific individual tools, additive with toolsets |
| `GITHUB_HOST` | GitHub Enterprise Server / ghe.com hostname (prefix with `https://` for GHES) |

Available toolsets: `context` (recommended), `repos`, `issues`, `pull_requests`, `actions`, `code_security`, `discussions`, `gists`, `git`, `notifications`, `projects`, `organizations`, `users`.

## Alternative: remote server

Instead of Docker, you can use GitHub's hosted server at `https://api.githubcopilot.com/mcp/` with OAuth login — see the [installation docs](https://github.com/github/github-mcp-server#installation).

## Notes

- Do not commit real tokens to this file.
