---
name: meet-people
description: Find founders and business owners worth following or meeting on Knowasiak, people like someone ("Show similar"), or who is in a city, by industry or by what they are here for. Use for networking, finding peers in an industry, or exploring a market.
---

# Meet people

The user wants to find people on Knowasiak.

## Tool

Use the `knowasiak` MCP server's `knowasiak` tool. Call it with exactly these arguments:

```json
{"query": "people", "search_query": "<what the user is looking for>", "location_query": "<city or country, or omit>", "latitude": "<number, or omit>", "longitude": "<number, or omit>", "max_results": 5}
```

- If the user named a place, pass it as `location_query` (for example `"Toronto"` or `"Canada"`) and leave `latitude`/`longitude` out.
- If the user did not name a place, pass only `search_query` and `max_results` (this is the search's default scope).
- For "people like [name]" searches, put the person's name in `search_query`.

## Show the results

Present a short table of the top results with name, headline, and location, then offer to open their profile or follow them (following is a sign-in action).

## After the search

Ask the user whether they want to add a message or request with any of the found people, or to find more people like them.
