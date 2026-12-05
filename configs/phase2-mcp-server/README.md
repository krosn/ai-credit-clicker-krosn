# Phase 2: connect Claude Code to the game's MCP server

1. In the game repo (`ai-credit-clicker`), run `npm start`. The MCP server listens on `http://localhost:3939/mcp`.
2. Connect Claude Code, either way:
   - `claude mcp add --transport http ai-credit-clicker http://localhost:3939/mcp`
   - or copy [`.mcp.json`](.mcp.json) into the folder you launch `claude` from (Claude Code asks you to approve project servers the first time).
3. In Claude Code, run `/mcp` and check `ai-credit-clicker` shows as connected.
4. Burn through the Management budget in the game and pitch for Series A. The sidebar's MCP panel says "Server online".
5. Ask Claude something like: "Use the ai-credit-clicker tools to burn credits 10 times, each with a funny reason."

Notes to fill in as I play: what `tools/list` looked like, what happened when the game was closed, how many calls to finish Series A.
