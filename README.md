# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-14 15:30 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $47,154.10 | Waiting | Waiting | Entry signal | Waiting |
| ETH/USD | $1,467.14 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 31 | $-14.29 | Yes | $-2.99 |
| reversion | 56 | $-0.55 | Yes | $+2.98 |
| breakout | 39 | $+0.64 | Yes | $+0.00 |
| momentum | 55 | $-13.85 | Yes | $-3.75 |
| relative_strength | 15 | $+3.64 | Yes | $-1.47 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-3.41 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 20 | $-5.58 | Pending | — |
| grok_supertrend | 36 | $-1.50 | Yes | $-1.50 |
| grok_stochastic | 24 | $-3.05 | Yes | $+0.00 |
| grok_confluence | 32 | $-2.53 | Yes | $-2.37 |

Relative strength trial equity: $203.64. 50/50 BTC–ETH buy-and-hold liquidation value: $150.55.

Validation leader: reversion

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-14 15:42 UTC** · Target interval: 1 minute.
Worker started: **2026-12-14 14:30 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/49309677510) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/59d98131d77dd3b45554f213c201f9f9b65ccc86)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
