# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-04 00:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $52,532.90 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,605.91 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-1.15 |
| reversion | 39 | $-7.23 | Yes | $+1.16 |
| breakout | 25 | $-5.77 | Pending | — |
| momentum | 33 | $-11.25 | Yes | $-2.25 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-3.70 |
| grok_pullback | 36 | $-19.03 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 23 | $+2.71 | Yes | $-3.58 |
| grok_stochastic | 14 | $-3.71 | Yes | $+0.70 |
| grok_confluence | 23 | $-0.51 | Yes | $-1.50 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $166.83.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-04 00:21 UTC** · Target interval: 1 minute.
Worker started: **2026-12-03 23:01 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47223367990) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/ef9d1898ff0d2d932135dd91c91620219de3c857)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
