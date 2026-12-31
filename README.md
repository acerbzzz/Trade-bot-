# Crypto paper desk

**Monitoring** · Kraken spot · 15-minute candles

Latest completed candle ended **2026-12-31 08:45 UTC**.

| Paper equity | Open positions | Closed trades |
|---:|---:|---:|
| $181.22 | 0 | 67 |

| Market | Last close | Trend | Mean reversion | Breakout | Momentum |
|---|---:|---|---|---|---|
| BTC/USD | $51,020.20 | Waiting | Waiting | Waiting | Waiting |
| ETH/USD | $1,636.64 | Waiting | Waiting | Waiting | Waiting |

## Strategy trials

One independent paper trial per worker minute. Net P&L includes modeled costs.

| Strategy | Closed | Realized P&L | Shortlisted | Next-day validation P&L |
|---|---:|---:|---|---:|
| trend | 50 | $-11.06 | Yes | $+0.00 |
| reversion | 88 | $-2.85 | Yes | $+0.32 |
| breakout | 75 | $+0.94 | Yes | $+1.66 |
| momentum | 76 | $-19.05 | Yes | $+1.42 |
| relative_strength | 22 | $+8.90 | Yes | $+0.00 |
| vwap_pullback | 57 | $-19.00 | Pending | — |
| failed_breakdown | 47 | $-15.12 | Yes | $+0.42 |
| grok_pullback | 48 | $-20.00 | Pending | — |
| grok_squeeze | 42 | $-12.74 | Pending | — |
| grok_supertrend | 57 | $+0.19 | Yes | $-1.44 |
| grok_stochastic | 46 | $-3.07 | Yes | $+0.00 |
| grok_confluence | 61 | $-3.05 | Yes | $+1.66 |

Relative strength trial equity: $208.90. 50/50 BTC–ETH buy-and-hold liquidation value: $165.55.

Validation leader: breakout, grok_confluence

Started with $200 simulated USD. Entries and exits are modeled from candles. No broker orders.

[Refresh history](https://github.com/acerbzzz/Trade-bot-/actions/workflows/forward-paper.yml)

Last successful market check: **2026-12-31 08:58 UTC** · Target interval: 1 minute.
Worker started: **2026-12-31 07:59 UTC** · [Worker run](https://github.com/acerbzzz/Trade-bot-/actions/runs/52927570339) · [Restored checkpoint](https://github.com/acerbzzz/Trade-bot-/commit/7d419aef456278ac15d05e4e57798265811b1705)

[Open phone dashboard](https://ryans-paper-desk.enchantingchili2.chatgpt.site)
