# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-24 15:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,838.40 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,598.88 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 43 | $-17.33 | Yes | $+0.00 |
| reversion | 81 | $-1.64 | Yes | $-0.13 |
| breakout | 59 | $+1.12 | Yes | $+0.62 |
| momentum | 75 | $-19.05 | Yes | $+0.98 |
| relative_strength | 19 | $+2.83 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 31 | $-9.29 | Pending | — |
| grok_supertrend | 48 | $-1.49 | Yes | $+3.58 |
| grok_stochastic | 37 | $-0.73 | Yes | $-0.43 |
| grok_confluence | 49 | $-6.38 | Yes | $+1.60 |

Relative strength trial equity: $202.83. 50/50 BTC–ETH buy-and-hold liquidation value: $161.72.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-24 15:26 UTC** · Target interval: 1 minute.
Worker started: **2026-12-24 14:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51606943983) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/8a43acdf98128e4d7702c8a7e6a5e1b03994d76c)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
