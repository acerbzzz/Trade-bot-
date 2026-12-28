# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-28 21:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,764.50 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,561.40 | Waiting | Waiting | Entry signal | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 49 | $-14.54 | Yes | $-0.70 |
| reversion | 85 | $-0.86 | Yes | $-0.58 |
| breakout | 69 | $-0.49 | Yes | $-2.56 |
| momentum | 76 | $-19.05 | Yes | $-2.17 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.70 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 37 | $-8.62 | Pending | — |
| grok_supertrend | 54 | $-2.04 | Yes | $-1.25 |
| grok_stochastic | 44 | $-2.27 | Yes | $-1.36 |
| grok_confluence | 57 | $-6.11 | Yes | $-1.46 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $157.54.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-28 21:31 UTC** · Target interval: 1 minute.
Worker started: **2026-12-28 20:42 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52381384801) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/ca07be75af60c59598dd82dcdc7804bdfefb3b99)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
