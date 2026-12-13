# cinder.fi MCP

Tax-aware retirement planning for Canada and the US, available as a [Claude Code plugin](#claude-code-plugin), an [Agent Skills](https://agentskills.io) skill, and a [Model Context Protocol](https://modelcontextprotocol.io/) server.

Compatible with Claude Code, Cursor, VS Code Copilot, OpenAI Codex, Gemini CLI, Goose, and any other MCP- or [Agent Skills-compatible](https://agentskills.io/clients) agent.

## What it does

111+ tools (113 with context facts enabled) across stateless calculators, saved plan/budget/transaction reads, and opt-in undoable writes:
- Retirement projections (singles + couples, free on all tiers)
- CPP / OAS / Social Security timing
- Tax calculations (all Canadian provinces + US states)
- GIS eligibility and clawback analysis
- RRSP meltdown / Roth conversion strategy
- Saved plan, account, budget, recurring bill, and transaction reads (`get_my_*`, `search_transactions`)
- Opt-in undoable plan, scenario, life-event, and budget writes (with dry-run previews and 30-day `undo_change`)
- Monte Carlo simulation (Pro)
- Withdrawal order and pension-split optimization (Pro)
- Historical backtesting (market windows since 1928, Pro)
- Purchase and windfall impact simulators
- Scenario comparison (Pro)
- Personalized retirement insights

## Gemini CLI extension

Install cinder.fi directly in Gemini CLI (bundles the remote Streamable HTTP MCP server + `GEMINI.md` tool-routing instructions):

```bash
gemini extensions install https://github.com/cinderfi/cinderfi-mcp
```

Then authenticate inside Gemini CLI with `/mcp auth cinderfi` (OAuth 2.1 — opens `app.cinder.fi` in your browser, no manual API key needed).

## Claude Code plugin

The fastest path in Claude Code — installs the MCP server plus a
retirement-planning skill that sequences the tools:

```
/plugin marketplace add cinderfi/cinderfi-mcp
/plugin install cinderfi@cinderfi
```

Then set your key so the server authenticates:

```
export CINDERFI_MCP_KEY=your_api_key   # from https://cinder.fi/mcp
```

Agents that support the [auth.md](https://cinder.fi/auth.md) protocol can also
register for their own credential through a user-approved claim ceremony — no
pasted key required.

## Get started (any client)

1. Get a free API key at **[cinder.fi/mcp](https://cinder.fi/mcp)**
2. Connect your agent to `https://mcp.cinder.fi/mcp`

### Claude Desktop

```json
{
  "mcpServers": {
    "cinderfi": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.cinder.fi/mcp"],
      "env": {
        "AUTHORIZATION": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Any MCP-compatible client

- **Endpoint:** `https://mcp.cinder.fi/mcp`
- **Auth:** `Authorization: Bearer YOUR_API_KEY` (or the [auth.md](https://cinder.fi/auth.md) registration flow)
- **Transports:** Streamable HTTP, SSE

## Pricing

| | Free | Pro |
|--|------|-----|
| Calls/day | 5 | 500 |
| Single & couples calculators | ✅ | ✅ |
| Saved plan, budget & transaction reads | ✅ | ✅ |
| Monte Carlo | — | ✅ |
| Optimizer & pension splitting | — | ✅ |
| Historical backtest | — | ✅ |
| Scenario comparison | — | ✅ |
| Opt-in undoable writes | — | ✅ |

→ [Get API key](https://cinder.fi/mcp) · [Pricing](https://cinder.fi/pricing) · [Interactive planner](https://cinder.fi)
