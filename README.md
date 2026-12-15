# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-15 12:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,819.50 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,401.27 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 32 | $-15.52 | Yes | $-1.33 |
| reversion | 61 | $-5.41 | Yes | $-5.09 |
| breakout | 40 | $-0.77 | Yes | $-1.40 |
| momentum | 55 | $-13.85 | Yes | $+0.00 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.06 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 37 | $-2.99 | Yes | $-0.99 |
| grok_stochastic | 24 | $-3.05 | Yes | $+0.00 |
| grok_confluence | 32 | $-2.53 | Yes | $+0.00 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $144.98.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-15 12:57 UTC** · Target interval: 1 minute.
Worker started: **2026-12-15 11:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49529914865) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/c8d07639a659c52c7c4496edc4e6a51457c262e3)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
