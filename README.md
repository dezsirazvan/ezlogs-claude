# EZLogs for Claude Code

Your app's activity log in every coding session: who did what, what failed and why, what changed at a deploy.
Read-only, over MCP.

```bash
claude plugin marketplace add dezsirazvan/ezlogs-claude
claude plugin install ezlogs@ezlogs
```

Then, in a session, run `/mcp`, choose `ezlogs` and sign in to EZLogs in the browser. Claude reads only the company
you choose there, and never changes anything in your app.

The plugin adds:
- the EZLogs MCP server (`https://app.ezlogs.io/mcp`, OAuth, no key in any file);
- the `ezlogs` skill, which tells Claude when to read what really happened:
  - before changing code (`usage_by_code`, `flow`);
  - on a person's report (`actor_timeline`, `get_action`);
  - when asked what is broken (`failures`, `stuck`);
  - after a deploy (`changes`).

No EZLogs account yet? Install the capture library for your stack first: https://ezlogs.io

## Cursor, Codex and other agents

- Cursor: copy `extras/cursor-ezlogs.mdc` to `.cursor/rules/ezlogs.mdc` in your project, and add the MCP server
  `https://app.ezlogs.io/mcp` in Cursor's MCP settings.
- Any agent that reads `AGENTS.md`: paste `extras/AGENTS.snippet.md` into it.

License: MIT.
