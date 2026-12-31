# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-31 03:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $50,998.80 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,642.13 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 50 | $-11.06 | Yes | $+0.00 |
| reversion | 88 | $-2.85 | Yes | $+0.32 |
| breakout | 74 | $+0.53 | Yes | $+1.66 |
| momentum | 76 | $-19.05 | Yes | $+1.42 |
| relative_strength | 22 | $+8.90 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.42 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 42 | $-12.74 | Pending | — |
| grok_supertrend | 57 | $+0.19 | Yes | $-1.44 |
| grok_stochastic | 46 | $-3.07 | Yes | $+0.00 |
| grok_confluence | 61 | $-3.05 | Yes | $+1.66 |

Relative strength trial equity: $208.90. 50/50 BTC–ETH buy-and-hold liquidation value: $165.81.

Validation leader: breakout, grok_confluence

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-31 03:53 UTC** · Target interval: 1 minute.
Worker started: **2026-12-31 03:29 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52894191469) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/f02ab60473d7be8d959391579f97e1482d9b444a)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
