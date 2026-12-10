# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-10 10:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,749.60 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,460.34 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 26 | $-7.59 | Yes | $-1.49 |
| reversion | 48 | $-4.23 | Yes | $+0.32 |
| breakout | 35 | $-1.44 | Pending | — |
| momentum | 47 | $-9.47 | Yes | $-3.39 |
| relative_strength | 12 | $-2.33 | Yes | $+0.00 |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.35 |
| grok_pullback | 46 | $-20.00 | Pending | — |
| grok_squeeze | 19 | $-5.68 | Pending | — |
| grok_supertrend | 31 | $-1.95 | Yes | $-3.94 |
| grok_stochastic | 22 | $-3.13 | Yes | $-0.70 |
| grok_confluence | 29 | $+0.03 | Yes | $+0.00 |

Relative strength trial equity: $197.67. 50/50 BTC–ETH buy-and-hold liquidation value: $153.97.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-10 10:02 UTC** · Target interval: 1 minute.
Worker started: **2026-12-10 10:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/48520431626) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/e5303af65d41c7eec2336ca865027fdbed556d5d)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
