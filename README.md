# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-30 22:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,715.40 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,590.41 | Entry signal | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 49 | $-14.54 | Yes | $+0.00 |
| reversion | 88 | $-2.85 | Yes | $+0.32 |
| breakout | 73 | $-3.15 | Yes | $+1.66 |
| momentum | 76 | $-19.05 | Yes | $+1.42 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.42 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 42 | $-12.74 | Pending | — |
| grok_supertrend | 56 | $-3.49 | Yes | $-1.44 |
| grok_stochastic | 46 | $-3.07 | Yes | $+0.00 |
| grok_confluence | 60 | $-6.68 | Yes | $+1.66 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $158.52.

Validation leader: breakout, grok_confluence

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-30 22:16 UTC** · Target interval: 1 minute.
Worker started: **2026-12-30 21:29 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52843761934) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/2ba7cd0d9d7dd9cec8dcd30b61772b97bf292363)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
