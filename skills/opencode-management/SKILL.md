---
name: opencode-management
description: Guide for managing OpenCode configuration, agents, skills, commands, MCP servers, and plugins. Use when configuring OpenCode, creating custom agents, adding MCP servers, or troubleshooting setup.
---

# OpenCode Management

## Overview

OpenCode is configured through a layered system of config files, agents, skills, commands, and MCP servers. Understanding how these interact is key to effective configuration.

### Component Hierarchy

```
Config (opencode.json)     ← Main configuration
├── Providers/Models       ← LLM provider settings
├── Agents                 ← Specialized AI assistants
│   ├── Tools              ← What actions they can take
│   └── Permissions        ← Approval requirements
├── MCP Servers            ← External tool integrations
├── Commands               ← Custom slash commands
├── Skills                 ← On-demand instruction sets
└── Rules (AGENTS.md)      ← Project-specific instructions
```

### Config File Locations & Precedence

| Priority | Location | Purpose |
|----------|----------|---------|
| 1 (lowest) | Remote (`.well-known/opencode`) | Organizational defaults |
| 2 | Global (`~/.config/opencode/opencode.json`) | User preferences |
| 3 | Custom (`OPENCODE_CONFIG` env) | Custom overrides |
| 4 | Project (`./opencode.json`) | Project-specific |
| 5 | `.opencode/` directory | Agents, commands, plugins |

**Key directories:**
- Global: `~/.config/opencode/`
- Project: `.opencode/` in project root

### Built-in Agents

| Agent | Type | Purpose |
|-------|------|---------|
| `build` | Primary | Default agent with all tools |
| `plan` | Primary | Analysis/planning (restricted) |
| `general` | Subagent | Multi-step research tasks |
| `explore` | Subagent | Fast codebase exploration |

### Key CLI Commands

```bash
opencode                          # Start TUI
opencode run "prompt"             # Non-interactive run
opencode auth login               # Configure provider API keys
opencode models                   # List available models
opencode mcp list                 # List MCP servers
opencode session list             # List sessions
```

### Essential Environment Variables

| Variable | Purpose |
|----------|---------|
| `OPENCODE_CONFIG` | Custom config file path |
| `OPENCODE_CONFIG_DIR` | Custom config directory |
| `OPENCODE_SERVER_PASSWORD` | Enable basic auth for serve/web |
| `OPENCODE_ENABLE_EXA` | Enable web search tools |

---

## On-Demand Reference Loading

For detailed guides, load the appropriate reference file using the Read tool:

| Topic | File | When to Load |
|-------|------|--------------|
| Custom agents | `./references/agents.md` | Creating/configuring agents |
| Custom commands | `./references/commands.md` | Creating slash commands |
| MCP servers | `./references/mcp-servers.md` | Adding external tool integrations |
| Permissions | `./references/permissions.md` | Configuring tool permissions |
| AGENTS.md rules | `./references/rules.md` | Project-specific instructions |
| Skills | `./references/skills.md` | Creating SKILL.md definitions |

**Online docs:** Use `webfetch` to load `https://opencode.ai/docs/<topic>/`

---

## Quick Configuration Patterns

### Variable Substitution

```json
{
  "model": "{env:OPENCODE_MODEL}",
  "provider": {
    "anthropic": {
      "options": { "apiKey": "{env:ANTHROPIC_API_KEY}" }
    }
  }
}
```

### File References

```json
{
  "instructions": ["./guidelines.md", "docs/*.md"],
  "agent": {
    "build": { "prompt": "{file:./prompts/build.txt}" }
  }
}
```

### Common Config Locations

| Component | JSON Config | Markdown Alternative |
|-----------|-------------|----------------------|
| Model | `opencode.json` `model` field | — |
| Agent | `opencode.json` `agent` field | `~/.config/opencode/agents/<name>.md` |
| Command | `opencode.json` `command` field | `~/.config/opencode/commands/<name>.md` |
| Skill | — | `skills/<name>/SKILL.md` |
| Rules | `instructions` | `AGENTS.md` |
| MCP | `opencode.json` `mcp` field | — |

---

## Common Tasks Quick Reference

| Task | Action |
|------|--------|
| Change model | Set `"model": "provider/model-id"` in opencode.json |
| Add MCP | Add to `mcp` key in opencode.json |
| Create agent | `opencode agent create` or `~/.config/opencode/agents/<name>.md` |
| Make command | `~/.config/opencode/commands/<name>.md` |
| Set rules | AGENTS.md in project root |

---

**For step-by-step guides, read the appropriate file from `./references/`**
