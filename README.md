# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-19 08:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,283.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,582.82 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 37 | $-9.11 | Yes | $+0.00 |
| reversion | 71 | $-4.38 | Yes | $-1.66 |
| breakout | 50 | $-2.00 | Yes | $-3.15 |
| momentum | 63 | $-14.85 | Yes | $-1.94 |
| relative_strength | 17 | $+5.90 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.90 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 26 | $-6.86 | Pending | — |
| grok_supertrend | 42 | $-2.89 | Yes | $+0.00 |
| grok_stochastic | 30 | $-0.81 | Yes | $+0.66 |
| grok_confluence | 38 | $-6.10 | Yes | $-1.91 |

Relative strength trial equity: $205.90. 50/50 BTC–ETH buy-and-hold liquidation value: $156.98.

Validation leader: grok_stochastic

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-19 08:26 UTC** · Target interval: 1 minute.
Worker started: **2026-12-19 07:12 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50452948998) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/1a9b860b519900cf259265bc4cf755fa48b55502)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
