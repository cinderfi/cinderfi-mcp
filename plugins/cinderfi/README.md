# cinder.fi for Claude Code

Call cinder.fi's 111+ retirement and budgeting tools directly from
Claude Code — stateless calculators, saved plan/budget/transaction reads,
opt-in undoable writes, real Canadian and US tax math (all 13 provinces, all
50 states), CPP/OAS/GIS and Social Security modeling, withdrawal-order and
Roth-conversion/RRSP-meltdown optimization, Monte Carlo, and the cinder score.

## Install

```
/plugin marketplace add cinderfi/cinderfi-mcp
/plugin install cinderfi@cinderfi
```

Then set your API key (the plugin's MCP server reads `CINDERFI_MCP_KEY`):

```
export CINDERFI_MCP_KEY=<your-key>
```

Get a key at **https://cinder.fi/mcp** — free tier (5 calls/day, no account
needed, delivered by email; includes singles, couples, and saved reads) or Pro
(500 calls/day + Monte Carlo, optimizer, backtest, scenario comparison, and
opt-in undoable writes).

## Use

- `/cinderfi-plan` — run a full retirement analysis for a situation.
- Or just ask naturally ("when can I retire?", "should I take CPP at 60 or 65?",
  "what are my odds of not running out of money?") — the bundled
  `retirement-planning` skill sequences the tools and keeps everything
  country-aware.

## What's inside

- **MCP server**: `https://mcp.cinder.fi/mcp` (Streamable HTTP / SSE, Bearer auth)
- **Skill**: `retirement-planning` — tool sequencing + country awareness
- **Command**: `/cinderfi-plan`

Source: https://github.com/cinderfi/cinderfi-mcp · App: https://cinder.fi
