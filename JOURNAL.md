# SQX Strategy Journal
Last run: 2026-12-31

## Setup (edit these)
- Markets: EURUSD, GBPUSD, XAUUSD, US30, NAS100 (edit to your list)
- Data / history: (fill in)
- Costs: spread __, commission __, slippage __
- Sizing: (fill in)
- Platform: (MT4 / MT5 / ...)

## Active
(none iterating yet: waiting for first results)

## Awaiting results
- IBS_NAS100_v1 | D1 | weak daily closes on NAS100 bounce, long side only | no SQX result yet; evidence 4/5
- DONCH_XAUUSD_v1 | H4 | 55/20 channel breakouts catch gold trends | no SQX result yet; evidence 3/5
- TOM_US30_v1 | D1 | month-end inflows lift US30 | no SQX result yet; evidence 3/5, disputed since 2008

Next: the 9 Stage 1 runs in runs/2026-12-31.md

## Promoted
(none)

## Retired (do not retry without a new hypothesis)
Rejected at research stage, never tested in SQX:
- 5-minute opening range breakout on index CFDs | several replications found no edge after costs | 2026-12-31
- London breakout GBPUSD M15 | 10-year published test with costs lost in every calendar year | 2026-12-31
- "Insane Gold Breakout" (Donchian + EMA + chandelier) | promotional, no visible costs or OOS | 2026-12-31

## Research backlog
- Intraday momentum "noise area" on NAS100 M30 (Zarattini, Aziz, Barbon; SPY 2007-2024, Sharpe 1.33 net claimed) | needs an independent NAS100 replication and probably a custom SQX block
- RSI(2) pullback above SMA200 on indices (Connors) | overlaps with IBS; wait for the IBS result
- NR7 / volatility squeeze breakout on H4-D1 | not researched yet
- Turn of month only after a down month | held as a possible TOM v2

## Notes for future runs
- On 2026-12-31 direct page fetches were blocked (mql5.com, quantpedia.com, strategyquant.com, backtrex.com). Figures came from search extracts; re-check key sources if access opens.
- SQX block names for IBS and day of month are unconfirmed for the user's build.
