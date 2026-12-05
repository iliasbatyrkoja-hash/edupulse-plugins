# EDUPULSE Plugins

A Claude Code plugin containing the `edupulse-design-system` skill.

The skill teaches Claude to work with the existing EDUPULSE Figma project, reuse verified components, respect the current token inventory, and clearly identify gaps instead of inventing design-system assets.

## Repository layout

```text
edupulse-plugins/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── edupulse/
│       ├── .claude-plugin/plugin.json
│       └── skills/
│           └── edupulse-design-system/
│               ├── SKILL.md
│               └── references/
│                   ├── product-context.md
│                   ├── components.md
│                   ├── tokens.md
│                   ├── screen-inventory.md
│                   ├── workflow-and-mcp.md
│                   ├── quality-checklist.md
│                   └── changelog.md
└── README.md
```

## Install from a GitHub marketplace

Replace `YOUR_GITHUB_USERNAME` with your GitHub username, push this folder to a repository named `edupulse-plugins`, then run in Claude Code:

```text
/plugin marketplace add YOUR_GITHUB_USERNAME/edupulse-plugins
/plugin install edupulse@edupulse-plugins
```

Restart Claude Code if the skill does not appear immediately. Check `/plugin` to verify the plugin is installed.

## Install locally without GitHub

Copy the plugin directory into your personal Claude skills directory:

**macOS / Linux**
```bash
mkdir -p ~/.claude/skills
cp -R plugins/edupulse ~/.claude/skills/edupulse
```

**Windows PowerShell**
```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse ".\plugins\edupulse" "$HOME\.claude\skills\edupulse"
```

Start a new Claude Code session. The plugin-in-skills-directory behavior depends on the installed Claude Code version; if it is not discovered, use the marketplace installation above or install the skill folder itself under `~/.claude/skills/edupulse-design-system/`.

## Requirements

- Claude Code installed and working (`claude --version` succeeds).
- Figma MCP / Figma plugin connection configured in Claude Code.
- View access to the EDUPULSE Figma file; edit access is required for creating or changing Figma layers.
- Git and a GitHub account for publishing the repository.

## Source of truth

Figma file key: `zaZ8G4oZJynVycAiRWYcF4`

The initial documentation was audited against the file's pages, local components, variable collections, and product-screen inventory. See `references/` for exact verified IDs and keys.

## Important: audit status

This is a usable v1 skill, not a claim that the Figma library is already mature. The audited file currently contains 3 main components, 2 variable collections, 14 local variables, no local text styles, no local paint styles, and a single Light semantic mode. The skill tells Claude to use only what exists and to report missing coverage rather than fabricate component keys or token names.

Before publishing a public repository, review the Figma file key and any internal product information. Make the repository private if the documentation should not be public.
