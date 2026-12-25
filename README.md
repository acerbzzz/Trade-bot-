# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-25 22:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,874.30 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,590.80 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 45 | $-10.43 | Yes | $+3.08 |
| reversion | 82 | $-0.63 | Yes | $+1.02 |
| breakout | 63 | $+2.95 | Yes | $+0.36 |
| momentum | 75 | $-19.05 | Yes | $+1.81 |
| relative_strength | 20 | $+6.62 | Yes | $+2.98 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.00 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 34 | $-7.06 | Pending | — |
| grok_supertrend | 51 | $+1.15 | Yes | $+2.52 |
| grok_stochastic | 38 | $+0.34 | Yes | $+0.84 |
| grok_confluence | 52 | $-4.76 | Yes | $-0.54 |

Relative strength trial equity: $206.62. 50/50 BTC–ETH buy-and-hold liquidation value: $161.13.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-25 22:45 UTC** · Target interval: 1 minute.
Worker started: **2026-12-25 22:11 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51851547665) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/71585beb2e70e549e8143438cad134b7fa528cea)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
