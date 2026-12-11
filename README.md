# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-11 14:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,464.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,439.04 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 28 | $-10.26 | Yes | $-1.50 |
| reversion | 52 | $-5.21 | Yes | $+0.77 |
| breakout | 35 | $-1.44 | Pending | — |
| momentum | 48 | $-10.38 | Yes | $-0.95 |
| relative_strength | 12 | $-2.33 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.88 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 33 | $-4.91 | Yes | $-1.50 |
| grok_stochastic | 22 | $-3.13 | Yes | $+0.00 |
| grok_confluence | 29 | $+0.03 | Yes | $+0.00 |

Relative strength trial equity: $197.67. 50/50 BTC–ETH buy-and-hold liquidation value: $147.99.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-11 14:23 UTC** · Target interval: 1 minute.
Worker started: **2026-12-11 13:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48787741906) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/6abfc1968a82bfee012bf78498fc1b34223fd975)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
