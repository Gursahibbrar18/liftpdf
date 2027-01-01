# IBS_NAS100_v1

Family: mean reversion | Status: Awaiting results | Created: 2026-12-31

**Hypothesis:** an index that closes near the low of its day tends to bounce over the next few days, because panic selling late in the day overshoots. The effect should be long-side only.

## Claim and evidence

| Field | Detail |
|---|---|
| Original source | A. S. Pagonidis, "The IBS Effect: Mean Reversion in Equity ETFs" (NAAIM, 2013) |
| Best evidence | [Quantpedia, 2013-2026 holdout](https://quantpedia.com/buy-the-panic-skip-the-euphoria-the-internal-bar-strength-effect-thirteen-years-later-2013-2026/): original rules frozen (IBS < 0.10 long, IBS > 0.90 short, exit next close). Longs still paid; shorts lost on every cut. [Part II](https://quantpedia.com/the-internal-bar-strength-effect-revisited-ii-calendar-and-trend-robustness-of-the-ibs-after-2013/): long book 5.00%/yr, Sharpe 1.09, max DD 6.28% (a 15-16 ETF basket, not NAS100) |
| CFD evidence | [MQL5 vendor blog, 28 Dec 2026](https://www.mql5.com/en/blogs/post/787041): MT5 real ticks 2019-2026, PF 1.50 on Nasdaq 100 (equity DD 18.9%), PF 1.24 on S&P 500 (DD 16.2%), after spread and swap |
| Counter-evidence | [Empiricalab](https://empiricalab.substack.com/p/ibs-qqq): 0.2/0.8 on QQQ with no stop or trend filter made 13.9%/yr but fell 55%. In the MQL5 test, 5 of 274 S&P trades made 92% of profit |
| Evidence quality | **4/5** (real holdout, several independent tests) |
| Red flags | Profit concentrated in a few rebound days; weak on other indices; vendor source sells a product; original has no stop |

Figures come from search extracts; the pages themselves were blocked in this session. Whether Quantpedia's figures include costs is unconfirmed.

## AlgoWizard rules (D1)

`IBS[1] = (Close[1] - Low[1]) / (High[1] - Low[1])`, where shift 1 is the last closed bar.
If your SQX build has no IBS block, use the algebraic form below; it needs no division.

**Long entry:** `Close[1] < Low[1] + LongIBS * (High[1] - Low[1])`, no open position. Buy at **market**, next bar open.

**Short entry:** `Close[1] > High[1] - ShortIBS * (High[1] - Low[1])`, no open position. Sell at **market**, next bar open.
(Published evidence says this side loses. It is here to confirm that on your data.)

**Long exit rule:** `Close[1] > High[1] - 0.20 * (High[1] - Low[1])`, close at market.
**Short exit rule:** `Close[1] < Low[1] + 0.20 * (High[1] - Low[1])`, close at market.

**Protective exits (both):** stop loss `StopATR * ATR(14)[1]` from entry; exit after `MaxBars` bars. No profit target or trailing stop.
**Time filters:** none. Weekend holds are allowed.

| Parameter | Default | Range / step |
|---|---|---|
| LongIBS | 0.20 | 0.10-0.30 / 0.05 |
| ShortIBS | 0.20 | 0.10-0.30 / 0.05 |
| StopATR | 3.0 | 2.0-5.0 / 0.5 |
| MaxBars | 5 | 3-10 / 1 |

Fixed: ATR period 14, exit level 0.20.

## Check before running
- **Daily candle:** the evidence uses the 16:00 New York cash close. A CFD daily bar usually closes about 17:00 New York, so IBS will differ on some days. Note your data's time zone.
- **Sunday bars:** remove or merge them, or IBS will fire on tiny candles.
- **Swap must be on.** Holds last several nights.
- **Same-bar exit and reversal:** in "Both", a long exit and short entry can fire together. Check how your build orders them.

## Test settings
IS 2010-2019, OOS 2020-2026. Selected timeframe first, then M1/tick for finalists. The published holdout overlaps our OOS, so our OOS is not truly unseen. Forward testing matters here.

## Next versions, decided in advance (not built yet)
| If results show | Then v2 changes only |
|---|---|
| Shorts PF < 1, longs PF > 1.2 (expected) | Direction: long only |
| Longs lose mainly below SMA200 | Longs require `Close[1] > SMA(200)[1]` |
| Many stops hit after good MFE | StopATR 3 to 4 |
