# Privacy

Caddie collects no data. It has no server, no analytics, and no telemetry. Its skills,
agents, hooks, and mods run on your machine inside Claude Code, Codex, or OpenCode, and
nothing they read is sent to the plugin's author.

Some features hand data to services you already use, under those services' own terms:

- **Harvest MCP server.** Caddie configures `https://api.harvestapp.com/mcp`. When you
  authorize it and a session calls its tools, the requests go to Harvest and are governed
  by [Harvest's privacy policy](https://www.getharvest.com/privacy-policy).
- **`generate-image`** (Claude Code only) sends your image prompt to ChatGPT through your
  logged-in Codex CLI, under your OpenAI account's terms.
- **`adversarial-review`** and other delegating skills send code from your checkout to
  whichever model provider your host is configured to use.

Your host application (Claude Code, Codex, OpenCode, or T3 Code) handles model requests
under its own privacy policy.
