# TOM_US30_v1

Family: calendar | Status: Awaiting results | Created: 2026-12-31

**Hypothesis:** pension, fund and salary cash reaches the stock market around month end, lifting indices from about the last trading day to the third trading day of the new month.

## Claim and evidence

| Field | Detail |
|---|---|
| Original sources | Lakonishok & Smidt (1988); McConnell & Xu, on 1897-2005 data. Summary: [Quantpedia](https://quantpedia.com/strategies/turn-of-the-month-in-equity-indexes) |
| Supporting | [AlgoEdge](https://algoedgeinsights.beehiiv.com/p/the-turn-of-the-month-effect-is-real-i-tested-it-on-26-years-of-spy-to-prove-it), SPY, 322 events: 62.4% wins, CAGR 4.83% vs 8.24% buy-and-hold, max DD 19.0% vs 55.2%. Average event return stayed near 0.42-0.43% in both halves |
| Counter-evidence | [Sean Position](https://seanposition.com/blog/turn-of-the-month-effect-spy-backtest/): 2008-2025, window days averaged 5.0 bp and other days 4.9 bp, meaning **no edge left** |
| Evidence quality | **3/5** (long history, clear logic, disputed since 2008) |
| Red flags | May be ordinary market drift; no CFD cost or swap analysis; sources are SPY, not US30; no stop in the originals |

Figures come from search extracts; the pages themselves were blocked in this session.

## AlgoWizard rules (D1)

`DOM[0]` is the calendar day of month of the bar now opening, known at the open, so there is no lookahead. `DOM[1]` is the previous bar's.

**Long entry:** `DOM[0] >= LongStart` AND `DOM[1] < LongStart`, no open position. Buy at **market** on this bar's open.
**Long exit rule:** `DOM[0] >= LongEnd` AND `DOM[0] < LongStart`, close at market on this bar's open.

**Short entry:** `DOM[0] >= 10` AND `DOM[1] < 10`, no open position. Sell at **market** on this bar's open.
**Short exit rule:** `DOM[0] >= 20`, close at market on this bar's open.
(The short is a mid-month control. If it makes money too, the calendar logic is suspect.)

**Protective exits (both):** stop loss `StopATR * ATR(20)[1]` from entry; safety exit after 12 bars. No profit target or trailing stop.
The `DOM[1]` condition limits each side to one entry per month, even after a stop.

| Parameter | Default | Range / step |
|---|---|---|
| LongStart | 28 | 24-28 / 1 |
| LongEnd | 5 | 3-7 / 1 |
| StopATR | 3.0 | 2.0-5.0 / 0.5 |

Fixed: short window 10-20.

**Approximation:** SQX may not have a "trading day of month" block, so this uses calendar days. A weekday count for 2010-2026 (holidays ignored) shows the defaults enter 1-4 trading days before month end, hold about 5 bars, and last hold through trading day +2 to +4. That gives about 200 long signals in total. With LongStart 28, February is skipped when the 28th falls on a weekend.

## Check before running
- If your build has no day-of-month block, tell me and I will write an alternative.
- Remove Sunday bars. **Swap must be on.**

## Test settings
IS 2010-2019, OOS 2020-2026. Selected timeframe first, then M1/tick for finalists.
Compare the average long trade with the average return of any 5-bar US30 hold. If they match, it is only market drift: retire it.

## Next versions, decided in advance (not built yet)
| If results show | Then v2 changes only |
|---|---|
| Shorts PF < 1, longs PF > 1.2 | Direction: long only |
| Longs lose mainly below SMA200 | Longs require `Close[1] > SMA(200)[1]` |
| Edge present but thin | Trade only after a down month (one [SPY test](https://seasonalpha.ai/en/blog/spy-turn-of-month-down-month-reversal-backtest/) claims PF 2.39 vs 1.80) |
