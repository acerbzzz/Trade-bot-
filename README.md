# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-24 05:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,401.50 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,539.00 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $-0.76 |
| reversion | 81 | $-1.64 | Yes | $+0.00 |
| breakout | 57 | $-2.35 | Yes | $+2.21 |
| momentum | 75 | $-19.05 | Yes | $+2.16 |
| relative_strength | 19 | $+2.83 | Yes | $-1.49 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 30 | $-12.58 | Pending | — |
| grok_supertrend | 47 | $-5.14 | Yes | $+3.74 |
| grok_stochastic | 36 | $-0.49 | Yes | $+0.00 |
| grok_confluence | 48 | $-9.95 | Yes | $+3.74 |

Relative strength trial equity: $202.83. 50/50 BTC–ETH buy-and-hold liquidation value: $154.80.

Validation leader: grok_supertrend, grok_confluence

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-24 05:41 UTC** · Target interval: 1 minute.
Worker started: **2026-12-24 05:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51507332830) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/8da5df9b800612ec755ed4619b87388bc57a1927)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
