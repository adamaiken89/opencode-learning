# OpenCode Learning Playground

This repo is a sandbox for learning and experimenting with OpenCode.

## Available features

- **Commands**: `/test`, `/review`, `/commit` — run via TUI
- **Agents**: `@code-reviewer`, `@docs-writer`, `@explorer` — invoke via @ mention
- **Skills**: `git-release` — auto-loaded when preparing releases
- **MCP**: context7 (docs search), gh_grep (code search) — enable in opencode.json
- **Plugins**: env-protection, notification — check `.opencode/plugins/`

## Tips

- Use `/help` in the TUI to see all available commands
- Use `Tab` to switch between Build and Plan agents
- Use `@subagent-name` to invoke a subagent
- Run `opencode mcp list` to see MCP connections
