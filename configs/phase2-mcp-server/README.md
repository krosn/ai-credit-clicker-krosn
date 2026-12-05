# Phase 2: connect Claude Code to the game (and your own MCP server)

Phase 2 changed: **I write the MCP server** (`../../phase2-server/`), and Claude Code connects to the *game*, which forwards to my server and watches the traffic.

1. **My server first.** In this repo: `cd phase2-server && npm install && npm start`. It listens on `http://localhost:3940/mcp`.
2. **Then the game.** In the game repo (`ai-credit-clicker`), run `npm start`. The game proxy listens on `http://localhost:3939/mcp`. (Starting the game first also works, Claude Code just gets a "could not reach your MCP server" error until mine is up.)
3. **Then Claude Code**, connected to the **game's** URL, either way:
   - `claude mcp add --transport http ai-credit-clicker http://localhost:3939/mcp`
   - or copy [`.mcp.json`](.mcp.json) into the folder you launch `claude` from.
4. In Claude Code, run `/mcp` and check `ai-credit-clicker` shows as connected. After every server change, restart my server and reconnect with `/mcp`.
5. Burn through the Management budget and pitch Series A. Open **Product Milestones** in the game and work through the list; the **Protocol console** shows each message.

Notes to fill in as I play: what `tools/list` looked like with the stub tools, what Claude did with a vague description, whether Claude Code sent the `elicitation` capability, which milestones were hardest.
