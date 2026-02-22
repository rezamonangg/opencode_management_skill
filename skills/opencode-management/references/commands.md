# Custom Commands

## Overview

Custom commands are reusable prompts triggered via `/command-name` in the TUI.

## Configuration

### JSON (opencode.json)

```json
{
  "command": {
    "test": {
      "template": "Run tests with coverage. Focus on failing tests.",
      "description": "Run tests with coverage",
      "agent": "build",
      "model": "anthropic/claude-haiku-4-5"
    }
  }
}
```

### Markdown (~/.config/opencode/commands/test.md)

```markdown
---
description: Run tests with coverage
agent: build
---
Run the full test suite with coverage report.
Focus on failing tests and suggest fixes.
```

## Template Syntax

| Syntax | Description | Example |
|--------|-------------|---------|
| `$ARGUMENTS` | All arguments | `/component Button` → `Button` |
| `$1`, `$2`... | Positional args | `/create file dir content` |
| ``!`command` `` | Shell output | `` !`git log --oneline -5` `` |
| `@file` | File reference | `@src/index.ts` |

## Example: Component Generator

```markdown
---
description: Create a new React component
agent: build
---
Create a React component named $ARGUMENTS:
- TypeScript with proper typing
- Include basic structure
- Add to @src/components/index.ts
```

Usage: `/component Button`

## Example: With Shell Output

```markdown
---
description: Analyze recent changes
---
Recent git commits:
!`git log --oneline -10`

Review these changes and suggest improvements.
```

## Example: With Arguments

```markdown
---
description: Create a file with content
---
Create a file named $1 in directory $2 with content: $3
```

Usage: `/create-file config.json src "{ \"key\": \"value\" }"`

## Options

| Option | Description |
|--------|-------------|
| `template` | Required. The prompt content |
| `description` | Shown in TUI autocomplete |
| `agent` | Which agent executes |
| `model` | Override model |
| `subtask` | Force subagent invocation |

## Overriding Built-in Commands

Custom commands can override built-in ones (`/init`, `/undo`, etc.) by using the same name.

## Online Reference

Full docs: `https://opencode.ai/docs/commands/`
