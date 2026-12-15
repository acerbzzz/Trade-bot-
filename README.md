# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-15 20:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $45,298.00 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,404.58 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 33 | $-16.90 | Yes | $-1.33 |
| reversion | 61 | $-5.41 | Yes | $-5.09 |
| breakout | 41 | $-2.26 | Yes | $-1.40 |
| momentum | 55 | $-13.85 | Yes | $+0.00 |
| relative_strength | 15 | $+3.64 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-2.06 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 21 | $-7.04 | Pending | — |
| grok_supertrend | 38 | $-2.10 | Yes | $-0.99 |
| grok_stochastic | 25 | $-4.53 | Yes | $+0.00 |
| grok_confluence | 32 | $-2.53 | Yes | $+0.00 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $144.37.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-15 20:25 UTC** · Target interval: 1 minute.
Worker started: **2026-12-15 19:00 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49621843617) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/f8bce92612a0c262fc42d37385191aaaca8af5b8)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
