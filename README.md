# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-06 19:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,247.50 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,441.25 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $-1.49 |
| reversion | 45 | $-8.10 | Yes | $+1.27 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 36 | $-9.31 | Yes | $+0.00 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-0.70 |
| grok_pullback | 39 | $-19.29 | Pending | — |
| grok_squeeze | 17 | $-8.29 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $-1.50 |
| grok_stochastic | 17 | $-4.76 | Yes | $-0.03 |
| grok_confluence | 27 | $-5.25 | Yes | $-0.84 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $147.30.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-06 19:48 UTC** · Target interval: 1 minute.
Worker started: **2026-12-06 18:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47687807345) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7f0602ecaa0b8a50cc34f454f46bb071bb0a80ce)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
