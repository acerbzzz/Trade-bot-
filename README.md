# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-02 19:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $59,639.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,672.50 | Waiting | Waiting | Waiting | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 20 | $-7.01 | Yes | $-2.11 |
| reversion | 33 | $-1.14 | Yes | $-0.08 |
| breakout | 25 | $-5.77 | Pending | — |
| momentum | 31 | $-10.92 | Yes | $+0.40 |
| relative_strength | 9 | $-3.02 | Pending | — |
| vwap_pullback | 55 | $-18.38 | Pending | — |
| failed_breakdown | 38 | $-8.53 | Yes | $-0.44 |
| grok_pullback | 34 | $-17.93 | Pending | — |
| grok_squeeze | 15 | $-10.39 | Pending | — |
| grok_supertrend | 22 | $+4.24 | Yes | $+0.00 |
| grok_stochastic | 14 | $-3.71 | Yes | $+0.00 |
| grok_confluence | 23 | $-0.51 | Yes | $-0.83 |

Relative strength trial equity: $196.98. 50/50 BTC–ETH buy-and-hold liquidation value: $180.55.

Validation leader: momentum

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-02 19:24 UTC** · Target interval: 1 minute.
Worker started: **2026-12-02 18:31 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/46941193107) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/a2b3429ea3b76992ce34bdc5196627604d53ac46)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
