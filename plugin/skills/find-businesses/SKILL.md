---
name: find-businesses
description: Find suppliers, service providers, agencies and partners on Knowasiak's business community by what they do and where they are. Use when someone wants to find a business, a supplier, a company that offers a service or product, or to compare businesses. The skill gives the tools and exact tool call shape.
---

# Find businesses

The user wants to find businesses on Knowasiak.

## Tool

Use the `knowasiak` MCP server's `knowasiak` tool. Call it with exactly these arguments:

```json
{"query": "businesses", "search_query": "<what the user is looking for>", "location_query": "<city or country, or omit>", "latitude": "<number, or omit>", "longitude": "<number, or omit>", "max_results": 5}
```

- If the user named a place, pass it as `location_query` (for example `"Toronto"` or `"Canada"`) and leave `latitude`/`longitude` out.
- If the user did not name a place, pass only `search_query` and `max_results` (this is the search's default scope).
- Do not search by product category unless the user asked for it; use `search_query` for the type of business or service.

## Show the results

Present a short table of the top results with name, location, and what they do, then offer to open the profile, website, or show contact details for any of them.

## After the search

Ask the user whether they want to add a message or request with any of the found businesses, or explore by following them.
