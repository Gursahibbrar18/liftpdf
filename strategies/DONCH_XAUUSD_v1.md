# DONCH_XAUUSD_v1

Family: trend following / breakout | Status: Awaiting results | Created: 2026-12-31

**Hypothesis:** gold trends persist because macro flows and central-bank buying unfold slowly. A 55-bar breakout with a slower exit catches the few large moves that pay for many small losses.

## Claim and evidence

| Field | Detail |
|---|---|
| Original source | Donchian / Turtle 55-in, 20-out |
| Daily evidence | [StatOasis, 900 backtests, 15 markets](https://statoasis.com/overfit/research/donchian-channel): gold futures long, 92 trades, 39.1% wins, PF 1.65, Ret/DD 1.86 |
| Hourly evidence | [MQL5 blog, 17 Dec 2026](https://www.mql5.com/en/blogs/post/785228), Jan 2021-Dec 2026: 55/20 made 455 trades, PF 1.24, longs +$1,501/oz, **shorts only +$95/oz**. 20/10: 997 trades, PF 1.21 |
| Counter-evidence | The hourly 55/20 lost in 2021 and 2022. [Viprasol](https://viprasol.com/blog/donchian-channel-breakout/) ranked 20/10 long-only gold 18th in its second-half test |
| Evidence quality | **3/5** |
| Red flags | Leans on the recent gold rally; a handful of trades make the profit; costs unclear; the MQL5 post also quotes different PFs (1.82, 2.59) that I could not reconcile |

Figures come from search extracts; the pages themselves were blocked in this session.

## AlgoWizard rules (main timeframe H4)

**Long entry:** `Close[1] > Highest(High, EntryN)[2]`, no open position. Buy at **market**, next bar open.

**Short entry:** `Close[1] < Lowest(Low, EntryN)[2]`, no open position. Sell at **market**, next bar open.

**Long exit rule:** `Close[1] < Lowest(Low, ExitN)[2]`, close at market.
**Short exit rule:** `Close[1] > Highest(High, ExitN)[2]`, close at market.

Shift 2 matters: it keeps the signal bar out of its own channel. With shift 1 the entry could never trigger.

**Initial stop (both):** `StopATR * ATR(20)[1]` from entry. No profit target, trailing stop or time exit.
**Time filters:** none. Weekend holds are allowed.

Closed-bar entries with market orders are deliberate: they avoid relying on optimistic stop-order fills on breakout bars.

| Parameter | Default | Range / step |
|---|---|---|
| EntryN | 55 | 20-100 / 5 |
| ExitN | 20 | 10-50 / 5 |
| StopATR | 3.0 | 2.0-5.0 / 0.5 |

## Check before running
- In SQX, set the Highest block to use **High** and the Lowest block to use **Low**. A [roadmap ticket](https://roadmap.strategyquant.com/tasks/sq4_2960) reports that mirrored rules can produce Lowest(High), so build the short side by hand.
- **Swap must be on.** Long-gold financing can be a large cost on multi-week holds.

## Test settings
IS 2010-2019, OOS 2020-2026. Selected timeframe first, then M1/tick for finalists.
The IS period holds gold's 2013-2015 decline and the OOS a strong rally. **A great OOS long result alone is not proof of an edge**: compare it with simply holding gold.

## Next versions, decided in advance (not built yet)
| If results show | Then v2 changes only |
|---|---|
| Shorts PF < 1, longs PF > 1.2 | Shorts require `Close[1] < SMA(200)[1]` |
| Winners give back most of their MFE | ExitN 20 to 10 |
| Losses cluster in flat markets | Entry requires `ADX(14)[1] > 20` |
