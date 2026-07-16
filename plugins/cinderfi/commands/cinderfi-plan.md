---
description: Run a cinder.fi retirement analysis for the current situation
---

Run a complete cinder.fi retirement analysis. If the user hasn't given their
numbers yet, ask for: country (CA/US) + province/state, current age and target
retirement age, annual income, current savings/account balances, and annual
spending in retirement.

Then:
1. Call `map_financial_data` to shape the inputs.
2. Call `run_full_analysis` and summarize: cinder score, when they can retire,
   depletion age, lifetime tax, and the top 2-3 insights.
3. Offer the obvious next drill-down (benefit timing, withdrawal order, or
   Monte Carlo odds) based on what the result surfaces.

Follow the `retirement-planning` skill's tool order and country-awareness.
$ARGUMENTS
