---
name: act-for-me
description: Act on your own Knowasiak account: post, comment, follow, or message. Sign in first if needed, then show the exact text and recipient and get a yes before anything other people can see.
---

# Act for me

The user wants the assistant to do something on their Knowasiak account.

## What this skill does

It uses the `knowasiak` MCP server's `knowasiak` tool with `query: "act_for_me"`.

## Sign in

If the user is not signed in, the server responds with a sign-in link. Show the user the link and ask them to sign in on knowasiak.com. Do not try to sign in on their behalf or ask for a password. If the user needs a new account, the sign-in flow also offers to create one.

## Show before you act

For anything other people will see - a post, a comment, a follow, or a message - first show the user the exact text, the recipient (if any), and where it will appear. Wait for a clear yes. If they edit the text, show the new text again and wait for a yes.

## Call the tool

Call it with exactly these arguments, using the values the user approved:

```json
{"query": "act_for_me", "instructions": "<what to do, with the exact text and recipient>", "max_results": 5}
```

## After acting

Show the user what happened and, if the server returned one, a link to the post, comment, or profile.
