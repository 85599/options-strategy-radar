# ⚡ Options Strategy Radar

**A free, local options advisor that reads the live NSE market and tells you which strategy fits right now.**

![Dashboard](docs/screenshot.png)

## What is this?

Most traders know the strategies — Bull Call Spread, Iron Condor, Long Straddle — but freeze on *which one to use today*. This tool watches the live option chain, detects the market view automatically, and suggests the right strategy with **exact strikes, premiums, breakevens and risk/reward**.

## Why you need it

- **No guessing** — market view (Bullish / Bearish / Neutral / Volatile) is computed from live data, not feelings
- **Actionable setups** — every suggestion comes with real strikes from the current chain, not textbook definitions
- **Risk first** — max profit, max loss, breakeven, POP and Greeks shown before you enter
- **100% local & free** — runs on your machine, your data, no subscriptions

## How it decides

| Signal | Source |
|---|---|
| Trend | 20/50 EMA, RSI-14 (daily) |
| Positioning | PCR, call/put OI walls, OI buildup labels |
| Volatility | ATM IV vs monthly IV (term structure), expected move |
| Event risk | days-to-expiry, IV spike detection |

## Features

- 🎯 12 strategies ranked: RECOMMENDED / VIABLE / CAUTION / AVOID with reasons
- 📈 Live payoff diagrams (P&L at expiry, breakevens, spot marker)
- 🔢 Greeks per strategy: Delta, Gamma, Theta (₹/day), Vega
- 📊 Option-chain OI chart with Long/Short Buildup & Covering tags
- 📊 F&O Screener — scan 20 symbols, rank best setups by confidence
- 📅 Any expiry selector (weekly → yearly)
- 🔔 Desktop alerts when the market view flips or event risk appears
- 📒 Paper-position tracker with live P&L
- 📄 One-click PDF export of the strategy plan

## Quick start

```bash
pip install flask requests
python app.py
# open http://127.0.0.1:8642
```

Works with NIFTY, BANKNIFTY, FINNIFTY, SENSEX and any F&O stock — pick from the dropdown or type any symbol.

> ⚠️ Educational tool only — not investment advice. Options involve substantial risk.
