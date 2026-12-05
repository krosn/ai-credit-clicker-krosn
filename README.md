# AI Credit Clicker: krosn's Player Workspace

This is my player workspace for [AI Credit Clicker](https://github.com/krosn/ai-credit-clicker), the clicker game about burning AI credits that teaches MCP, OAuth and XAA.

The game repo holds the game. This repo holds everything **I** build to beat it:

- `phase2-server/`: my own MCP server for phase 2 (started from the game's starter)
- MCP client configs (e.g. connecting Claude Code to the game)
- Custom MCP clients that automate burning (timers, batching, etc.)
- OAuth / authorization setup for unlocked tools
- Connections to external MCP servers for the bonus phase
- Notes on what I learned at each phase

## Quick start (phase 2)

Start in this order:

1. **My MCP server:** `cd phase2-server && npm install && npm start` (listens on `http://localhost:3940/mcp`).
2. **The game:** in a clone of [ai-credit-clicker](https://github.com/krosn/ai-credit-clicker), `npm install && npm start`, then open `http://localhost:5173`.
3. **Claude Code:** `claude mcp add --transport http ai-credit-clicker http://localhost:3939/mcp` (the game's URL, not my server's), then `/mcp` to check it's connected.

Details: [`configs/phase2-mcp-server`](configs/phase2-mcp-server/README.md) and the game repo's `docs/mcp-server.md`.

## Layout (suggested)

```
phase2-server/   my phase 2 MCP server
configs/   client configs for each phase
clients/   custom MCP clients I write
notes/     learning notes per phase
```
