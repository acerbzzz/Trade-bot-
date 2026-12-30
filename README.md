# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-30 05:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,659.40 | Waiting | Waiting | Entry signal | Entry signal |
| ETH/USD | $1,574.74 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 49 | $-14.54 | Yes | $-2.98 |
| reversion | 87 | $-3.84 | Yes | $-1.23 |
| breakout | 71 | $-2.97 | Yes | $-3.15 |
| momentum | 76 | $-19.05 | Yes | $+3.25 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 39 | $-11.15 | Pending | — |
| grok_supertrend | 56 | $-3.49 | Yes | $-0.02 |
| grok_stochastic | 44 | $-2.27 | Yes | $+0.29 |
| grok_confluence | 57 | $-6.11 | Yes | $-0.54 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $158.63.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-30 05:43 UTC** · Target interval: 1 minute.
Worker started: **2026-12-30 04:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52673477020) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/c4aabb1103586a84bbe93c92d56ed0af14ab656b)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
