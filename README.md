# OpenCode Skills Repository

Repository for custom OpenCode agent skills.

## Skills

### opencode-management

Guide for managing OpenCode configuration, agents, skills, commands, MCP servers, and plugins.

**Usage:** Use when configuring OpenCode, creating custom agents, adding MCP servers, or troubleshooting setup.

## Installation

### Option 1: Clone directly to skills directory

```bash
mkdir -p ~/.config/opencode/skills/rezamonangg
git clone https://github.com/rezamonangg/opencode_management_skill.git /tmp/ocskill
cp -r /tmp/ocskill/skills/opencode-management ~/.config/opencode/skills/rezamonangg/
rm -rf /tmp/ocskill
```

### Option 2: Symlink for development

If you're developing this skill locally:

```bash
mkdir -p ~/.config/opencode/skills/rezamonangg
ln -s $(pwd)/skills/opencode-management ~/.config/opencode/skills/rezamonangg/opencode-management
```

## Structure

```
opencode_management_skill/
├── README.md
├── skills/
│   └── opencode-management/
│       ├── SKILL.md              # Core skill file
│       └── references/           # On-demand reference docs
│           ├── agents.md
│           ├── commands.md
│           ├── mcp-servers.md
│           ├── permissions.md
│           ├── rules.md
│           └── skills.md
└── template/
    └── SKILL.md                  # Template for new skills
```

## Creating New Skills

Use the template in `template/SKILL.md` as a starting point.
