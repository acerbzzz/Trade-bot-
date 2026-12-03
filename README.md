# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-03 10:00 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $52,993.50 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,528.66 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-1.15 |
| reversion | 38 | $-5.91 | Yes | $+1.16 |
| breakout | 25 | $-5.77 | Pending | — |
| momentum | 32 | $-11.68 | Yes | $-2.25 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 56 | $-19.00 | Pending | — |
| failed_breakdown | 46 | $-15.12 | Yes | $-3.70 |
| grok_pullback | 34 | $-17.93 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 23 | $+2.71 | Yes | $-3.58 |
| grok_stochastic | 14 | $-3.71 | Yes | $+0.70 |
| grok_confluence | 23 | $-0.51 | Yes | $-1.50 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $162.72.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-03 10:13 UTC** · Target interval: 1 minute.
Worker started: **2026-12-03 09:31 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/47076865223) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/feff945d86f44e885e64055be0bfb52036f78f90)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
