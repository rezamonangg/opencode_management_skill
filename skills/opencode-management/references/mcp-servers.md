# MCP Servers

## Overview

MCP (Model Context Protocol) servers add external tools to OpenCode.

## Server Types

- **Local**: Runs via command (npx, python, etc.)
- **Remote**: HTTP endpoint with optional OAuth

## Configuration

### Local Server

```json
{
  "mcp": {
    "my-local-mcp": {
      "type": "local",
      "command": ["npx", "-y", "@org/mcp-server"],
      "environment": { "API_KEY": "{env:MY_API_KEY}" },
      "enabled": true
    }
  }
}
```

### Remote Server

```json
{
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "headers": { "API_KEY": "{env:CONTEXT7_API_KEY}" }
    }
  }
}
```

### Remote with OAuth

```json
{
  "mcp": {
    "sentry": {
      "type": "remote",
      "url": "https://mcp.sentry.dev/mcp",
      "oauth": {}
    }
  }
}
```

### Pre-registered OAuth Client

```json
{
  "mcp": {
    "my-oauth-server": {
      "type": "remote",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "clientId": "{env:MY_MCP_CLIENT_ID}",
        "clientSecret": "{env:MY_MCP_CLIENT_SECRET}",
        "scope": "tools:read tools:execute"
      }
    }
  }
}
```

## CLI Commands

```bash
opencode mcp list              # List configured servers
opencode mcp add               # Interactive add
opencode mcp auth <name>       # OAuth authentication
opencode mcp logout <name>     # Remove OAuth credentials
opencode mcp debug <name>      # Debug connection
```

## Options

| Option | Type | Description |
|--------|------|-------------|
| `type` | string | `local` or `remote` |
| `command` | array | Command to run (local) |
| `url` | string | Server URL (remote) |
| `enabled` | boolean | Enable/disable |
| `environment` | object | Env vars (local) |
| `headers` | object | HTTP headers (remote) |
| `oauth` | object/false | OAuth config or disable |
| `timeout` | number | Tool fetch timeout (default 5000ms) |

## Tool Management

Disable MCP tools globally:

```json
{
  "tools": { "my-mcp*": false }
}
```

Enable per-agent:

```json
{
  "tools": { "my-mcp*": false },
  "agent": {
    "my-agent": {
      "tools": { "my-mcp*": true }
    }
  }
}
```

## Common Examples

### Context7 (docs search)

```json
{ "mcp": { "context7": {
  "type": "remote",
  "url": "https://mcp.context7.com/mcp"
}}}
```

### Sentry

```json
{ "mcp": { "sentry": {
  "type": "remote",
  "url": "https://mcp.sentry.dev/mcp",
  "oauth": {}
}}}
```

### Grep.app (GitHub code search)

```json
{ "mcp": { "gh_grep": {
  "type": "remote",
  "url": "https://mcp.grep.app"
}}}
```

## Pattern Matching

- `*` matches zero or more characters
- Tools are prefixed with server name: `mymcp_toolname`
- Use `mymcp_*` to match all tools from a server

## Online Reference

Full docs: `https://opencode.ai/docs/mcp-servers/`
