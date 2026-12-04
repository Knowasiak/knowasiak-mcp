# Knowasiak for AI agents

[Knowasiak](https://knowasiak.com) is an online business community where founders and business owners learn, connect and share. This repository is the Knowasiak plugin for AI agents, in the [Agent Plugins](https://agent-plugins.org) format (Cursor, ChatGPT/Codex and other clients), plus a Gemini CLI extension.

## What's inside

| File | What it is |
|---|---|
| `plugin.json` | Agent Plugins manifest |
| `mcp.json` | The remote MCP server (Streamable HTTP) `knowasiak`: no sign-in to search and read; the member's own tools ask for sign-in (OAuth on knowasiak.com) when first used |
| `skills/find-businesses` | Find and compare suppliers, agencies and partners, by what they do and where |
| `skills/meet-people` | Discover people worth following, people like someone, and who is in a city |
| `skills/act-for-me` | Start a new account; post, comment, follow and message for the signed-in member, always after showing them first |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin, and this repo as its own plugin marketplace |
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

**Any MCP client:** add `https://knowasiak.com/mcp` as a remote MCP server (Streamable HTTP). Searching and reading need no sign-in. The member's own tools answer `401` with an OAuth challenge until the person signs in on Knowasiak's page (ChatGPT gets its `mcp/www_authenticate` result instead). A client that can only sign in when it connects can use `https://knowasiak.com/mcp/account`, which asks for sign-in straight away.

Then ask, for example: "Find a packaging supplier in Sydney on Knowasiak", "Which businesses on Knowasiak are in Dubai?", "Find people like @AdityaGaurav on Knowasiak".

## Tools

No sign-in: `find_businesses`, `search`, `fetch`, `latest_posts`, `discover_people`, `person_details`, `people_map`, `people_in_place`, and `create_account`, which starts a free account: it returns a one-time link where the person checks the details and creates the account themselves (Google, or email and their own password). Help guides are MCP resources; a few prompts are included.

After sign-in (adds): `get_my_profile`, `get_my_stats`, `list_my_posts`, `set_my_handle`, `get_my_plan`, `create_post` (up to 4 pictures), `edit_my_post`, `delete_my_post`, `comment_on_post`, `mark_useful`, `update_my_profile`, `follow`, `unfollow`, `list_my_connections`, `my_network_map`, `list_notifications`, `list_saved_posts`, `list_conversations`, `read_conversation`, `send_message`.

Everything follows the site's rules, with hourly limits for assistants. The only thing an assistant can delete is one of the member's own posts, when they ask. Details, limits and privacy: https://knowasiak.com/help/connect-your-ai-assistant · Server card: https://knowasiak.com/.well-known/mcp/server-card.json · Official MCP Registry: `com.knowasiak/knowasiak`.

Support: support@knowasiak.com
