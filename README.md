# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-26 18:15 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $49,528.10 | Waiting | Waiting | Entry signal | Entry signal |
| ETH/USD | $1,582.58 | Waiting | Waiting | Entry signal | Entry signal |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 45 | $-10.43 | Yes | $+3.75 |
| reversion | 83 | $-0.28 | Yes | $+0.35 |
| breakout | 65 | $+1.61 | Yes | $+2.88 |
| momentum | 75 | $-19.05 | Yes | $-0.84 |
| relative_strength | 21 | $+5.07 | Yes | $-1.50 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $-0.37 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 34 | $-7.06 | Pending | — |
| grok_supertrend | 51 | $+1.15 | Yes | $+2.22 |
| grok_stochastic | 39 | $-0.14 | Yes | $-0.48 |
| grok_confluence | 53 | $-5.22 | Yes | $+2.22 |

Relative strength trial equity: $205.07. 50/50 BTC–ETH buy-and-hold liquidation value: $159.79.

Validation leader: trend

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-26 18:21 UTC** · Target interval: 1 minute.
Worker started: **2026-12-26 17:41 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/51984194867) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/a374f12927c34de62eb9fe6491a89cbf871ebe06)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
