# My MCP Servers

Personal collection of MCP (Model Context Protocol) server configurations for use across projects.

## Usage

Copy `.mcp.json` to your project's MCP client configuration directory or reference it directly in your MCP-compatible application.

## Included Servers

- **Memory** - Persistent memory/knowledge graph (SSE)
- **GitMCP** - Git repository integration and documentation (SSE)
- **GitHub** - GitHub API integration via Copilot (HTTP)
- **ClickHouse** - Database queries and analytics (Python/uv)
- **Docker** - Container management (Python/uvx)

## Setup Notes

- Update ClickHouse environment variables with your credentials
- Memory server URL is placeholder - replace with your instance
- Requires Python 3.13+ for ClickHouse server
