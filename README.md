# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-26 16:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,278.80 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,574.44 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 45 | $-10.43 | Yes | $+3.75 |
| reversion | 83 | $-0.28 | Yes | $+0.35 |
| breakout | 65 | $+1.61 | Yes | $+2.88 |
| momentum | 75 | $-19.05 | Yes | $-0.84 |
| relative_strength | 21 | $+5.07 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.37 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 34 | $-7.06 | Pending | — |
| grok_supertrend | 51 | $+1.15 | Yes | $+2.22 |
| grok_stochastic | 39 | $-0.14 | Yes | $-0.48 |
| grok_confluence | 53 | $-5.22 | Yes | $+2.22 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $159.56.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-26 16:39 UTC** · Target interval: 1 minute.
Worker started: **2026-12-26 16:12 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51973322911) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/25f0a12f6fb5f86a95feab19b46684db257eab21)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
