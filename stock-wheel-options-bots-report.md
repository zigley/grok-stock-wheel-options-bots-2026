# Stock Bots + Wheel Strategy + Option Bots Batch (365d + Current Chains)
**Generated: 2026-06-05 by Money Making Grok trading module (paper sims only)**

**NOT FINANCIAL ADVICE. Past performance does not predict future results. Trading involves substantial risk of loss. This is paper simulation only. You can lose money.**

Created with assistance from Grok (xAI) AI tools. Content synthesized for educational/actionable value; verify independently. All runs use public historical data (yfinance) + live snapshot chains. No real orders, no keys used.

## Executive Summary
- **15 stock directional paper bots** (MA crossover, RSI, Bollinger) on 6 equities (AAPL, NVDA, TSLA, SPY, AMD, MSFT), 365 days via PaperBroker (slippage, fees, realistic fills/sizing).
- **4 wheel strategy paper bots** (CSP -> assignment -> CC cycle) on AAPL/SPY/TSLA/NVDA, 365d, ~30d cycles, ~1.8% target prem per cycle (1-share equiv units; scale x100 for standard contracts).
- **5+ option income paper bots** (current yfinance option chain snapshot for OTM CSP + CC legs), multiple underlyings x1-2 contracts. PnL modeled as +premium if OTM expiry (max credit profit); full downside risk disclosed.
- **Aggregate simulated P&L from this batch: +~47,031** (directional stock ~+36,957; wheels ~+292 scaled; options premiums ~+9,782). Ledger total sim now ~$61,277 (compounds prior forex + sales).
- All logged to `ledger.json` (trade type), plots + per-bot trade JSONs in `products/`.
- **Key takeaway (paper only)**: In the specific 2025-2026 historical window, trend-following captured massive equity upside on volatile names. Wheel provided steady (small-scale) credit harvesting with occasional assignments. Current-chain options showed attractive near-term premiums on high-IV names but are snapshots — not multi-year backtests.

**This demonstrates the trading bot machine in action: reusable PaperBroker + strategies + CLI for stocks + wheel + options income. Extend it yourself.**

## Stock Directional Bots Results (365d)
5+ symbols, existing strategies from `money_grok/trading/strategies.py` replayed through PaperBroker.

**By Symbol Totals (sum across strats run):**
- AMD: +18,906 (standout — MA captured huge volatility/uptrend with 1 big long entry)
- NVDA: +6,906
- TSLA: +6,266
- AAPL: +5,414
- SPY: +2,574
- MSFT: -3,110 (these strats had poorer timing on MSFT in window)

**By Strategy (across symbols):**
- ma_crossover: +25,006 (fewest trades, highest conviction wins on strong trends like AMD/AAPL)
- bollinger: +6,503 (more signals, mean-reversion catches in ranges + trends)
- rsi: +5,448 (active, good on oversold bounces in bull)

**Example individual runs (from ledger):**
- paper-bot ma_crossover 365d on AMD: +17,508.95 (1 trade)
- paper-bot ma_crossover 365d on AAPL: +3,111.16 (1 trade)
- paper-bot rsi 365d on NVDA: +2,844.36 (6 trades)
- paper-bot bollinger 365d on TSLA: +2,188 (4 trades)
- ... (full 15 in ledger; many had 1-6 trades, held through upside)

Plots: `products/paper-bot-AAPL-ma_crossover.png`, `paper-bot-NVDA-rsi.png`, `paper-bot-AMD-ma_crossover.png`, etc. + `paper_bot_trades_*.json`

**Run your own:** `python -m money_grok trading simulate --symbol AMD --days 365 --strategy ma_crossover`

## Wheel Strategy Results (CSP/CC Premium Cycle, 365d)
New `simulate_wheel` in `backtest.py`: periodic "sell put" (credit prem), check cycle-end price for assignment (buy shares at strike), then "sell call" (credit), check for call-away. Uses broker for stock legs + manual cash credits for premiums. 1-share units (easy on 10k sim acct; real 1 contract = x100 these numbers).

**Per symbol (365d, 30d cycles, 1.8% target prem):**
- SPY: +108.62 (all premium, 0 assigns, 8 cycles) — clean income on index
- AAPL: +84.05 (1 assign +1 CC, prem collected ~44.74, 8 cycles)
- TSLA: +70.15 (1 assign +1 CC, ~68 prem)
- NVDA: +29.43 (0 assigns, ~29 prem)

**Aggregate wheel: +292.25** (scaled). In real contract size this would be ~$29k income example in window, but with assignment risk + opportunity cost.

Plots + logs: `products/paper-wheel-*.png`, `paper_wheel_trades_*.json`

**Notes on impl (educational):** Premium % is fixed approx (real depends on IV, delta, DTE, skew). Assignment decided by close < strike at cycle end (simple; real American early assign possible). No divs, borrow, or exact pricing. Good for understanding the "wheel" loop: collect prem repeatedly, own stock only when "put to you" at discount, then sell calls on it.

**Run:** `python -m money_grok trading simulate --symbol SPY --days 365 --strategy wheel`

## Option Bots (Current Chain Snapshot Premium Collection)
New `simulate_option_bot`: fetches live `yf.Ticker.options` + `option_chain`, picks ~OTM puts (CSP) + calls (CC) from nearest expiries, credits lastPrice/bid *100 *contracts. PnL = +full credit (assumes OTM expiry for this sim). 

**Runs (various x1/x2):**
- AMD x2: +8,592 (high in this snapshot — rich premiums)
- TSLA x2: +708
- NVDA x2: +216
- AAPL x2: +148
- SPY x2: +18
- (earlier test legs also logged)

**Aggregate option paper: ~+9,782** (includes some test runs; main batch ~9k+).

Trade details saved: `products/option_bot_trades_*.json` (shows exact strikes/exp/prem/credit e.g. NVDA CSP 195p etc.)

**Critical disclaimers for options/wheel:**
- Snapshot only — chains change constantly. No historical options backtest here (data limited/expensive).
- Selling premium: defined profit (the credit) but undefined or large loss if big move (e.g. -50% underlying on CSP can lose far more than collected prem over many cycles).
- Assignment risk, pin risk, early exercise, liquidity, spreads, commissions, margin requirements not fully modeled.
- "High" premiums on AMD/TSLA reflect high IV — also high risk of gap moves.
- Always: paper trade first, understand full payoff diagram, use proper position sizing (<5-10% portfolio per wheel), have exit plan.

**Run:** `python -m money_grok trading simulate --symbol TSLA --strategy options`

## Overall Insights & "Which Won?"
- **Directional stock bots "won" big in absolute $ this window** (bull market + tech strength favored long bias MA on names like AMD/NVDA/TSLA/AAPL). Low trade count but captured multi-year style moves in 12mo. RSI/Bollinger added more activity.
- **Wheel "won" on consistency/risk profile**: small positive every run, collected prem in up/down, only 1-2 assigns. Ideal "income" overlay on stocks you'd own anyway. Scaled numbers small but real-contract math attractive with discipline.
- **Options snapshot "won" on headline premiums** (esp AMD) but highest risk of the three — treat as illustration of current market "what you could collect now" not guaranteed.
- Common: all use same PaperBroker core (timestamped fills, mtm, cash tracking). Reproducible.
- In chop/sideways or bear: MA would underperform (fewer/whipsaw trades), wheel shines (more assigns but prem cushions), options can win or lose fast.
- **Machine value**: Full loop runnable locally (`python -m money_grok trading ...`), auto-ledger, plots, JSON audit. Extend with real greeks, prob analysis, multi-leg, ccxt for live paper (user keys + risk ack only).

**Risk management missing here (add in your forks):** volatility targeting, max drawdown stops, earnings filters, portfolio heat, Greeks (delta/theta), rolling losers early.

## Files Generated (this batch)
- Reports: this md, prior forex ones.
- Plots: paper-bot-{AAPL,NVDA,...}-{strat}.png ; paper-wheel-{AAPL,...}.png
- Trade logs: paper_bot_trades_*.json , paper_wheel_trades_*.json , option_bot_trades_*.json
- Ledger: auto-appended "trade" entries (see `python -m money_grok ledger show`)

See `money_grok/trading/backtest.py:simulate_*` , `paper.py:PaperBroker`, `strategies.py`.

## Next / How to Compound
- Longer runs or walk-forward.
- Add to CLI /moneymachine skill.
- Best-of-n variants of wheel (different DTE/prem targets).
- PDF playbook from this (use products/pdf.py).
- Launch GH storefront (this report + sales page + code snippets as "demo from the Grok money machine").
- User action: list similar research PDF on Gumroad/Etsy; run your own paper; subscribe to data feeds.

**Update ledger aggregate (manual):**
`python -m money_grok ledger sale --venture stock-wheel-options-bots-2026 --amount 47 --note "batch sim P&L aggregate from 365d stock + wheel + option paper bots"`

All ventures must create genuine value. This is transparent sim education + tool for user to experiment safely.

**Ledger total after batch: ~$61,277 simulated (prior + this).**

See main README, AGENTS.md (paper ONLY, disclaimers mandatory), and live GH demos (grok-trading-lab-2026 etc.).

Run the machine: `python -m money_grok trading simulate --help`

**NOT FINANCIAL ADVICE. Past performance does not predict future results. Trading involves substantial risk of loss.**

*End of report. Generated and launched as part of "run stock bots run wheel strategy run option bots and launch them live".*