# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-17 15:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,956.40 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,477.37 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 36 | $-12.62 | Yes | $+6.10 |
| reversion | 68 | $-6.19 | Yes | $-1.46 |
| breakout | 44 | $+4.17 | Yes | $+3.02 |
| momentum | 58 | $-11.32 | Yes | $+1.96 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+6.30 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 23 | $-6.46 | Pending | — |
| grok_supertrend | 41 | $-1.41 | Yes | $+3.75 |
| grok_stochastic | 27 | $-5.11 | Yes | $-0.19 |
| grok_confluence | 35 | $-2.21 | Yes | $+1.77 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $149.29.

Validation leader: failed_breakdown

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-17 15:14 UTC** · Target interval: 1 minute.
Worker started: **2026-12-17 14:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/50060678626) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/6af963f3b27b335d44d1186a850e7b094c7fe67f)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
