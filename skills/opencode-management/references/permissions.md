# Permissions

## Overview

Permissions control whether tools require user approval.

## Permission Values

| Value | Behavior |
|-------|----------|
| `allow` | Always allowed, no prompt |
| `ask` | Prompt for approval each time |
| `deny` | Tool disabled |

## Global Configuration

```json
{
  "permission": {
    "edit": "ask",
    "bash": "ask",
    "webfetch": "allow"
  }
}
```

## Per-Agent Override

```json
{
  "permission": { "edit": "ask" },
  "agent": {
    "build": { "permission": { "edit": "allow" } },
    "plan": { "permission": { "edit": "deny", "bash": "deny" } }
  }
}
```

## Bash Command Patterns

```json
{
  "permission": {
    "bash": {
      "*": "ask",
      "git status *": "allow",
      "git diff *": "allow",
      "git log*": "allow",
      "npm run *": "allow",
      "npm test*": "allow"
    }
  }
}
```

## MCP Tool Patterns

```json
{
  "permission": {
    "mymcp_*": "ask",
    "mymcp_read*": "allow"
  }
}
```

## Skill Permissions

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

## Pattern Matching Rules

- `*` matches zero or more characters
- `?` matches exactly one character
- **Last matching rule wins**
- Put generic patterns first, specific ones after

Example:
```json
{
  "permission": {
    "bash": {
      "*": "ask",
      "git *": "ask",
      "git status *": "allow"
    }
  }
}
```
Here `git status` matches both `*` and `git status *`, but the last one wins → `allow`

## Environment Variable

```bash
OPENCODE_PERMISSION='{"edit": "ask", "bash": "ask"}'
```

## Online Reference

Full docs: `https://opencode.ai/docs/permissions/`
