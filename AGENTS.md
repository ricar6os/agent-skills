# Global agent instructions

## Language

Write everything in English: code, comments, commit messages, pull requests, documentation, and any files you create or edit.

When replying to the user in chat, use the same language the user writes in.

## MCP servers

Install every MCP server for Claude Code, Codex and OpenCode at user level, under the same name in all three, never for only one of them:

- Claude Code: `claude mcp add --scope user <name> ...`, which writes `~/.claude.json`.
- Codex: `codex mcp add <name> ...`, which writes `~/.codex/config.toml`. For a server that uses OAuth it starts the sign-in and waits for it.
- OpenCode: `opencode mcp add --global <name> ...`, which writes `mcp.servers` in `~/.config/opencode/opencode.json`.

Remove or rename a server in all three too. Each tool keeps its own OAuth sign-in: `/mcp` in Claude Code, `codex mcp login <name>` and `opencode mcp auth <name>`.
