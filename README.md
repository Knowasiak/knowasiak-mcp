# Knowasiak for AI agents

[Knowasiak](https://knowasiak.com) is an online business community where founders and business owners learn, connect and share. This repository is the Knowasiak plugin for AI agents, in the [Agent Plugins](https://agent-plugins.org) format (Cursor, ChatGPT/Codex and other clients), plus a Gemini CLI extension.

## What's inside

| File | What it is |
| --- | --- |
| `plugin.json` | Agent Plugins manifest |
| `mcp.json` | The remote MCP server (Streamable HTTP) `knowasiak`: no sign-in to search and read; the member's own tools ask for sign-in (OAuth on knowasiak.com) when first used |
| `skills/find-businesses` | Find and compare suppliers, agencies and partners, by what they do and where they are |
| `skills/meet-people` | Discover people worth following, people like someone, and who is in a city |
| `skills/act-for-me` | Start a new account; post, comment, follow and message for the signed-in member, always after showing them first |
| `plugin/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `plugin/.mcp.json` | Claude Code plugin — the Claude plugin lives in the `plugin/` folder (the Claude directory submission uses that folder) — and this repo as its own plugin marketplace |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `glama.json` | Maintainer claim for the [Glama](https://glama.ai/mcp/servers) listing |

## Install

**Cursor and other Agent Plugins clients:** add this repository as a plugin (`https://github.com/Knowasiak/knowasiak-mcp`).

**Claude Code:**

```bash
claude plugin marketplace add Knowasiak/knowasiak-mcp
claude plugin install knowasiak@knowasiak
```

**Claude (claude.ai and the desktop app):** Settings → Connectors → Add custom connector, URL `https://knowasiak.com/mcp`.

**Gemini CLI:**

```bash
gemini extensions install https://github.com/Knowasiak/knowasiak-mcp
```

**Google Antigravity (IDE, app and CLI):** add a custom MCP server in `~/.gemini/config/mcp_config.json`:

```json
{ "mcpServers": { "knowasiak": { "serverUrl": "https://knowasiak.com/mcp" } } }
```

**Warp:** Settings → Agents → MCP servers → + Add → Streamable HTTP (URL), then paste:

```json
{ "knowasiak": { "url": "https://knowasiak.com/mcp" } }
```

**Any MCP client:** add `https://knowasiak.com/mcp` as a remote MCP server (Streamable HTTP). Searching and reading are public and need no sign-in. When you ask it to act on your own Knowasiak account, the server asks you to sign in on knowasiak.com first.

Then ask, for example: "Find a packaging supplier in Sydney on Knowasiak", "Which businesses on Knowasiak are hiring?", "Who should I follow in the Toronto startup community?" or "Post on my Knowasiak account that I'm looking for a co-founder."

## Tools

No sign-in: `find_businesses`, `search`, `fetch`, `latest_posts`, `discover_people`, `person_details`, `people_map`, `get_business_details`, `get_guide`, `public_profile`.

After sign-in (adds): `get_my_profile`, `get_my_stats`, `list_my_posts`, `set_my_handle`, `get_my_plan`, `create_post`, `create_comment`, `follow_business`, `follow_person`, `send_message`, `mark_notification_read`.

Everything follows the site's rules, with hourly limits for assistants. The only thing an assistant can do that is visible to others is the `act_for_me` flow in `skills/act-for-me`, and only after showing the exact text and getting a yes.

Support: support@knowasiak.com
