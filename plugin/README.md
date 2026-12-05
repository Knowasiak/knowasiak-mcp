# Knowasiak for Claude

Knowasiak is a business community where founders and business owners get discovered, connect, and grow. This plugin connects Claude to Knowasiak's hosted MCP server so you can find businesses, suppliers and founders, discover people worth following, see who is where on the people map, and read public profiles, posts and help guides in full, right inside Claude.

## What this plugin does

- It runs no local code. There are no scripts, hooks, commands or local servers in this plugin: only skills (Markdown) and one remote MCP server connection.
- It connects over HTTPS to one endpoint only: `https://knowasiak.com/mcp` (Streamable HTTP).
- Searching and reading are public and need no sign-in. When you ask it to act on your own Knowasiak account (post, comment, follow, message, or start an account), the server asks you to sign in on knowasiak.com with OAuth first. Nothing is posted, sent or changed without that sign-in, and the act-for-me skill shows you the exact text and recipient and waits for your yes before anything other people can see.
- Data sent to the server is what you ask for: your search terms, and the content you approve for posting. No credentials are stored in the plugin, and no data goes anywhere else.

## Skills included

- **find-businesses**: find suppliers, agencies, service providers or partners, optionally in a city or country, and compare them.
- **meet-people**: find founders and business owners worth following or meeting, people like someone, or who is in a place or industry.
- **act-for-me**: act on your own Knowasiak account after sign-in, with a show-and-confirm step before anything public.

## Support

Docs: https://knowasiak.com/help/connect-your-ai-assistant
Privacy: https://knowasiak.com/privacy_policy · Terms: https://knowasiak.com/terms_of_use · Contact: support@knowasiak.com
