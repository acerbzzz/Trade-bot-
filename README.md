# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-07 09:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,557.60 | Waiting | Waiting | Waiting | Entry signal |
| ETH/USD | $1,503.78 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $+0.00 |
| reversion | 45 | $-8.10 | Yes | $+0.00 |
| breakout | 31 | $-5.09 | Pending | — |
| momentum | 39 | $-8.74 | Yes | $+0.99 |
| relative_strength | 10 | $+0.66 | Yes | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 40 | $-19.42 | Pending | — |
| grok_squeeze | 18 | $-4.70 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $+0.00 |
| grok_stochastic | 18 | $-4.85 | Yes | $-0.09 |
| grok_confluence | 27 | $-5.25 | Yes | $-1.56 |

Relative strength trial equity: $200.66. 50/50 BTC–ETH buy-and-hold liquidation value: $154.28.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-07 09:02 UTC** · Target interval: 1 minute.
Worker started: **2026-12-07 08:21 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47779591042) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/72a119885cbb5fa8bb3b1f57d988bb2b5f813a16)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
