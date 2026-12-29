# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-29 10:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $48,552.20 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,555.55 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 49 | $-14.54 | Yes | $-0.70 |
| reversion | 86 | $-2.35 | Yes | $-0.58 |
| breakout | 71 | $-2.97 | Yes | $-2.56 |
| momentum | 76 | $-19.05 | Yes | $-2.17 |
| relative_strength | 21 | $+5.07 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-4.70 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 39 | $-11.15 | Pending | — |
| grok_supertrend | 55 | $-2.06 | Yes | $-1.25 |
| grok_stochastic | 44 | $-2.27 | Yes | $-1.36 |
| grok_confluence | 57 | $-6.11 | Yes | $-1.46 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $157.44.

Validation leader: None profitable

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-29 10:22 UTC** · Target interval: 1 minute.
Worker started: **2026-12-29 09:01 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52483838410) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/4a5b339d2444d87f3a75cd4e4cd857959936d483)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
