# Main Strategy: Long Disposition Stocks

A long strategy that uses the official **disposition-stock list** published by TWSE / TPEx as its entry signal: enter during the disposition period and exit at release (`period_end`).

**The weekly research timeline is in [RESEARCH.md](RESEARCH.md) (in Chinese). The early entry signal (two consecutive days of the first clause) is a separate strategy, see [README_early_entry_signal.md](README_early_entry_signal.md).**

> **Regime:** all results below are for the disposition rules in force before 2026-08-10 (10/12-trading-day disposition periods, batch auctions every 5 or 20 minutes). They do not carry over directly to the new rules.

---

## Final strategy settings

| Parameter | Value | Notes |
|---|---|---|
| `entry_day_index` | **2** | Enter on the 2nd trading day of the disposition period |
| `entry_price_mode` | **open** | Fill at the entry day's open |
| Stop-loss | **None** | Hold to `period_end` |
| Exit | `period_end` close | Hold to release |
| Commission | 0.001425 × 20% | Charged on both buy and sell |
| Securities transaction tax | 0.003 (full rate) | Charged once on exit (overnight holding, no day-trade discount) |
| Slippage | 0.1% | Base scenario |
| Capital | NT$1,000,000 per trade | Fixed-amount simulation |

> An earlier version used a 9% trailing stop. A paired comparison showed the stop cut winners during pullbacks and lowered returns overall (with day-5 entry: mean 2.10% vs 3.65% without a stop), so the stop was removed. Full numbers for the 9% stop version are in [RESEARCH.md](RESEARCH.md), "previously tested versions".

---

## Results

| Metric | Value |
|---|---|
| Trades | 2,340 |
| Win rate | 58.2% |
| Mean return | **4.00%** |
| Median return | 2.61% |
| Return standard deviation | 16.30% |
| Mean P&L (NT$) | 40,021 |
| Total P&L (NT$) | 93,648,177 |
| Mean holding days | 9.19 |

> No stop-loss buys a higher return at the cost of a heavier tail: the worst single trade can lose around 40% in a real crash (mostly speculative biotech stocks). A 9% stop cuts the mean of the worst 30 trades from about −33% to about −10%; this is a trade-off between return and downside risk, see [RESEARCH.md](RESEARCH.md).

### Results by disposition order

Events are split into three groups by `disposition_order`. **All three groups are executable with no look-ahead bias**: the grouping uses only information known when the order is placed.

| Group | Definition | Trades | Win rate % | Mean % | Median % |
|---|---|---|---|---|---|
| First disposition | First disposition (**all**) | 1,585 | 55.7 | 3.50 | 1.78 |
| Escalated 20-minute | Second or later, overlapping **any** earlier disposition period | 354 | 61.0 | 5.19 | 4.15 |
| Independent 20-minute | Second or later, overlapping **no** earlier disposition | 401 | 65.3 | 4.94 | 4.92 |

(The table is a snapshot of the baseline with day-2 entry; full entry-day 1–11 curves for each group are in the three charts below. Total events: 2,350 = 1,592 + 355 + 403; the three groups are disjoint and exhaustive. Trade counts are slightly lower because some entry days were suspended or had no daily bar.)

> **Grouping fix (look-ahead bias):** an earlier version split first dispositions into "pure 5-minute, never escalated later" and "first leg of a later escalation". **At order time one cannot know whether a first disposition will escalate**, so that split was not executable and was merged into a single "first disposition (all)" group. The second and third groups need only historical information (the earlier disposition was already announced), so they are kept.

> **Grouping fix (broken escalation chains → full overlap check):** the old rule compared only **adjacent** events of the same stock and only accepted "previous = first disposition", which missed two cases:
> 1. Chains of three or more (first → second → third) broke at the third leg: the third still fell within the original first disposition period but, because the previous event was "second or later", it was labeled independent 20-minute (25 trades, e.g. 1467, 3661, 1325).
> 2. 20-minute → 20-minute chains: the current event overlapped the previous 20-minute disposition but no longer the original first one; this is still "disposed again before the previous disposition ended" (79 trades, e.g. 3086, 2492, 3026).
>
> The current rule checks **all** earlier disposition events (not only adjacent ones, and not only when the previous one was first): if the current `period_start` falls within `[period_start, period_end]` of any earlier event, it is labeled escalated 20-minute. In total 104 trades moved from independent to escalated. The earlier event's announcement date must be strictly before the current one, so only historical information is used.
>
> After the fix, the two groups' "days since the previous disposition ended" ranges **do not overlap at all**: every escalated 20-minute event is ≤ 0 days (median −8, i.e. disposed again before the previous disposition ended) and every independent 20-minute event is ≥ 1 day (median 11). The independent group was verified to have zero overlaps with earlier events.

**First dispositions are clearly weaker; escalated and independent 20-minute dispositions are similar and stronger.** This suggests that reaching a second or later disposition is itself the key signal: whether it is an independent second disposition or an escalation from the previous one, once a stock reaches 20-minute controls, the rebound after buying is clearly better than for stocks disposed only once. Many first dispositions are "locked up briefly and released" with weak momentum; stocks that reach a second disposition usually have stronger themes and capital behind them.

#### Entry-day curves by group

Each group was scanned over entry days 1–11 (no stop, open entry); the best entry day differs by group:

![First disposition, return by entry day](charts/entry_return_by_day_first.png)

*First disposition (all): best on day 2 (3.50%), but days 2–4 are almost flat (about 3.5%).*

![Escalated 20-minute, return by entry day](charts/entry_return_by_day_esc20.png)

*Escalated 20-minute: best on day 2 (5.19%); higher early, declining later.*

![Independent 20-minute, return by entry day](charts/entry_return_by_day_indep20.png)

*Independent 20-minute: best on day 3 (5.19%), peaking on days 2–3.*

**The groups' best entry days broadly agree** (first: days 2–4 flat; escalated: day 2; independent: day 3). The baseline `entry_day_index=2` sits near each group's best range. For the whole sample, differences in mean return among days 2–6 are within noise (the single-trade standard deviation of about 16% is far larger than the differences), so choosing day 2 does not prove it is optimal.

> **Key caveat (do not omit): all numbers above assume 0.1% slippage, which has not been checked against market-microstructure data.** Disposition stocks trade in batch auctions every 5 or 20 minutes, so the fill price can differ substantially from the price seen when the order is placed. If slippage is higher than assumed, returns fall accordingly. A precise estimate of real slippage is not done yet, **so the results do not support live trading.**

**No Sharpe ratio is reported yet**: the current calculation annualizes multi-day holding returns as if they were daily returns, so the number is not reliable. A full daily equity curve is needed and has not been built.

---

## Supplementary variant: 20% fixed stop × market × first-clause direction

> **Status: supplementary analysis, not the official version.** The official version is still the no-stop baseline above; `BASELINE_CONFIG` is **unchanged**. This variant uses extra analysis code (job tmp `variant_main_stop20.py`, not in the repository) that calls `event_backtest.build_trade_level` and **does not change the core logic of `event_backtest.py`**.

**Settings:** same as the baseline (day 2, open entry, hold to release) except for a **20% fixed stop**: stop = entry price × (1 − 0.20), **fixed and not reset with each close** (as `entry_fixed`, not `trailing_daily`), checked **from the entry day on**.

**Direction split:** only for events that have a first clause with an identifiable direction. The first-clause direction is read from the "first clause" section of the attention-stock `raw_info` (up or down), using the most recent record within 30 days before `period_start`. Of 2,340 trades, **1,916 have an identifiable direction** and **424 do not fit the four groups** (136 have a first clause whose direction could not be parsed, 288 have no first clause); the latter are listed separately.

**Results for the four groups (no stop vs 20% fixed stop):**

| Group | n | Unique stocks | No stop: win rate / median / total P&L | 20% stop: stop rate / win rate / median / total P&L |
|---|---|---|---|---|
| TWSE, down trigger | **38** | 33 | 78.9% / 9.91% / 4,664,556 | 10.5% / 73.7% / 9.91% / 3,985,951 |
| TWSE, up trigger | 611 | 328 | 54.5% / 1.61% / 18,208,079 | 13.9% / 53.4% / 1.16% / 14,968,901 |
| TPEx, down trigger | **133** | 89 | 70.7% / 8.56% / 12,215,673 | 23.3% / 63.9% / 6.10% / 7,761,359 |
| TPEx, up trigger | 1,134 | 447 | 55.6% / 1.87% / 38,707,687 | 13.0% / 54.8% / 1.64% / 35,973,032 |
| (ungrouped) | 424 | 193 | 64.4% / 3.97% / 19,852,180 | 8.0% / 63.9% / 3.88% / 16,809,315 |

**Sample limits:**
- **TWSE down triggers have only 38 trades (33 stocks) and TPEx down triggers 133 (89 stocks).** Down triggers are rare by nature (disposed after a crash, buying the rebound); samples are small and uneven across years, so these numbers are indicative only and cannot support a conclusion on their own. Up-trigger samples are ample (611 / 1,134).

**Observations:**
- Without a stop, down triggers (buying the rebound) have much higher medians than up triggers (TWSE 9.91% vs 1.61%, TPEx 8.56% vs 1.87%), consistent with the first-clause direction split in [RESEARCH.md](RESEARCH.md); after splitting by market, the down-trigger samples are smaller still, so caution is needed.
- With a 20% fixed stop, **medians and total P&L fall in all four groups**: stop rates of 10–23% mostly cut positions that would have recovered, which costs more than the tail losses avoided — the same direction as the main strategy's decision to remove the stop. TPEx down triggers are hit hardest (median 8.56% → 6.10%, stop rate 23.3%).
- **Conclusion: a 20% fixed stop does not improve this strategy; the official version stays without a stop.** The table is only a reference for the downside-risk trade-off.

---

## Full research process

The data-cleaning pipeline (L0–L6), data findings during cleaning, how the backtest methodology evolved (close vs open entry, where the 9% trailing stop came from and why it was removed), the entry-day decision, and all **known limitations** are in **[RESEARCH.md](RESEARCH.md)** (in Chinese).

---

## How to run

```bash
# .env needs FINMIND_TOKEN (Sponsor tier; the disposition list is a paid dataset)
echo 'FINMIND_TOKEN=<your_token>' > .env

python verify_disposition_data.py    # check raw data format
python clean_disposition_data.py     # build disposition_events_clean.csv
python event_backtest.py             # backtest, baseline, slippage sensitivity
python make_charts.py                # build charts
```

---

## File layout

```
data_loader.py               data download and cache (FinMind API)
clean_disposition_data.py    disposition-event cleaning pipeline (L1–L6)
verify_disposition_data.py   raw data format checks
event_backtest.py            event backtest engine (baseline, entry-timing scan, stops, slippage sensitivity)
make_charts.py               research charts
charts/                      output charts (PNG)
data/                        data cache and outputs (gitignored)
  disposition_events_clean.csv  cleaned dataset (2,350 completed events)
  baseline_summary.csv          baseline settings and results
  trade_level.csv               trade list
RESEARCH.md                  full research process and known limitations
```

> `portfolio_backtest.py` / `signals.py` / `strategy.py` / `backtest.py` / `main.py` belong to an existing **day-trading backtest engine** unrelated to this research and were not modified. That system's original documentation can be recovered with `git show 576616a:README.md`.
