# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-01 03:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.24 | 0 | 61 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $60,479.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,703.81 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 16 | $-7.43 | Yes | $+3.25 |
| reversion | 32 | $-1.78 | Yes | $+1.75 |
| breakout | 23 | $-3.70 | Pending | — |
| momentum | 27 | $-11.58 | Yes | $+1.62 |
| relative_strength | 7 | $-5.19 | Pending | — |
| vwap_pullback | 49 | $-15.45 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $+0.79 |
| grok_pullback | 29 | $-17.93 | Pending | — |
| grok_squeeze | 13 | $-9.87 | Pending | — |
| grok_supertrend | 20 | $+7.33 | Yes | $+3.74 |
| grok_stochastic | 13 | $-4.39 | Yes | $-0.56 |
| grok_confluence | 20 | $-1.88 | Yes | $+1.62 |

Relative strength trial equity: $197.86. 50/50 BTC–ETH buy-and-hold liquidation value: $183.51.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-01 03:54 UTC** · Target interval: 1 minute.
Worker started: **2026-12-01 03:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46562683718) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/98ccd5d5532e99bd5754fb554a187f7c9bd359ce)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
