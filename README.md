# OysterAgent

An LLM-powered coding agent for the terminal. OysterAgent connects to Anthropic or OpenAI-compatible APIs and gives the model hands-on access to your codebase through built-in tools (shell, file I/O, search) and optional MCP servers.

## Quick start

```bash
# 1. Add a provider and model
oysteragent config provider add anthropic --kind anthropic --api-key sk-ant-...
oysteragent config model add anthropic claude-sonnet-4-5-20250929 --default

# 2. Chat
oysteragent chat "explain what src/main.rs does"

# 3. Continue the same session
oysteragent chat "now refactor it" --session 1
```

### Manage sessions

```bash
oysteragent session list
oysteragent session show 1
oysteragent session delete 1
```

### Add an MCP server

```bash
# stdio server (global)
oysteragent config mcp add-stdio my-server --command python --args -m --args my_module

# http server (project-scoped)
oysteragent config mcp add-http remote --url https://example.com/mcp --project

# list all servers
oysteragent config mcp list
```

## Configuration

All provider and model settings are stored in a local SQLite database.

| Item | Location |
|---|---|
| Database | `%APPDATA%\com.oystertec.oysteragent\oysteragent.db` |
| Global MCP config | `%APPDATA%\com.oystertec.oysteragent\mcp.json` |
| Project MCP config | `.mcp.json` (working directory) |
| Project instructions | `AGENTS.md` (working directory, auto-included in system prompt) |
| Global skills | `~/.agents/skills/<name>/SKILL.md` |
| Project skills | `.agents/skills/<name>/SKILL.md` |

### Providers

```bash
oysteragent config provider add <name> --kind <anthropic|openai> --api-key <key> [--api-base <url>]
oysteragent config provider list
oysteragent config provider update <name> [--api-key <key>] [--api-base <url>]
oysteragent config provider remove <name>
```

`--kind anthropic` defaults to `https://api.anthropic.com`. `--kind openai` defaults to `https://api.openai.com/v1`. Use `--api-base` to point at any compatible endpoint.

### Models

```bash
oysteragent config model add <provider> <model_id> [--display-name <name>] [--default]
oysteragent config model list [--provider <name>]
oysteragent config model set-default <provider> <model_id>
oysteragent config model remove <provider> <model_id>
```

### MCP servers

```bash
oysteragent config mcp add-stdio <name> --command <cmd> [--args <arg>...] [--env KEY=VAL...] [--project]
oysteragent config mcp add-http <name> --url <url> [--headers KEY=VAL...] [--auth oauth] [--project]
oysteragent config mcp remove <name> [--project]
oysteragent config mcp list
```

Servers added with `--project` are written to `.mcp.json` in the working directory. Otherwise they go to the global config. At runtime both are merged, with project-scoped servers taking precedence.

HTTP servers can use `--auth oauth` for OAuth 2.1 authentication:

```bash
oysteragent auth login <server-name>
oysteragent auth status
oysteragent auth logout <server-name>
```

### Show everything

```bash
oysteragent config show
```

## Built-in tools

The agent has access to the following tools during a chat session:

| Tool | Description |
|---|---|
| `bash` | Execute shell commands |
| `read_file` | Read file contents |
| `write_file` | Create or overwrite files |
| `edit_file` | Apply targeted string replacements |
| `glob` | Find files by pattern |
| `grep` | Search file contents with regex |
| `task` | Spawn a subagent for focused work |

MCP servers contribute additional tools, namespaced as `servername__toolname`.

## System requirements

- **OS:** Windows 10 or later. macOS and Linux support is planned.
- **Arch:** x86_64

## License

Copyright (c) 2026 Oystertec. All rights reserved.
