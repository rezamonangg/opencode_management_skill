# Rules (AGENTS.md)

## Overview

AGENTS.md provides project-specific instructions to customize LLM behavior.

## File Locations

| Location | Scope |
|----------|-------|
| `./AGENTS.md` | Project-specific rules |
| `~/.config/opencode/AGENTS.md` | Global user rules |
| `./CLAUDE.md` | Claude Code compatibility |

## Initialization

```bash
# In TUI
/init
```

Scans project and generates AGENTS.md automatically.

## Example

```markdown
# Project Name

This is a TypeScript monorepo using bun workspaces.

## Project Structure
- `packages/core/` - Shared utilities
- `packages/functions/` - Lambda functions
- `packages/web/` - Frontend app

## Code Standards
- Use TypeScript strict mode
- Follow ESLint rules
- Write tests for new features

## Conventions
- Import shared modules as `@my-app/core`
- Use bun for package management

## External References
For API patterns: @docs/api-standards.md
For testing: @docs/testing-guidelines.md
```

## Custom Instructions via Config

```json
{
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines.md",
    ".cursor/rules/*.md"
  ]
}
```

## Remote Instructions

```json
{
  "instructions": [
    "https://raw.githubusercontent.com/org/repo/main/rules.md"
  ]
}
```

Remote instructions fetch with 5 second timeout.

## Precedence

1. Local `AGENTS.md` (project root)
2. Global `~/.config/opencode/AGENTS.md`
3. `CLAUDE.md` (compatibility fallback)

## File References in AGENTS.md

Teach OpenCode to load external files on demand:

```markdown
## External Guidelines
- For TypeScript: @docs/typescript-guidelines.md
- For React: @docs/react-patterns.md

CRITICAL: When you encounter @file references, use Read tool to load them
when relevant to the current task.
```

## Claude Code Compatibility

OpenCode reads from `.claude/` as fallback:

| OpenCode | Claude Code |
|----------|-------------|
| `~/.config/opencode/AGENTS.md` | `~/.claude/CLAUDE.md` |
| `~/.config/opencode/skills/` | `~/.claude/skills/` |

Disable with:
```bash
OPENCODE_DISABLE_CLAUDE_CODE=1
```

## Online Reference

Full docs: `https://opencode.ai/docs/rules/`
