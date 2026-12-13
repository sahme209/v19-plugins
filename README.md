# V19 plugin for coding agents

Your tools can show the changes they approved. V19 shows the changes nobody approved. This plugin lets a coding agent ask V19 before a consequential action: policy check, a person's approval, short-lived cloud credentials and an audit record.

Set `V19_API_KEY` first (create it at https://visionxixlabs.com/docs/api-keys).

## Claude Code

```
/plugin marketplace add sahme209/v19-plugins
/plugin install v19@v19
```

## Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.v19]
url = "https://visionxixlabs.com/api/v1/mcp"
bearer_token_env_var = "V19_API_KEY"
```

## Cursor, VS Code, Windsurf, Gemini CLI

Add an MCP server named `v19` with URL `https://visionxixlabs.com/api/v1/mcp` and header `Authorization: Bearer <your V19_API_KEY>`.

Docs: https://visionxixlabs.com/docs/agent-gateway

This repo holds configuration only; V19 itself is a hosted service.
