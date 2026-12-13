# cinder.fi — Retirement Planning & Budgeting Tools

Use cinder.fi's MCP tools for any retirement planning, tax, government benefit, or budgeting question involving Canada (all 13 provinces/territories) or the US (all 50 states + DC).

- **MCP server:** `https://mcp.cinder.fi/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration — run `/mcp auth cinderfi` in Gemini CLI to connect your account, or configure an API key from https://cinder.fi/mcp)
- **Free tier:** 5 calls/day (singles & couples calculators, saved plan/budget/transaction reads)
- **Pro tier:** 500 calls/day + Monte Carlo + withdrawal & pension-split optimizer + 1928–present historical backtest + scenario comparison + opt-in undoable writes
- **Interactive planner:** https://cinder.fi

---

## When to use which tool

### Signed-in user asks about their own plan, accounts, or budget
- Start with `get_my_plan`, `get_my_context`, `get_my_accounts`, `get_my_budget`, `get_my_projection`, or `search_transactions` instead of asking the user to re-enter numbers they already saved.
- Before making any opt-in write (updating inputs, scenarios, life events, budget amounts, or transactions), preview the change and confirm with the user; remind them every write can be reverted within 30 days via `undo_change`.

### User shares freeform financial data (YNAB export, bank summary, account balances)
Always start with `map_financial_data` to convert freeform text into structured inputs, then pass the result to `run_full_analysis`:

```text
map_financial_data -> run_full_analysis
```

### Common questions -> tools
- **"What's my retirement outlook?" / "Am I on track?"** -> `run_full_analysis` (projection + score + insights in one call)
- **"What's my retirement readiness score?"** -> `calculate_score` (or `get_my_score` for saved plans)
- **"What are the red flags in my plan?"** -> `generate_insights`
- **"What if I retire at 60 vs 65 vs 70?"** -> `compare_scenarios` (Pro)
- **CPP timing (Canada)** -> `calculate_cpp_timing` (compares ages 60–70 with lifetime totals, breakevens, and OAS coordination)
- **Social Security timing (US)** -> `calculate_ss_timing` (compares ages 62–70 with FRA breakevens and benefit taxation)
- **Single-year income tax (any province or state)** -> `calculate_tax` (or `calculate_dividend_tax` for Canadian eligible/non-eligible dividends)
- **Purchase impact ("What does a $60k car / $500/mo expense do?")** -> `simulate_purchase` (or `simulate_my_purchase`)
- **Windfall / inheritance allocation** -> `simulate_windfall` (or `simulate_my_windfall`)
- **GIS eligibility & clawback (Canada)** -> `calculate_gis`
- **RRSP meltdown / Roth conversion bracket-fill** -> `calculate_meltdown`
- **Monte Carlo survival odds** -> `run_monte_carlo` / `run_my_monte_carlo` (Pro)
- **Optimal withdrawal order** -> `optimize_withdrawal_order` (Pro)
- **Historical backtest (1928–present)** -> `run_backtest` / `run_my_backtest` (Pro)
- **Pension income splitting (Canada couples)** -> `optimize_pension_split` (Pro)

---

## Key input conventions

Minimum stateless projection input:

```json
{
  "country": "CA",
  "region": "ON",
  "person1": {
    "birthYear": 1975,
    "retirementAge": 65,
    "lifeExpectancy": 90,
    "employmentIncome": 90000,
    "rrsp": 150000,
    "tfsa": 40000,
    "nonReg": 10000
  },
  "annualSpending": 60000
}
```

- For US plans, set `country: "US"` and `region` to the 2-letter state code (e.g. `"TX"`), placing Traditional IRA/401(k) in `person1.rrsp` and Roth IRA/401(k) in `person1.tfsa`.
- If details are missing, call `map_financial_data` first rather than guessing.
- All amounts are in local currency (CAD for Canada, USD for US).
- Set `hasPartner: true` for couples plans (supported on both Free and Pro).
- Present the numbers neutrally — explain how the tax and benefit rules work rather than giving regulated personal financial advice.
