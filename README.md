# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-28 13:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,827.00 | Entry signal | Waiting | Entry signal | Waiting |
| ETH/USD | $1,547.65 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 47 | $-11.72 | Yes | $-0.70 |
| reversion | 85 | $-0.86 | Yes | $-0.58 |
| breakout | 68 | $+0.18 | Yes | $-2.56 |
| momentum | 76 | $-19.05 | Yes | $-2.17 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.70 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 36 | $-7.48 | Pending | — |
| grok_supertrend | 54 | $-2.04 | Yes | $-1.25 |
| grok_stochastic | 43 | $-2.56 | Yes | $-1.36 |
| grok_confluence | 56 | $-5.58 | Yes | $-1.46 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $157.43.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-28 13:49 UTC** · Target interval: 1 minute.
Worker started: **2026-12-28 13:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52302054763) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/8bd167430876969e46df0b09cb111cb9b4432ebb)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
