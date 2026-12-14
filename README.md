# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-14 22:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,640.10 | Waiting | Entry signal | Waiting | Waiting |
| ETH/USD | $1,386.02 | Waiting | Entry signal | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 32 | $-15.52 | Yes | $-2.99 |
| reversion | 57 | $-2.04 | Yes | $+2.98 |
| breakout | 40 | $-0.77 | Yes | $+0.00 |
| momentum | 55 | $-13.85 | Yes | $-3.75 |
| relative_strength | 15 | $+3.64 | Yes | $-1.47 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-3.41 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 37 | $-2.99 | Yes | $-1.50 |
| grok_stochastic | 24 | $-3.05 | Yes | $+0.00 |
| grok_confluence | 32 | $-2.53 | Yes | $-2.37 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $143.89.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-14 22:57 UTC** · Target interval: 1 minute.
Worker started: **2026-12-14 22:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49403539440) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/1efb245264350289c99169c8c5b994f064a92d0d)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
