# Skills

## Overview

Skills are on-demand instruction sets loaded via the `skill` tool.

## File Structure

```
skills/
└── my-skill/
    ├── SKILL.md              # Required
    └── references/           # Optional supporting files
        └── guide.md
```

## SKILL.md Format

```markdown
---
name: my-skill
description: What this skill does and when to use it
license: Apache-2.0
metadata:
  audience: developers
  version: 1.0
---

# Skill Title

Instructions, guidelines, examples...
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Skill identifier (lowercase, hyphens) |
| `description` | Yes | When to use this skill (1-1024 chars) |
| `license` | No | License identifier |
| `metadata` | No | Custom key-value pairs |
| `compatibility` | No | Compatibility info |

## Discovery Locations

| Location | Scope |
|----------|-------|
| `.opencode/skills/*/SKILL.md` | Project |
| `~/.config/opencode/skills/*/SKILL.md` | Global |
| `.claude/skills/*/SKILL.md` | Claude Code compat |
| `.agents/skills/*/SKILL.md` | Agent compat |

## Name Validation

- 1-64 characters
- Lowercase alphanumeric only
- Single hyphen separators
- No leading/trailing hyphens
- No consecutive hyphens

Regex: `^[a-z0-9]+(-[a-z0-9]+)*$`

**Must match directory name!**

## Permission Control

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

## Per-Agent Override

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": { "internal-*": "allow" }
      }
    }
  }
}
```

## Disable Skill Tool

```json
{
  "agent": {
    "my-agent": {
      "tools": { "skill": false }
    }
  }
}
```

## On-Demand Loading Pattern

Reference additional files for lazy loading:

```markdown
# Main Skill Content

## References
For detailed guides:
- Agents: `./references/agents.md`
- Commands: `./references/commands.md`
```

Agent loads these via Read tool when needed.

## Troubleshooting

If skill doesn't appear:
1. Verify `SKILL.md` is uppercase
2. Check frontmatter has `name` and `description`
3. Ensure name matches directory name
4. Check permissions (`deny` hides skill)

## Online Reference

Full docs: `https://opencode.ai/docs/skills/`
