# Custom Agents

## Overview

Agents are specialized AI assistants with specific tools, permissions, and prompts.

## Agent Types

- **Primary**: Main agents switched via Tab key (build, plan)
- **Subagent**: Invoked via `@mention` or Task tool (general, explore)

## Configuration

### JSON (opencode.json)

```json
{
  "agent": {
    "code-reviewer": {
      "description": "Reviews code for best practices",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "You are a code reviewer...",
      "tools": { "write": false, "edit": false },
      "permission": { "bash": "deny" }
    }
  }
}
```

### Markdown (~/.config/opencode/agents/review.md)

```markdown
---
description: Code review without edits
mode: subagent
model: anthropic/claude-sonnet-4-5
tools:
  write: false
  edit: false
permission:
  bash: deny
---
You are a code reviewer. Focus on security, performance, maintainability.
```

## Key Options

| Option | Description |
|--------|-------------|
| `description` | Required. What the agent does |
| `mode` | `primary`, `subagent`, or `all` |
| `model` | Override default model |
| `prompt` | Custom system prompt |
| `tools` | Enable/disable specific tools |
| `permission` | `ask`, `allow`, or `deny` per tool |
| `temperature` | Response randomness (0.0-1.0) |
| `steps` | Max agentic iterations |
| `hidden` | Hide from @ autocomplete (subagents only) |
| `color` | UI color (hex or theme color) |

## CLI

```bash
opencode agent create    # Interactive agent creation
opencode agent list      # List all agents
```

## Usage

- **Primary agents**: Press Tab to switch
- **Subagents**: Type `@agent-name` in your message

## Tool Restrictions

```json
{
  "agent": {
    "readonly": {
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      }
    }
  }
}
```

## Task Permissions

Control which subagents an agent can invoke:

```json
{
  "agent": {
    "orchestrator": {
      "permission": {
        "task": {
          "*": "deny",
          "orchestrator-*": "allow"
        }
      }
    }
  }
}
```

## Online Reference

Full docs: `https://opencode.ai/docs/agents/`
