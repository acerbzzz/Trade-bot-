# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-09 06:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,528.90 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,418.85 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 25 | $-11.13 | Yes | $-1.49 |
| reversion | 47 | $-6.57 | Yes | $+0.32 |
| breakout | 33 | $-4.97 | Pending | — |
| momentum | 45 | $-12.69 | Yes | $-3.39 |
| relative_strength | 11 | $-0.84 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.35 |
| grok_pullback | 44 | $-19.78 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 30 | $-5.59 | Yes | $-3.94 |
| grok_stochastic | 21 | $-5.53 | Yes | $-0.70 |
| grok_confluence | 28 | $-3.65 | Yes | $+0.00 |

Relative strength trial equity: $199.16. 50/50 BTC–ETH buy-and-hold liquidation value: $148.52.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-09 06:13 UTC** · Target interval: 1 minute.
Worker started: **2026-12-09 05:18 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48234883928) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/2bb5bf73594351b99fffc61ad87b97fadc5ecb71)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
