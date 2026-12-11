# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-11 05:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,663.70 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,449.29 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 27 | $-9.03 | Yes | $+3.75 |
| reversion | 52 | $-5.21 | Yes | $+2.46 |
| breakout | 35 | $-1.44 | Pending | — |
| momentum | 48 | $-10.38 | Yes | $+3.44 |
| relative_strength | 12 | $-2.33 | Yes | $-1.50 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 32 | $-3.43 | Yes | $+3.74 |
| grok_stochastic | 22 | $-3.13 | Yes | $+2.46 |
| grok_confluence | 29 | $+0.03 | Yes | $+3.74 |

Relative strength trial equity: $197.67. 50/50 BTC–ETH buy-and-hold liquidation value: $148.85.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-11 05:23 UTC** · Target interval: 1 minute.
Worker started: **2026-12-11 04:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48703270393) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/70c6c34a0f5833d8eebf4006cfaecc297a6ec615)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
