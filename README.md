# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-07 13:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $46,477.70 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,456.84 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 23 | $-9.10 | Yes | $+0.00 |
| reversion | 45 | $-8.10 | Yes | $+0.00 |
| breakout | 32 | $-3.49 | Pending | — |
| momentum | 40 | $-8.76 | Yes | $+0.99 |
| relative_strength | 10 | $+0.66 | Yes | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 41 | $-18.95 | Pending | — |
| grok_squeeze | 18 | $-4.70 | Pending | — |
| grok_supertrend | 26 | $+0.08 | Yes | $+0.00 |
| grok_stochastic | 18 | $-4.85 | Yes | $-0.09 |
| grok_confluence | 28 | $-3.65 | Yes | $-1.56 |

Relative strength trial equity: $200.66. 50/50 BTC–ETH buy-and-hold liquidation value: $148.97.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-07 13:19 UTC** · Target interval: 1 minute.
Worker started: **2026-12-07 12:51 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47812904365) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7efcf8bde5608ea7118c2d4f2215c812657d8508)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
