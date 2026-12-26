# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-26 04:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,839.20 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,554.60 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 45 | $-10.43 | Yes | $+3.08 |
| reversion | 82 | $-0.63 | Yes | $+1.02 |
| breakout | 64 | $+2.09 | Yes | $+0.36 |
| momentum | 75 | $-19.05 | Yes | $+1.81 |
| relative_strength | 21 | $+5.07 | Yes | $+2.98 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 34 | $-7.06 | Pending | — |
| grok_supertrend | 51 | $+1.15 | Yes | $+2.52 |
| grok_stochastic | 39 | $-0.14 | Yes | $+0.84 |
| grok_confluence | 52 | $-4.76 | Yes | $-0.54 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $157.82.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-26 04:36 UTC** · Target interval: 1 minute.
Worker started: **2026-12-26 04:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51894977974) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/85ed04424b2c7e09ce1f52980b999051657399bc)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
