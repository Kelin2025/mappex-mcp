# Mappex — Game Design & Steam Research MCP Server

Hosted remote Streamable HTTP [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Mappex](https://mappex.ai)** — the data-backed toolchain for game designers, producers, and indie studios.

Connect Claude Code, Claude Desktop, Codex, Cursor, VS Code, or Windsurf to Mappex so your agents can query shipped Steam game breakdowns, system-level player feedback, mechanic benchmarks, PC game publisher portfolios, and your own connected project design docs and playtest analytics.

- **Remote Endpoint:** `https://mappex.ai/api/mcp` (`streamable-http`, no local server required)
- **Documentation:** https://mappex.ai/features/mcp
- **Free Live Example:** [Nine Sols Full Game Design Breakdown](https://mappex.ai/game/1809540/overview)
- **Pricing:** New verified accounts start with **40 free trial credits** (40 MCP data calls). After that, 1 credit per successful data call (**1 USD per 100 calls**). Setup, status checks, drafts, and previously purchased results are free.

## Quick Setup (30 seconds)

1. Sign in and create an API key at [mappex.ai/integrations/mcp](https://mappex.ai/integrations/mcp) (or Project Settings → MCP for a project-scoped key).
2. Add the remote server to your client:

### Claude Code
```bash
claude mcp add --transport http mappex "https://mappex.ai/api/mcp?api_key=YOUR_API_KEY"
```

### Codex CLI
```bash
codex mcp add mappex --url "https://mappex.ai/api/mcp?api_key=YOUR_API_KEY"
```

### Cursor / Claude Desktop / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "mappex": {
      "url": "https://mappex.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

3. Reload tools in your client and verify the connection with a free `get_mcp_status` call.

## What Your Agents Can Query

- **Shipped Steam Game Breakdowns:** System-level Satisfaction scores (combat, progression, bosses, UI, pacing), design pillars, key tensions, learnings, and audience clusters.
- **Cross-Game & Niche Research:** Search synthesized player insights and mechanics across shipped titles, compare feedback segments, and benchmark Steam tag niches.
- **Concept Validation & Mechanic Research:** Read claimed Blitz pitch reports, or prepare and run Blitz, Slice, and game analysis drafts.
- **PC Game Publishers:** Search active PC game publishers by Steam portfolio, tags, funding ranges, and verified pitch intake criteria.
- **Connected Project Workspace:** With a project-scoped key, read your synced design documents (local folder or Notion) and Unity/Godot playtest analytics alongside shipped-game evidence.

## License

MIT — see [LICENSE](./LICENSE).
