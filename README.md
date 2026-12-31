# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-31 14:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $50,954.40 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,643.31 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 50 | $-11.06 | Yes | $+3.75 |
| reversion | 88 | $-2.85 | Yes | $+1.00 |
| breakout | 75 | $+0.94 | Yes | $+1.15 |
| momentum | 76 | $-19.05 | Yes | $-1.86 |
| relative_strength | 22 | $+8.90 | Yes | $+3.74 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 42 | $-12.74 | Pending | — |
| grok_supertrend | 57 | $+0.19 | Yes | $+3.75 |
| grok_stochastic | 48 | $-4.98 | Yes | $-2.75 |
| grok_confluence | 61 | $-3.05 | Yes | $+1.85 |

Relative strength trial equity: $208.90. 50/50 BTC–ETH buy-and-hold liquidation value: $165.81.

Validation leader: grok_supertrend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-31 14:29 UTC** · Target interval: 1 minute.
Worker started: **2026-12-31 14:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52977534376) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/ff54fb68f7509793575c36def73666dd3493555b)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
