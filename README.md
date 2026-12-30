# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-30 14:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,921.40 | Waiting | Waiting | Entry signal | Entry signal |
| ETH/USD | $1,587.86 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 49 | $-14.54 | Yes | $+0.00 |
| reversion | 87 | $-3.84 | Yes | $+0.32 |
| breakout | 72 | $-1.70 | Yes | $+1.66 |
| momentum | 76 | $-19.05 | Yes | $+1.42 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.42 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 40 | $-9.94 | Pending | — |
| grok_supertrend | 56 | $-3.49 | Yes | $-1.44 |
| grok_stochastic | 45 | $-2.84 | Yes | $+0.00 |
| grok_confluence | 58 | $-4.86 | Yes | $+1.66 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $159.10.

Validation leader: breakout, grok_confluence

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-30 14:32 UTC** · Target interval: 1 minute.
Worker started: **2026-12-30 13:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52763721285) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/754d4bf11332c475c5295c02a186a08b60a74b7c)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
