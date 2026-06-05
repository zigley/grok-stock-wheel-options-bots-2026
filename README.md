# grok-stock-wheel-options-bots-2026

**Live demo / example from the Grok Money Making Machine.**

Paper-only stock trading bots, wheel strategy (CSP → CC income cycle), and option chain premium collectors.

- 15+ directional bots (ma_crossover / rsi / bollinger) on AAPL, NVDA, TSLA, SPY, AMD, MSFT — 365 days historical replay via PaperBroker
- Wheel: rolling cash-secured puts, auto assignment to covered calls, premium collection sim (4 names, 365d)
- Option bots: live yfinance snapshot chains → OTM CSP + CC credit sims (multiple underlyings)
- Everything timestamped, fee/slippage modeled, logged to ledger.json, equity plots + trade JSONs emitted
- Full disclaimers in every artifact. **NOT FINANCIAL ADVICE.**

See the detailed batch report: [stock-wheel-options-bots-report.md](stock-wheel-options-bots-report.md)

## Quick Start (local machine)
```bash
# after cloning the main money-making-grock or installing the package
python -m money_grok trading simulate --symbol SPY --days 365 --strategy wheel
python -m money_grok trading simulate --symbol NVDA --days 365 --strategy ma_crossover
python -m money_grok trading simulate --symbol AAPL --strategy options
python -m money_grok ledger show
```

All code is in the parent repo: https://github.com/zigley/money-making-grock (money_grok/trading/*.py)

## What "Launch Live" Means Here
This repo was created + populated automatically by the Grok agent using MCP GitHub tools (search_tool first for schema, then create_repository + push_files). It is public, has .nojekyll for Pages, self-contained sales page, and clear attribution.

**This is a simulation/education demo only. No live orders ever executed. Paper and historical/public data only.**

## Results Snapshot (this batch)
- Stock directional aggregate ~ +36,957 (big wins on AMD MA etc in the window)
- Wheel aggregate ~ +292 (scaled 1-share units; steady prem collection)
- Option premiums (snapshot) ~ +9,782 (examples; high variance by name/IV)
- Machine grand total sim now: $108,355+

See report for full tables, per-run notes, code pointers, and warnings about tail risk on premium selling.

## AI Disclosure
Created with assistance from Grok (xAI) AI tools. Content synthesized for educational/actionable value; verify independently. The Python is the reusable "standalone machine".

## Ledger
Every sim "sale" or trade P&L appends to ledger.json (or via `python -m money_grok ledger sale ...`).

## AGENTS.md Compliance
- Legal/ethical/value-first only (education + tool for user experimentation)
- Paper ONLY (explicit in all code, reports, CLI)
- Every report starts with the required disclaimer
- Git history + products/ + ledger = audit trail
- No PII/secrets

## Verification
- Sales page renders (open products/grok-stock-wheel-options-bots-2026-sales.html)
- Report is multi-section with real numbers from runs
- GH repo public + files visible
- Ledger shows activity
- Can re-run the CLI commands yourself for reproducibility

---

**The goal of the machine**: point it at a niche (here: "stock + wheel + options paper bots"), produce assets (code, reports, plots, sales page), distribution (this GH storefront + main repo), proof (ledger, git, artifacts), simulated P&L — fast, legal, repeatable.

See main README for the full list of live ventures and how to run the whole thing.

**NOT FINANCIAL ADVICE. Past performance does not predict future results. Trading involves substantial risk of loss.**

*Generated and launched live 2026-06-05 as part of user request: "run stock bots run wheel strategy run option bots and launch them live"*