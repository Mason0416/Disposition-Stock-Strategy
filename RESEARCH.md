# Long Disposition-Stock Strategy — Full Research Process

This document records the full research process: data sources and cleaning, findings during cleaning, how the backtest methodology evolved, the reasoning behind the entry-day choice, and all known limitations.

Final strategy settings and results are in **[README.md](README.md)**.

> **⚠️ This project is closed.** The new disposition rules took effect on **2026-08-10**: the disposition period was cut to 5 trading days, matching frequency was unified to about every 2 minutes (no more 5-minute / 20-minute distinction), and the price-difference thresholds for high-priced stocks were adjusted. Every specific number in this document is tied to the old rules and **no longer applies to live trading decisions**; the three disposition groups in particular lose their basis entirely. The document is kept only as a historical research record and a methodology reference; see "[Project closure](#project-closure)" at the end.

> **One-sentence conclusion (old rules):** the current baseline (enter at the day-2 open, no stop) has a positive edge under a 0.1% slippage assumption (mean about 4%), but that slippage assumption has not been validated with market-microstructure data. Disposition stocks trade in batch auctions, so real slippage may be much higher. The results do not yet support live trading.

---

## Research timeline

Progress is recorded weekly; new work is added as a new block below and earlier records are not overwritten.

### 2026/07/13 – 2026/07/19

- Built the disposition-stock cleaning pipeline (L1–L6): market filter, standard 5/20-minute specification only, excluding DRs / ETFs / the innovation board, 10/12-trading-day periods only, completed events only; also fixed a phantom day in the trading calendar and a timing problem in `TaiwanStockInfo`.
- Built the event backtest engine; baseline fixed at **day-5 entry, open price, 9% trailing stop** (stop line recalculated daily, triggered by the intraday low).
- Entry-day 1–11 scan, slippage sensitivity analysis, review of a flaw in the Sharpe calculation.
- `stop_basis` comparison (`trailing_daily` vs `entry_fixed`) — kept `trailing_daily` after testing (difference not significant).
- Split the documentation into README (strategy) and RESEARCH (process).
- (commits: 371d3c4, 89d236a, ff64ded, c6bcf13)

### 2026/07/20 – 2026/07/26

- **Attention-stock history pipeline:** tested the dated endpoints on the TWSE / TPEx websites and downloaded the full 2020–2026 history; multi-hot clause encoding (market prefixes `twse_/tpex_`) and numeric-field cleaning; fixed a TPEx clause-13 full-width parenthesis parsing bug and a gap in the back-off retry for TWSE rate limits / timeouts.
- **Baseline changed to no stop:** confirmed that the −100% for 2924 (Tung Ling-KY) was a data error (the `period_end` close was recorded as 0); a paired t-test showed no significant benefit from the 9% stop (it cut winners during pullbacks), so the stop was removed.
- **Three disposition groups:** first found and fixed a look-ahead bias ("whether this disposition will escalate later" is unknowable at order time) and switched to an executable version — first disposition / escalated 20-minute / independent 20-minute.
- **Entry day changed from day 5 to day 2** (without a stop, the overall mean and total P&L are slightly higher, and day 2 is closer to each group's best entry range); removed an outdated slippage-sensitivity section.
- **Early long signal exploration (two consecutive days of the first clause):** an early-entry version independent of the main strategy, applying the correct key-price formulas separately for TWSE / TPEx, limited to 4-digit common stocks, with BASELINE costs; see the separate section below. The code lives in job tmp and is not in the repository.
- **(Later the same week) the early long signal was disproved after checking:** the entry condition checked only `high ≥ key` and not `low ≤ key`, so 67% of entries used prices that never traded that day; after the fix, the clean executable subset has negative returns (TWSE 40.9% / −0.97%, TPEx 41.8% / −1.33%). See "Later correction" at the end of that section.
- (commits: 0e30a60, 44f4b55, 91105b5, e3751c5, plus later commits that week)

### 2026/08/03 – 2026/08/09

- **Audit of the three disposition groups:** before splitting clause 6 by group, audited the grouping itself. Mutual exclusivity (sum 2,350), the 5/20-minute classification (zero mismatches when cross-checking TWSE short codes against TPEx matching minutes; a random sample of 20 all agreed) and look-ahead all passed.
- **Found and fixed a broken escalation-chain bug:** `assign_escalation_groups()` originally compared only adjacent events of the same stock, so with three or more consecutive dispositions the third leg was mislabeled "independent 20-minute". Fixed in two stages (first extending to all earlier first dispositions, then to any earlier disposition event); 104 trades moved to escalated 20-minute; the three groups became 1,592 / 355 / 403, and independent 20-minute reached zero overlap.
- **Corrected two of my own mistakes:** the first audit wrongly used the day-5 entry convention (the real one is day 2) and misjudged "14.5% known escalation"; the correct answer is 0 trades. The README's three-group table had also been on the outdated day-5 convention and was updated.
- (commits: bc25e34, 8439219, plus this documentation)

---

## Data sources

All data comes from the **FinMind API** (Sponsor tier):

| Dataset | Use | Paid |
|---|---|---|
| `TaiwanStockDispositionSecuritiesPeriod` | Historical disposition list | Sponsor only |
| `TaiwanStockInfo` | Basic stock data (market, industry) | Free |
| `TaiwanStockPrice` | Daily price and volume | Free |
| `TaiwanStockTradingDate` | Trading calendar (for disposition period length) | Free |

---

## Data-cleaning pipeline (L0–L6)

The raw 3,970 disposition records are filtered layer by layer down to 2,350 completed events:

| Step | Remaining | Change | Notes |
|---|---|---|---|
| L0 raw data | 3,970 | — | Whole market, 2020-01-01 to 2026-07-15 |
| L1 TWSE/TPEx only | 2,968 | -1,002 | Excludes 166 emerging-board records and 836 warrants / convertibles etc. with no basic data |
| L2 normalization | 2,968 | 0 | Condition classification, disposition order (no filtering) |
| L3 standard 5/20-minute specification only | 2,636 | -332 | Excludes changed trading methods (10/25 minutes), split-session batch auctions (45/60 minutes) and records with no order information |
| L4 exclude non-common stocks | 2,453 | -183 | 170 depositary receipts, 12 innovation-board stocks, 1 ETF |
| L5 10/12 trading days only | 2,354 | -99 | Excludes periods not extended for typhoon / market closures |
| L6 completed events only | **2,350** | -4 | Excludes in-flight events with `period_end >= today` |

**Final dataset:** `tpex` 1,467 / `twse` 883; 2,132 events with a 10-trading-day period and 218 with 12 trading days (the 12-day ones are cases with tightened day-trading rules); 1,592 first dispositions and 758 second-or-later. 871 stocks in total, announcement dates 2020-01-02 to 2026-06-25.

### Two sample counts (to avoid confusion)

- **2,350 events:** rows in `disposition_events_clean.csv`.
- **2,340 trades:** trades actually produced by the baseline (day-2 entry). The difference comes from stocks suspended on the entry or exit day, which are skipped — a correct skip, not a data error.

L6 uses "`period_end` strictly before today" as the cut-off, which ensures (a) no use of same-day prices that are not yet final; (b) the sample grows only when **new disposition events occur**, and never drifts because an existing event receives its exit price. Before the fix, the baseline drifted from 2,344 to 2,349 trades with no code change, which is where that reproducibility problem came from.

---

## Data findings during cleaning

**The `condition` field has 16 raw values, and TWSE and TPEx use two completely different wording systems** for the same thing (`連續三次` vs `連續3個營業日`), so it must be normalized with an exact mapping table rather than substring matching.

**`disposition_cnt` is not "which disposition this is"** but the stock's cumulative number of dispositions. The real disposition order must be read from `measure`: TWSE uses short codes (`第一次處置` / `第二次處置`), while TPEx uses long legal text and can only be inferred from the matching interval (5 minutes = first, 20 minutes = second or later). In real stock samples the two are **fully disjoint with zero overlap** — no row can be used to cross-calibrate them.

**`TaiwanStockInfo` is not a snapshot table** but a many-to-many set of labels accumulated across years (the same stock can have several rows with different `industry_category` on the same day), and its `date` field is FinMind's record-creation date, not an effective date. The innovation-board check therefore uses the suffix of `stock_name` in the disposition data itself (`-創` / `-KY創`) — the name at the time of the event, which is more reliable than the misaligned basic data. (The suffix must be anchored to the end of the name; otherwise ordinary companies such as 緯創, 群創 and 鈺創 would be wrongly removed.)

**Disposition-period length is determined by tightened day-trading rules, not by disposition order:** tightened ⟺ 12 trading days (219/222 consistent), not tightened ⟺ 10 trading days.

**`TaiwanStockTradingDate` lists a market holiday as a trading day.** 2026-07-10 appears in the trading calendar, but a cross-check with five large stocks (TSMC, Hon Hai, MediaTek, Chunghwa Telecom, Taiwan Cement) shows no prices that day (no trading in the whole market). Out of 1,609 calendar trading days, this is the only phantom day. When the calendar is loaded, such days are validated against real prices of reference stocks and removed; otherwise events spanning that day would count one extra `trading_days` and misalign `entry_day_index`.

---

## Backtest methodology

**Entry:** for each event, the trading days between `period_start` and `period_end` are labeled `entry_day_index = 1..trading_days`, and days 1 to `trading_days - 1` are each scanned as the entry day (the last day is excluded because entering and exiting on the same day is meaningless).

**Exit:** fixed at the `period_end` close (when the stop is not hit).

**Stop-loss (9% trailing):**
- The stop line is recalculated daily: `stop_line(t) = close(t-1) x (1 - 0.09)`
- Trigger: the day's **intraday low** `low <= stop_line(t)`
- Fill: the day's stop line, minus one more slippage deduction
- If not triggered, update the previous close and check the next day; hold to `period_end` only if never triggered
- Suspended days (no data) are skipped and not replaced with the previous day's price

### Entry price: close → open

Early backtests (including the entry-day scan) entered at the **close**. After the execution plan changed to entering at the **open**, the two differ systematically: prices tend to rise during the disposition period, so "buying at today's open costs more than yesterday's close", and open entry lowers returns overall. Open entry also means **holding the position for the whole entry day**, so that day's intraday low is a real risk; hence `stop_from_entry_day=True` checks the stop from the entry day.

There is also a guard: if the entry-day open is already below the stop line, the position was bought below the stop line and cannot be sold at the stop line (otherwise the stop would be recorded as a gain), so the fill is set to the open price.

### Fixing the stop model (an important finding)

The first version used "triggered when the close breaks the stop line, but filled at the stop-line price", which is logically impossible — if the close is already below the stop line, the stock cannot be sold at the stop-line price. After switching to "triggered by the intraday low", the overall mean return fell from **an inflated 3.34% to 1.92%**. That assumption created 1.92 pp of fake profit out of nothing, more than the effect of raising slippage from 0.1% to 1% (1.85 pp).

At the same time the stop was widened from a fixed 2% to a 9% trailing stop: for disposition stocks that move 10%+, a 2% stop is not risk control but a random exit, with a 52.5% hit rate and a median return equal to the stop (−2.54%). With 9% the hit rate fell to 31.7% and the median turned positive.

### Gap adjustment (`gap_adjusted`)

18.5% of stop exits had already gapped below the stop line at the open, where a fill at the stop line is impossible. This mode fills at `min(stop line, day's open)` to measure how optimistic the "fill at the stop line" assumption is. (This analysis is from the earlier 9% stop period; the current baseline has no stop.)

### Previously tested version: 9% trailing stop (now removed)

The current baseline **has no stop** (hold to `period_end`). Before that, a 9% trailing stop (stop line recalculated from the previous close each day, triggered by the intraday low, checked from the entry day) was the baseline; it was removed after comparison. The two versions side by side (other parameters identical: day-5 open entry, 0.1% slippage):

| Version | Trades | Win rate % | Mean % | Median % | Mean P&L (NT$) | Total P&L (NT$) | Mean holding days |
|---|---|---|---|---|---|---|---|
| 9% trailing stop (earlier version) | 2,340 | 50.7 | 2.10 | 0.24 | 20,962 | 49,051,098 | 5.07 |
| **No stop (current baseline)** | 2,340 | 59.8 | **3.65** | 2.88 | 36,524 | 85,465,816 | 6.19 |

**Why the stop was removed:** a **paired t-test** on each trade's `P&L difference = no stop − with stop` (2,340 trades, 1,224 identical in both versions) — the difference is not statistically significant (p≈0.15, 95% CI includes 0), but the point estimate and the mechanism consistently point to "on these volatile, upward-drifting disposition stocks, a trailing stop cuts more winners than it saves losers". Splitting the 588 trades where only one version stopped out: the 310 trades that stopped out only in the stop version end at **+8.24%** on average without a stop (winners cut early); only the 278 trades that fell to −9% only in the no-stop version are real losses (mean −3.03%). The first group is larger, so removing the stop is better overall.

**The cost is tail risk:** without a stop the worst 30 trades average −33%; a 9% stop cuts that to −10%. The worst single trades are mostly real crashes (speculative biotech stocks in 2020, such as 合一, 中天 and 杏國, around −40%). One trade (2924 Tung Ling-KY, 2022-03) shows −100%, which turned out to be a **data error**: its `period_end` OHLC (2022-03-17) is recorded as 0, while it actually traded normally around NT$34 on the days before and after and was not delisted (the same code was later renamed 宏太-KY). This artifact lowers the no-stop mean by about 0.04 pp, which is tiny, so it is left in the numbers.

### Stop basis: daily reset vs fixed at entry (tested alternative, from the earlier stop period)

The current baseline resets the stop line daily (`trailing_daily`), following the previous close. A comparison group `entry_fixed` was also tested: the stop line stays at `entry_price x (1 - 0.09)` for the whole trade and does not move with the price. All other parameters follow the baseline (day-5 open entry, stop checked from the entry day, 9% stop).

| Stop basis | Trades | Win rate % | Stop hit rate % | Mean % | Median % | Mean holding days | Mean P&L (NT$) | Total P&L (NT$) |
|---|---|---|---|---|---|---|---|---|
| `trailing_daily` (daily reset, **baseline**) | 2,340 | 50.7 | 37.1 | 2.10 | 0.24 | 5.07 | 20,962 | 49,051,098 |
| `entry_fixed` (fixed at entry) | 2,340 | 50.8 | 35.7 | 2.29 | 0.31 | 5.09 | 22,947 | 53,696,401 |

**Mechanism:** the `entry_fixed` stop sits 9% below the entry price and does not rise with the price, so it never cuts a position early while it is still profitable; the `trailing_daily` stop follows the price, so a big winner is stopped out as soon as it pulls back 9% from its recent high.

The 588 trades where only one version stops out show the difference clearly:

- **The 310 trades stopped only by `trailing_daily`** end at **+8.24% on average** under `entry_fixed` — they are **winners** cut early by the trailing stop during pullbacks.
- **The 278 trades stopped only by `entry_fixed`** end at **−3.03% on average** under `trailing_daily` — they are **real losses** (a slow slide to −9%) that the trailing stop missed because its line slid down too.

In other words, the two stops catch different groups: `trailing_daily` tends to cut winners in pullbacks, and `entry_fixed` tends to catch slow-sliding losers. `entry_fixed` has a slightly higher nominal return (+0.19 pp), but the difference is small and not large enough to justify switching.

> **`entry_fixed` is a tested alternative; the baseline at the time kept `trailing_daily`.** It is worth re-evaluating together with other changes in the future (for example a wider stop or a different exit rule).

---

## Entry-timing analysis

> **Note (relation to the current baseline):** this section records **how the entry-day choice evolved**. Its charts and numbers come from full-sample scans of the earlier version (9% stop, partly close-price entry), on which day 5 was chosen at the time. **The current baseline is no stop, day-2 entry** — without a stop, day 2 has a slightly higher mean return and total P&L than day 5 for the whole sample, and in the three-group scans every group's best entry day is day 2 or 3. The paragraphs below are kept as a decision trail; their "choose day 5" conclusion has been superseded.

> The charts below come from the close-price entry, full entry-day scan version and show the shape of entry timing.

### Days 2–6 are best, with no statistically significant difference among them

![Mean return by entry day](charts/entry_return_by_day.png)

With close-price entry, day 4 has the highest nominal mean (2.63%), but **the 95% confidence intervals of days 2–6 overlap** (2.20–2.63%, half-widths 0.44–0.54 pp), so they cannot be ranked statistically. The honest conclusion is "no difference among days 2–6", not "day 4 is best". Both ends are clearly worse: day 1 has the longest exposure and a 53.5% stop rate; from day 9 on only about 2 days of exposure remain, too few to capture the move.

### Stop hit rate by entry day (mechanical)

![Win rate and stop-loss hit rate by entry day](charts/entry_winrate_stoprate.png)

The stop hit rate falls monotonically with the entry day (later entry means less exposure), while the win rate rises slowly. The best entry timing sits in the middle, where these two forces offset each other.

### The best entry day changes with the entry-price basis

Re-running the full entry-day scan with **open-price entry (stop checked from the entry day)** shifts the best day later:

| entry_day_index | Open: mean % | Open: rank | Close: mean % | Close: rank | Open − close |
|---|---|---|---|---|---|
| 1 | 0.69 | 11 | 1.67 | 7 | -0.98 |
| 2 | 1.31 | 8 | 2.20 | 5 | -0.89 |
| 3 | 1.74 | 5 | 2.25 | 4 | -0.51 |
| 4 | 1.85 | 4 | 2.63 | 1 | -0.78 |
| **5** | **2.10** | **1** | 2.41 | 2 | -0.31 |
| 6 | 1.94 | 2 | 2.36 | 3 | -0.42 |
| 7 | 1.86 | 3 | 2.06 | 6 | -0.20 |
| 8 | 1.69 | 6 | 1.62 | 8 | +0.07 |
| 9 | 1.22 | 9 | 0.42 | 10 | +0.80 |
| 10 | 1.39 | 7 | 0.99 | 9 | +0.40 |
| 11 | 1.01 | 10 | -0.00 | 11 | +1.01 |

The close version peaks nominally on day 4 and the open version on day 5. The difference comes from **momentum** during the disposition period: the penalty of "the open costs more than the previous close" is largest for early entry (day 1 −0.98 pp, day 2 −0.89 pp) and shrinks or even turns into a bonus later, which pushes the best day later. **So the entry-day choice depends on the entry-price basis and is not fixed.**

### Why the earlier baseline chose day 5 (now changed to day 2)

> The reasoning below is for the earlier version (9% stop); **the current baseline uses day 2** (see the note at the start of this section). It is kept as a decision trail.

- With open entry, day 5 has the highest nominal return (2.10%), but its gap to days 3–8 (1.74%–1.94%) is all within statistical noise — the single-trade standard deviation is about 12%, far larger than these differences. Day 5 was **not chosen because it was proven statistically best**.
- With returns this close, day 5 was chosen over day 4 for **capital efficiency**: entering a day later shortens the holding period (5.07 vs 5.60 days) and turns capital over faster.
- What is certain is only that this middle band is clearly better than day 1 (53.5% stop rate) and day 9 onward (too little exposure).

(Day 2 was later adopted: without a stop, the overall day-2 mean of 4.00% is slightly above day 5's 3.65% and total P&L is 9.6% higher, and it is closer to each group's best entry range; the cost is a longer average holding period.)

---

## Why no Sharpe ratio is reported yet

Applying the current Sharpe calculation, "daily realized P&L / daily nominal exposure", gives an unreliably high value (5.47 at one point), because:
1. each point in the series is a **holding-period return** of about 6 trading days on average, yet it is treated as a daily return and annualized with √252;
2. each exit day averages several events, which dilutes the standard deviation;
3. days without exits are left out of the series, which removes the "no gain, no loss" days.

A credible number needs a full daily equity curve that covers every trading day and includes **mark-to-market changes in open positions**, with the number of simultaneous positions set by a real capital limit (which runs into the full-prepayment requirement). This has not been done yet.

---

## 2026/07/20 – 2026/07/26

> The sections below (clause combinations, first-clause direction split, conclusions on excluding clause 2 / 11 directions) are research added this week. The sections above this heading are earlier content.

## Clause combinations

Disposition events are triggered by attention-stock "clauses" (clauses 1–8, see `analyze_clauses.py`). The clause set is reconstructed from attention records that already existed when the event was announced — **no look-ahead** (the attention records in the look-back window precede the disposition announcement). Labeled results are saved in `data/disposition_events_with_clauses.csv`.

### Single clause vs combinations: clause 6 may be a "companion" enhancer

Among single-clause marginal results (current baseline: day 2, open, no stop; overlaps allowed), clause 6 (abnormal P/E or P/B) at 5.63% and clause 2 at 5.56% stand out. But breaking them into **specific combinations** shows a key finding:

- **The 147 trades that hit only clause 6 average just 3.37%** (combination `(6)`), clearly below clause 6's marginal 5.63%.
- The gap comes from combinations where clause 6 **appears together with other clauses**: `(1,6)` 14.70%, `(1,4,6)` 6.68%, `(2,6)` 5.12%, `(2,4,6)`, `(4,6)` 6.59% and so on.

That is, much of clause 6's high marginal return comes from cases where it appears together with other clauses; **on its own (clause 6 only) it is not especially good**. This suggests clause 6 may be a "companion" enhancer rather than a signal that works alone. (Note: most multi-clause combinations have small samples; judge reliability from the trade-count column below.)

### Full combination table (41 combinations, by total P&L, high to low)

Profit/loss ratio = average gain of winning trades ÷ average loss of losing trades (absolute), in P&L (NT$); `inf` = all winners, `0` = all losers (mostly combinations with 1–3 trades). Full data in `data/clause_combo_table.csv`.

| Combination | Trades | Total P&L (NT$) | Mean P&L (NT$) | Mean % | Median % | Win rate % | P/L ratio |
|---|---|---|---|---|---|---|---|
| (1) | 1,850 | 68,711,549 | 37,141 | 3.71 | 2.22 | 57.0 | 1.38 |
| (6) | 147 | 4,956,161 | 33,715 | 3.37 | 3.02 | 63.9 | 1.30 |
| (2) | 76 | 4,496,380 | 59,163 | 5.92 | 2.19 | 61.8 | 2.04 |
| (1,6) | 19 | 2,792,351 | 146,966 | 14.70 | 12.23 | 73.7 | 4.91 |
| (1,2,4) | 17 | 2,363,775 | 139,046 | 13.90 | 14.36 | 82.4 | 1.45 |
| (1,4,6) | 25 | 1,670,841 | 66,834 | 6.68 | 8.78 | 60.0 | 2.28 |
| (1,3,4,6) | 7 | 1,333,881 | 190,554 | 19.06 | 13.62 | 100.0 | inf |
| (2,6) | 26 | 1,330,622 | 51,178 | 5.12 | 3.63 | 61.5 | 1.89 |
| (1,2,4,6) | 22 | 1,248,229 | 56,738 | 5.67 | 5.20 | 63.6 | 1.45 |
| (2,4) | 16 | 1,176,588 | 73,537 | 7.35 | 7.16 | 68.8 | 2.51 |
| (4,6) | 9 | 592,687 | 65,854 | 6.59 | 4.51 | 77.8 | 2.05 |
| (1,2,3,5) | 3 | 549,705 | 183,235 | 18.32 | 7.91 | 66.7 | 2.47 |
| (1,2,4,5,6) | 3 | 416,663 | 138,888 | 13.89 | 8.97 | 66.7 | 3.10 |
| (1,3,4,7) | 2 | 403,503 | 201,752 | 20.18 | 20.18 | 100.0 | inf |
| (1,2,5,6) | 1 | 359,918 | 359,918 | 35.99 | 35.99 | 100.0 | inf |
| (2,3,4) | 3 | 324,792 | 108,264 | 10.83 | 11.62 | 66.7 | 7.81 |
| (1,3,4) | 27 | 297,364 | 11,014 | 1.10 | -0.56 | 48.1 | 1.27 |
| (1,2,3,4,6) | 6 | 274,061 | 45,677 | 4.57 | 3.10 | 66.7 | 1.74 |
| (1,2,6) | 4 | 267,184 | 66,796 | 6.68 | 7.49 | 75.0 | 1.18 |
| (1,2) | 7 | 227,776 | 32,540 | 3.25 | -2.52 | 42.9 | 2.37 |
| (2,4,6) | 4 | 225,934 | 56,484 | 5.65 | 6.33 | 100.0 | inf |
| (1,3,5) | 2 | 190,242 | 95,121 | 9.51 | 9.51 | 100.0 | inf |
| (1,4,5,6) | 1 | 165,279 | 165,280 | 16.53 | 16.53 | 100.0 | inf |
| (1,2,5) | 3 | 156,097 | 52,032 | 5.20 | 8.62 | 66.7 | 0.91 |
| (1,3,4,5) | 5 | 142,862 | 28,573 | 2.86 | 8.56 | 80.0 | 0.34 |
| (1,3,4,5,6) | 3 | 113,308 | 37,769 | 3.78 | 3.87 | 66.7 | 2.34 |
| (1,3,4,6,7) | 1 | 110,629 | 110,629 | 11.06 | 11.06 | 100.0 | inf |
| (1,2,3,4,5) | 8 | 108,060 | 13,508 | 1.35 | -1.53 | 50.0 | 1.22 |
| (1,3) | 5 | 66,422 | 13,284 | 1.33 | 5.83 | 60.0 | 0.88 |
| (1,4,5) | 1 | 57,152 | 57,153 | 5.72 | 5.72 | 100.0 | inf |
| (1,3,4,5,7) | 1 | 48,193 | 48,194 | 4.82 | 4.82 | 100.0 | inf |
| (2,4,5) | 1 | 12,705 | 12,705 | 1.27 | 1.27 | 100.0 | inf |
| (2,3,4,5,6) | 1 | 8,852 | 8,852 | 0.89 | 0.89 | 100.0 | inf |
| (3,4) | 1 | -64,752 | -64,753 | -6.48 | -6.48 | 0.0 | 0 |
| (3,5) | 1 | -76,794 | -76,795 | -7.68 | -7.68 | 0.0 | 0 |
| (1,2,4,5) | 5 | -94,100 | -18,820 | -1.88 | -4.21 | 40.0 | 1.12 |
| (3,4,6) | 1 | -98,305 | -98,306 | -9.83 | -9.83 | 0.0 | 0 |
| (1,2,3) | 2 | -113,217 | -56,609 | -5.66 | -5.66 | 50.0 | 0.01 |
| (1,2,3,4,7) | 1 | -179,586 | -179,587 | -17.96 | -17.96 | 0.0 | 0 |
| (1,4) | 5 | -338,444 | -67,689 | -6.77 | -4.74 | 0.0 | 0 |
| (1,2,3,4) | 16 | -650,334 | -40,646 | -4.06 | -4.13 | 31.2 | 0.81 |

(Two more events have no matching attention record and no clause combination, so they are not in the table.)

### Clause 6 "with vs without": independent two-sample tests

All 2,340 trades are split into two independent groups, with and without clause 6 (not paired): 280 trades with clause 6 average 5.63% and 2,060 without average 3.78%, a difference of +1.85 pp. Welch t-test p=0.028 and Mann-Whitney U p=0.0096: **both tests are significant** — clause 6 is a statistically defensible return enhancer. For comparison, clause 2 (225 trades at 5.56% vs 3.84% without, a difference of +1.72 pp) has Welch p=0.103 and Mann-Whitney p=0.135: **neither is significant**. The two clauses have similar point estimates, but only clause 6 survives the tests.

### First-clause direction split: up triggers vs down triggers (the strongest finding so far)

Clause 1 is "abnormal cumulative price change", and its direction can be read cleanly from the attention-stock raw_info text — every clause-1 attention record explicitly says "gain" (漲幅) or "decline" (跌幅) (thousands of records each on TWSE/TPEx, with 0 containing both and 0 containing neither). After joining to disposition events with clause 1, the 2,052 events with a clear direction split **up:down ≈ 1,873:179 (about 91%:9%)**. Results under the current baseline (day 2, open, no stop):

| Group | Trades | Total P&L (NT$) | Mean P&L (NT$) | Mean % | Median % | Win rate % | P/L ratio |
|---|---|---|---|---|---|---|---|
| Up trigger | 1,865 | 64,514,978 | 34,592 | 3.46 | 2.02 | 56.0 | 1.37 |
| **Down trigger** | 178 | 16,410,942 | **92,196** | **9.22** | **7.98** | **71.9** | 1.69 |

**Down triggers (stocks disposed after a crash, buying the rebound) average 9.22%, with a median of 7.98% and a 71.9% win rate, about 2.7 times better than up triggers across the board**, and the median is high too (not driven by the right tail).

**Downside check (worst 20 down-trigger trades):** the worst single trade is −35.95% (杏國, in the 2020 biotech crash), but only the first 4 exceed −29%, and the 20th is already −8%; there are no −100% data errors or wipe-outs. The downside is similar in size to the worst cases of the overall strategy, while this group's mean return is more than double — **the high return is not bought by taking more tail risk**.

**Diversification check (extra care for down triggers, with only 178 trades):**

- The 178 trades come from **127 different companies** (not a few repeated names): 94 appear once (74%) and only 33 appear twice or more; the only extreme case is 3228 (金麗科) with 9 appearances.
- Removing the three most frequent names (金麗科 / 杏國 / 得利影, 15 trades) leaves 163 trades whose mean **rises to 10.81%** (median 9.15%) — these three are regulars of the worst list and contribute negatively, so the 9.22% does not depend on any single name.
- The most conservative version, "one event per stock" (127 stocks), still averages **8.97%** (median 7.25%).

> **This is the finding with the most credible sample and the clearest effect so far:** the signal is explicit (direction can be read from the text 100% of the time, no look-ahead), the effect is large (down triggers return about 2.7 times up triggers), and it passes the diversification and downside checks. **It is worth considering for the actual order logic later** (for example trading only, or adding size on, down triggers). It is only recorded here and has not changed BASELINE_CONFIG — 178 down-trigger trades is still small, and stability across years and markets should be checked before adopting it.

### Direction splits for other clauses: excluded after checking

According to the official rules, clauses 1–5 and 7 are in theory all based on percentage changes in the closing price and may all have a direction. But **after reading the attention-stock raw_info text directly, only clause 1 yields a meaningful down side**. Clause by clause:

- **Clause 2 (change from start to end of period):** the text does say "gain/decline" and is identifiable, but **in the actual data it triggers only on the up side, 100% of the time** — all 2,761 TWSE and 2,728 TPEx records are gains, **0 declines**; all 226 of our events with clause 2 are also gains. **There is no down side to split.**
- **Clauses 3, 4, 5:** the actual criteria are **volume expansion / turnover / broker buy-sell ratio** (size or broker direction), **not price direction**, so there is no up/down (TPEx sometimes bundles the gain into the same clause text, but that is a compound condition, not the clause's basis). Clause 5 could be split by "broker buying vs selling", but that is not the same as price direction.
- **Clause 11 (price difference between the first and last day):** **the two exchanges word it differently** — TWSE expresses direction as "today's close is the **highest / lowest** of the last six days" (identifiable), while TPEx gives only the absolute difference (no direction). After tagging and joining to events, **the down side (lowest) has only 7 events** (85 on the up side), too few to compare. Few stocks put on attention for a new low in price difference ever reach disposition.

| Clause | Direction splittable? | Direction split of our events | Usable? |
|---|---|---|---|
| Clause 1 | Yes (gain / decline) | up 1,873 / down 179 | ✅ the only one |
| Clause 2 | Yes (gain / decline) | up 226 / down 0 | ❌ no down side |
| Clauses 3/4/5 | No (volume / turnover / broker) | — | ❌ not price direction |
| Clause 11 (TWSE) | Yes (highest / lowest) | up 85 / down 7 | ❌ down side too small |
| Clause 11 (TPEx) | No (pure price difference) | — | ❌ no direction |

**Conclusion: in practice, only clause 1 works for direction splits.** It is another example of why TWSE and TPEx must be handled separately (clause 11 can be split on TWSE but not on TPEx).

---

## Early long signal exploration: two consecutive days of clause 1

> # ⚠️ The conclusions of this section have been overturned; see "**Later correction: entry-price bug and disproof of the signal**" at the end of the section
>
> Every result below (win rate 72–74%, median 6.2–6.4%) rests on a wrong entry-price assumption, **has been disproved and must not be cited**. The content is kept as is as a research record, with the correction at the end of the section.

> **Status: exploratory and independent of the main strategy.** The code lives in job tmp (`liansan_long.py` / `liansan_long_net.py`), **not in the repository**, and does not touch `BASELINE_CONFIG` / `event_backtest.py`. The main strategy is "enter after the disposition announcement and hold about 9 days"; this signal is its **early-entry version** — entering during the escalation without waiting for the announcement, and holding one day. All numbers below are exploratory; reproducible code would need to be built before any formal use.

### Motivation and reconstructing the clause-1 threshold

Three **short** ideas (shorting expected dispositions, shorting on closing-auction judgment, shorting stocks that dodge disposition) started with a first step: check whether the clause-1 threshold can be reconstructed from daily closes. The exact official formula was found (TWSE rules on announcing or notifying attention-stock trading information and disposition, Article 4):

- **Condition A:** the cumulative closing-price change over the last 6 business days **exceeds 32%**.
- **Condition B:** the cumulative change **exceeds 25%** and the closing-price difference between the first and last of the 6 days is **at least NT$50**.
- Both also require a difference of **at least 20 percentage points** from both the **average of all securities** and the **average of the same industry**.

Validated on 2023 TWSE data (including the **four official exclusions**: adjusted prices, IPO periods without price limits, closes below NT$5, and P/E < 0 or ≥ 60 excluded from the industry comparison): **about 90% recall / 58% precision**. The residual error was diagnosed as a **simplification of the "all securities average" population** and a 1–2 pp boundary difference in cum6 (plus announcement-date offsets of ±1–2 days, which account for nearly 40% of misclassifications) — **not an error in the threshold or the formula**. The base date was confirmed as "today vs the close 6 trading days earlier".

### Hypothesis 1: "dodging disposition with closing-auction pricing" — negative result

1-minute bars were used to check 28 "near-miss" candidates (cum6 28–32%, not announced) for signs of someone pushing the price down before the close to avoid the threshold:

- **Share of volume in the last 30 minutes: 8.1% for candidates vs 7.9% for controls**, almost identical — none of the volume trace that manipulation should leave.
- Intraday highs above the threshold were **mostly in the morning** (spike at the open, slow drift lower all day), not pushed back near the close.

**No evidence of manipulation was found.** But with only 1-minute granularity (the order flow inside the closing auction is invisible) and a small sample (28 in one year), it cannot be fully ruled out.

### Hypothesis 2: shorting at the key price — negative (wrong direction)

Shorting at the key price and covering at the next day's close, 447 trades in 2023: **win rate 26.8%, mean −8.35%, total loss NT$37.33M**. Two consecutive days of clause 1 select **strong momentum stocks**; shorting them is catching a falling knife in reverse — touching the threshold does not mean turning back, it means the stock is still running.

### Core finding: the same candidates work as longs

Hypothesis 2 showed that two consecutive days of clause 1 select strong momentum stocks, so shorting fights the trend. Testing the same candidates as **longs** is where this line of research actually holds — the signal definition, sample scope, cost model and yearly results below are the full validation of the long version.

### Signal definition

For a stock put on attention under **clause 1** on 2 consecutive business days, go long when the price touches the **reconstructed official key price** intraday on day 3, and **exit at the close on day 4**. The key price differs by market, using each market's correct threshold formula (`base` = close 6 trading days before day 3):

- **TWSE:** `key = min(base×1.32, max(base×1.25, base+50))`
- **TPEx:** `key = min(base×1.30, max(base×1.23, base+40))`

The entry condition is a day-3 high `high ≥ key` (touchable intraday); return = (day-4 close − key) / key. No look-ahead: screening uses only attention-stock data and prices before that day.

### Sample scope: 4-digit common stocks only

**Only 4-digit common stocks are kept; 5–6-digit warrants and TDRs are excluded.** Warrants create **an illusion of outlier returns**: without the filter, the 2024 TWSE mean is lifted to **71.56%** by a single warrant spike of **+17,324%**, while the median is only 6.86%. Without warrants, the same year's mean falls back to **8.58%** (median 6.13%), the honest level. Yearly net results become smoother and the right-tail illusion disappears.

### Cost model

Identical to `BASELINE_CONFIG`: commission `0.001425 × 20% = 0.000285` (one way, charged on entry and exit), securities transaction tax `0.003` (charged once on exit), slippage `0.001` (entry price up, exit price down). Each trade loses about **0.61 pp** (mainly the 0.3% tax plus 0.2% two-way slippage; fees are only 0.057%). Before vs after costs: **win rate down about 2 pp, median down about 0.6 pp** — marginal trades near break-even turn negative, but the core edge survives.

### Yearly net results (after costs, 4-digit common stocks)

**TWSE (1,449 trades)**

| Year | Entries | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|
| 2020 | 361 | 72.0 | 11.21 | 9.14 | 40,472,082 |
| 2021 | 336 | 73.2 | 8.10 | 6.00 | 27,204,394 |
| 2022 | 146 | 74.0 | 7.56 | 5.21 | 11,039,650 |
| 2023 | 139 | 68.3 | 6.36 | 5.39 | 8,841,720 |
| 2024 | 292 | 74.0 | 8.58 | 6.13 | 25,040,831 |
| 2025 | 175 | 68.0 | 6.76 | 4.78 | 11,832,551 |
| **All** | 1,449 | 72.0 | 8.59 | **6.21** | 124,431,231 |

**TPEx (2,529 trades)**

| Year | Entries | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|
| 2020 | 555 | 72.4 | 10.29 | 6.51 | 57,107,661 |
| 2021 | 620 | 75.5 | 10.41 | 7.94 | 64,524,784 |
| 2022 | 191 | 72.3 | 7.54 | 5.28 | 14,398,242 |
| 2023 | 328 | 75.6 | 8.82 | 6.58 | 28,916,872 |
| 2024 | 462 | 75.1 | 8.74 | 6.35 | 40,359,978 |
| 2025 | 373 | 71.3 | 6.66 | 5.16 | 24,853,140 |
| **All** | 2,529 | 73.9 | 9.10 | **6.40** | 230,160,679 |

Win rates are stable at 68–76% each year in both markets (72–74% in the 2022 bear year), with medians of about 5–8%. TPEx has more entries because its threshold is lower (1.30/1.23+40), so the key price is lower and easier to touch intraday.

### Execution-risk checks

- **Key price near limit-up = 0%** (0 in all six years): the key price never sits near the limit-up price (previous close +10%), so it can be touched intraday without buying at a locked price.
- **Locked at limit-up all day** (day-3 high = low, impossible to buy): TWSE 6.8%, TPEx 6.8%.
- Executable subset after excluding locked days (net): **TWSE 1,350 trades, win rate 70.4%, median 5.23%**; **TPEx 2,356 trades, win rate 72.4%, median 5.46%**.

### Entered disposition vs did not (executable subset, net returns)

"Entered disposition" = the stock's period_start falls within [−5, +20] trading days around day 3.

| Market | Group | Trades | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|---|
| TWSE | Entered disposition (76%) | 1,031 | 76.4 | 8.10 | 6.63 | 83,481,157 |
| TWSE | Did not (24%) | 319 | 50.8 | 3.39 | 0.32 | 10,810,155 |
| TPEx | Entered disposition (77%) | 1,809 | 77.2 | 8.39 | 6.65 | 151,724,608 |
| TPEx | Did not (23%) | 547 | 56.5 | 3.78 | 1.25 | 20,686,866 |

### Core conclusion

This is essentially **an early-entry version of the main strategy**: enter on day 3 when the threshold is touched, without waiting for the disposition announcement — **about 2–4 days earlier, holding 1 day vs about 9 days for the main strategy**. About 76–77% of signal stocks really do become formal disposition events, so the two overlap heavily.

**The edge is concentrated in the "entered disposition" group** (net win rate 76–77% in both markets, median about 6.6%), the robust core. **The "did not" group is roughly break-even after costs** (TWSE net median only 0.32%, win rate below 51%), and its positive return relies on a few right-tail trades; but whether a trade will enter disposition cannot be known in advance, and the right tail sometimes contributes, so an extra filter is not recommended.

**Explicitly noted:** all of the above is exploratory; **formal use would require building reproducible code.**
This section does not affect or modify `BASELINE_CONFIG` / `event_backtest.py`.

### Later correction: entry-price bug and disproof of the signal

> Continuing from the section above. All of its numbers **have been overturned**; this section records the check and the correct conclusion. As with "Direction splits for other clauses: excluded after checking", **the old content is not deleted**; the correction is appended after it.

**Trigger:** while looking at the "entered disposition vs did not" table, the "entered disposition" group's net win rate of 76–77% and median of about 6.6% looked too good to be true, so the entry-price calculation was audited.

**The bug:** the entry condition was written as "day-3 high ≥ key price" (`high3 >= key`) and treated as **a fill at the key price**, **without checking whether the low was ≤ the key price**. A high above the key price does not mean the key price traded that day — if the stock gapped up and its low stayed above the key price all day, a limit buy at the key price would never fill. The correct fill condition is **`low ≤ key ≤ high`**.

**Scope:** of the 3,978 entries in the full sample, **2,671 (67.1%) have `low > key`**, i.e. two thirds of "entries" used a price that never traded that day. Another 272 (6.8%) were locked at limit-up all day (`high = low`) and could not be bought anyway.

**Why the "entered disposition" edge is an illusion:** the bug's distribution lines up exactly with the edge. The stronger the momentum of stocks that later enter disposition, the harder they gap up on day 3, and the higher the share of unfilled key prices:

| Market | `low > key` share, entered disposition | `low > key` share, did not |
|---|---|---|
| TWSE | **69.5%** | 46.7% |
| TPEx | **71.6%** | 43.5% |

The so-called "edge concentrated in the entered-disposition group" is actually "**pricing errors concentrated in that group**".

**Corrected results** (only the clean executable subset with `low ≤ key ≤ high`, excluding all-day limit locks):

| Market | Trades | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|
| TWSE | 484 | **40.9** | **−0.80** | **−0.97** | −3,853,418 |
| TPEx | 823 | **41.8** | **−1.04** | **−1.33** | −8,533,268 |

The edge also disappears after the split: TWSE entered-disposition 314 trades, win rate 47.8% / median −0.17% (was 6.63%), did-not 170 trades, 28.2% / −2.62% (was 0.32%); TPEx entered-disposition 514 trades, 47.3% / −0.44% (was 6.65%), did-not 309 trades, 32.7% / −2.56% (was 1.25%).

**A looser correction does not rescue it either:** filling at the day's low instead (`fill = max(key, low)`, i.e. admitting the key price cannot be bought and chasing at the best price of the day, which clearly favors the strategy) — the TWSE executable subset of 1,350 trades drops from 70.4% / 5.23% to **54.5% / 0.85%**, and TPEx 2,356 trades from 72.4% / 5.46% to **57.7% / 1.20%**, barely break-even. Moreover, "the day's low" is only known afterwards; such an order cannot be placed live.

**Conclusion: the signal does not hold.** `README_early_entry_signal.md` has been retitled "Early long signal exploration (disproved)" and fully rewritten; the 6.21% / 6.40% cited in the top-level `README.md` have been removed. The **20% fixed-stop variant** uses the same entry-price logic and is voided too, without recalculation (the underlying signal is disproved, so recalculating is meaningless); that section keeps only two structural observations unrelated to pricing (with a 1-day hold, the 20% stop triggers only 3 times; "two consecutive days of clause 1" has 0 down triggers, so the signal only captures strong breakouts).

**A sample-count mismatch cleared up along the way:** the original document's full-sample **3,980 vs 3,978**, and "TPEx up triggers 2,531 > TPEx total 2,529", differ by **2 trades of the same stock, 6103** (`d2` = 2020-06-12 and 2020-12-29), whose **closing prices are 0 in the data** (a data error). `liansan_long_net.py` filters `c2 <= 0` and drops them (3,978), while `variant_early_stop20.py` does not (3,980). **The correct number is 3,978.**

**The main strategy is unaffected:** `event_backtest.py` fills at real open/close prices, with no "did the limit order fill" assumption. This correction **did not touch** `BASELINE_CONFIG` or `event_backtest.py`.

**Lesson:** this is the third time in this research that "performance that looks valid came from a hole in the model's assumptions" (the first two were the logically impossible stop exit price and the overly optimistic slippage assumption). The common thread is that **the backtest allowed fills that cannot happen in reality**. Checklist: a limit-order fill must be confirmed to lie within the day's `[low, high]`; checking only one side is never enough; and when one subgroup's edge looks especially good, first check whether the bug's distribution is concentrated in the same group.

---

## 2026/08/03 – 2026/08/09

> The sections below (audit and fix of the three disposition groups) are research added this week.

## Audit and fix of the three disposition groups

### Audit background and scope

The three groups (first disposition / escalated 20-minute / independent 20-minute, produced by `assign_escalation_groups()`) already underpin several conclusions, and they were about to be used for further breakdowns (for example **splitting clause 6's effect by group**). Before stacking any new analysis on top, the grouping itself was audited for cleanliness — if the grouping is contaminated, every conclusion built on it breaks too.

The audit is limited to three questions and is **audit only, no new analysis**:

1. **Mutual exclusivity and coverage** — does each event fall into exactly one group, and do the three groups sum to the total number of events?
2. **Accuracy of the 5-minute / 20-minute classification** — is `disposition_order` reliable? TWSE relies on the short codes in `measure` (`第一次處置` / `第二次處置`, first / second disposition), while TPEx infers the order from the matching minutes in long text (5 minutes = first, 20 minutes = second or later). Does either path misclassify?
3. **Any remaining look-ahead bias** — it was fixed once before (changing "pure 5-minute" to "first disposition (all)"). Confirm that events now grouped as "first disposition" use no information known only after the announcement, and that the split between groups 2 and 3 needs only historical information.

### Parts that passed

**(1) Mutual exclusivity and coverage — passed.** Importing `assign_escalation_groups()` directly and running it on the real data, the three groups before the fix were 1,592 / 251 / 507, **summing to 2,350, the total number of events**, with no gaps, no duplicates and 0 events outside the three groups. Overlap is also structurally impossible — `_grp()` returns a single value via if/else. The DataFrame index is unique and `(stock_id, period_start)` has **0 duplicates**, so the merge on those two columns in `three_group_performance()` cannot inflate the sample. `disposition_order` has only two values, "first" 1,592 / "second or later" 758, with no "unknown" left.

**(2) 5-minute / 20-minute classification — passed, no misclassification found.** Cross-checked by market:

- **TWSE, 883 events:** `measure` has **exactly two unique values** — `第一次處置` (first) 652 and `第二次處置` (second) 231, with no third wording and no blanks. The short-code mapping is unambiguous.
- **TPEx, 1,467 events:** the cross-tab of matching minutes vs classification is **fully diagonal** — all 933 five-minute events are first, all 525 twenty-minute events are second or later, with 0 off-diagonal.
- **Reverse semantic check:** all **525/525** TPEx 20-minute events contain "a disposition was announced within the last 30 business days" in their `measure` text, fully consistent with "second or later".
- **Hunting misclassifications:** among TPEx 5-minute events, **10** match keywords such as "second / disposition previously announced / again"; reading each text confirmed **all were false hits** — they matched **bond names** like "the company's second domestic unsecured convertible bond (code xxxx2)", not the disposition order (cases: 1258 其祥-KY, 4979 華星光, 4168 醣聯, 3680 家登, 8027 鈦昇, 3691 碩禾, 6441 廣錠, 1593 祺驊). The classification is correct; no fix needed.
- **Random sample of 20** (fixed random seed), checking each `measure` text against `disposition_order`: **20/20 consistent** — the TWSE samples all use short codes and the TPEx samples' minutes all match the classification.
- Side finding (not a bug): **9 events have `market=tpex` but a short-code `measure`** (all after 2024-05, after a data-source format change). `parse_measure()` checks "short code first, then minutes", so these 9 are classified correctly through the short-code branch. But it means the description "TPEx always relies on minutes" is no longer fully accurate; keep this in mind if the function is changed later.

**(3) The split between groups 2 and 3 uses only historical information — passed.** Before the fix, for all 251 "escalated 20-minute" events, the earlier first disposition on which the classification rests **was announced strictly earlier (0 violations)**.

### Bug found: broken escalation chains

The classification loop in `assign_escalation_groups()` was `zip(idx[:-1], idx[1:])`, **comparing only adjacent events of the same stock**. So when a stock was disposed three or more times in a row, **the escalation chain broke at the third leg (and later)** — the third disposition still fell within the `[period_start, period_end]` of the original first disposition, but because its immediate predecessor was "second or later" it failed the "previous event is a first disposition" condition and was mislabeled "independent 20-minute".

Concrete cases (before the fix):

| Stock | Event sequence | Mislabeled third leg |
|---|---|---|
| 1467 南緯 | first 6/09–6/22 → 6/16 second → **6/19 second** | 6/19 lies within 6/09–6/22 but was labeled independent |
| 3661 世芯-KY | first 4/16–4/29 → 4/21 → **4/26** | same as above |
| 1325 恆大 | first 4/24–5/08 → 4/30 → **5/06, 5/21, 5/26** | 3 mislabels in one stock |

Quantified, the problem was larger than expected: of the 507 "independent 20-minute" events before the fix, **104 (20.5%)** had a `period_start` inside an earlier disposition period of the same stock (disposed again before the previous one ended), and **98 of them had a negative "days since the previous disposition ended"**. The group's name did not match its content, which would mislead later analysis.

### Two-stage fix

**Stage 1 (commit `bc25e34`):** the comparison was widened from "the immediately preceding event" to "**all** earlier first dispositions"; if any of their periods covers this event's `period_start`, it is classified as escalated.

- **25 events** moved from independent 20-minute to escalated 20-minute. The three groups became 1,592 / 276 / 482, still summing to 2,350.
- The transition matrix is clean: the only movement is independent → escalated, with no other flows, and the first-disposition group is untouched.
- **25/25 checked individually** really overlap an earlier first disposition announced earlier. List: 1325 恆大, 1467 南緯, 1734 杏輝, 2230 泰茂, 3202 樺晟, 3228 金麗科, 3294 英濟, 3321 同泰, 3581 博磊, 3661 世芯-KY, 3712 永崴投控, 4157 太景*-KY, 5321 美而快, 5386 青雲, 6419 京晨科, 6449 鈺邦, 6535 順藥, 6640 均華, 6727 亞泰金屬, 6861 睿生光電 (2 events), 6874 倍力, 8047 星雲, 8080 印鉐, 8087 華鎂鑫.

But after stage 1, **79 "independent 20-minute" events still overlapped earlier events**, and **all 79 overlapped a previous 20-minute disposition** (20-minute → 20-minute chains that no longer overlap the original first disposition), outside stage 1's definition. The group's median moved only slightly, from 9 to 10 days.

**Stage 2 (commit `8439219`):** the comparison was widened again to "**any** earlier disposition event" (first or 20-minute); any overlap means escalated 20-minute.

- Another **79 events** moved. The three groups became **1,592 / 355 / 403**, **still summing to 2,350**, mutually exclusive, with 0 unassigned.
- **79/79 checked individually** really overlap an earlier event, and **every overlap is with a 20-minute disposition** (79/79), exactly matching the stage-1 diagnosis. Representative cases: 3086 華義 (4), 3026 禾伸堂 (3), 1781 合世 (3), 2492 華新科 (2), 3163 波若威 (2), 1325 恆大 5/25, 1466 聚隆, 2489 瑞軒, 3081 聯亞, 3122 笙泉, 3167 大量.

The two stages together moved **104 events** from independent to escalated 20-minute, **exactly matching** the 104 broad-overlap cases quantified in the audit.

The classification always requires the earlier event's announcement date `date` to be strictly earlier than this one's, **using only historical information and introducing no look-ahead**; re-verified after the fix, 0 of the 355 escalated events lack an "earlier and overlapping" event.

### Effect: the two groups' value ranges go from overlapping to fully disjoint

Using "days since the previous disposition ended" (this event's `period_start` − the latest `period_end` of the same stock's earlier events) to measure how well the two groups separate:

| Stage | Escalated 20-minute | Independent 20-minute |
|---|---|---|
| Before fix | min −17, median −8, max 0 | min **−19**, median 9, max 703 (**98 negative**) |
| After stage 1 | min −17, median −8, max 0 | min **−19**, median 10, max 703 (**73 negative**) |
| After stage 2 | min −19, median **−8**, max **0** | min **+1**, median **11**, max 703 (**0 negative**) |

**The key is not the median (9 → 11, a small move) but that the ranges are now fully disjoint:** the escalated group is entirely ≤ 0 days (disposed again before the previous disposition ended), and the independent group is entirely ≥ 1 day. Before the fix the two groups formed a **continuous spectrum** in "distance from the previous disposition"; now they are a **clean split**.

The median moved only 2 days because the 104 removed events sat at the tail of the distribution, about 20% of the original independent group, so removing the tail has limited effect on the median. The bucket distribution confirms it: the `<0` and `=0` buckets drop to zero, while the five positive buckets — `1-7 days` 76, `8-14 days` 196, `15-30 days` 115, `31-90 days` 10, `>90 days` 4 — **are completely unchanged**.

Only now does independent 20-minute truly have zero overlap: **after the fix the group has 0 overlaps with earlier events** (verified individually).

### Two of my own mistakes found and corrected during the process

**(a) Using the day-5 entry convention by mistake, and wrongly concluding that "14.5% of first dispositions were known to escalate at entry".** In the first version of the audit report, I counted the share of first dispositions later escalated by an overlapping 20-minute event as 251 / 1,592 = **15.8%** (this number is correct and unchanged), and went on to claim that **231 of them (14.5%) had escalation announcements before the entry day**, so that "the first-disposition group includes 14.5% of samples known to escalate at order time".

**That conclusion was wrong.** The entry day was derived from the README text "baseline enters on day 5", but `BASELINE_CONFIG["entry_day_index"]` is actually **2** (and the `cal[p+5]` I used actually corresponds to the 6th trading day, one more off-by-one). Recalculated with the real day-2 entry: **0 of the 251 escalations were announced before the entry day** — **not a single** first-disposition trade is known to escalate at order time, and the grouping has **no remaining look-ahead at all**. (For comparison: 225 with a day-5 entry, 231 with day 6. The 15.8% after-the-fact escalation rate itself is unchanged.)

**(b) The README's original three-group table was itself outdated.** While re-running `three_group_performance()` during the fix, the old README numbers (first disposition 1,583 / 58.7% / 3.25% / 2.29%) turned out to correspond to **day-5 entry** — the first-disposition group's n=1,583 and mean=3.25% at day 5 match exactly — while `BASELINE_CONFIG` had long since changed to day 2. **This was not caused by this fix**; the README was not updated when the entry day changed from 5 to 2. It has now been corrected to the current day-2 convention.

These two points are recorded so later readers know that **the changes in the table mix two sources** — the outdated day 5 → 2 correction (the largest effect, affecting only the README presentation) and this grouping fix (affecting groups 2 and 3). The before/after table in the next section is **on the day-2 convention on both sides** and reflects only the grouping fix.

### Performance before vs after (day-2 entry, open price, no stop)

| Group | Trades | Win rate % | Mean % | Median % |
|---|---|---|---|---|
| First disposition (before fix) | 1,585 | 55.7 | 3.50 | 1.78 |
| First disposition (stage 1) | 1,585 | 55.7 | 3.50 | 1.78 |
| First disposition (stage 2) | 1,585 | 55.7 | 3.50 | 1.78 |
| Escalated 20-minute (before fix) | 250 | 62.4 | 5.43 | 4.91 |
| Escalated 20-minute (stage 1) | 275 | 61.8 | 5.26 | 4.60 |
| **Escalated 20-minute (stage 2)** | **354** | **61.0** | **5.19** | **4.15** |
| Independent 20-minute (before fix) | 505 | 63.8 | 4.87 | 4.35 |
| Independent 20-minute (stage 1) | 480 | 64.2 | 4.94 | 4.55 |
| **Independent 20-minute (stage 2)** | **401** | **65.3** | **4.94** | **4.92** |

(The trade counts are slightly below the group counts 1,592 / 355 / 403 because some events were suspended or had no daily bar on the entry day and were skipped by the backtest. The first-disposition group is identical in all three stages because the fix only moves events between groups 2 and 3.)

**The changes are small and within noise.** The 104 moved events performed slightly below the escalated group's original level, diluting its mean from 5.43% to 5.19% and its median from 4.91% to 4.15%; at the same time, removing a weaker batch from the independent group raised its win rate from 63.8% to 65.3% and its median from 4.35% to 4.92% (mean unchanged at 4.94%).

**The gap between the two groups' means (5.19% vs 4.94%, 0.25 pp) is well within the standard errors** — se ≈ 1.08 for the escalated group and ≈ 0.80 for the independent group. **The core conclusion is unchanged:** escalated 20-minute and independent 20-minute are **both clearly better than first disposition** (3.50%), and **close to each other and indistinguishable**. This still supports the original reading — "whether the stock reaches a second-or-later disposition" is the key signal; whether it escalates from the previous one or happens independently later makes no identifiable difference.

Best entry day per group (scanning days 1–11, no stop, open entry): first disposition day 2 (3.50%, days 2–4 nearly flat), escalated 20-minute day 2 (5.19%), independent 20-minute day 3 (5.19%). `charts/entry_return_by_day_esc20.png` and `charts/entry_return_by_day_indep20.png` were re-run and updated (`entry_return_by_day_first.png` did not change because the first-disposition sample did not move), and the README's three-group table and captions were synced.

### Explicitly noted: scope of changes

**This change fixes only the classification function `assign_escalation_groups()`** (plus its docstring and the comments on the two group constants). Every parameter in `BASELINE_CONFIG` (entry day, entry-price mode, stop settings, slippage and costs) and the core backtest logic in `event_backtest.py` (`simulate_trade()` / `build_trade_level()` / `run_baseline()`) **were not touched at all**. The change in results comes purely from which group events are assigned to, not from any change in backtest behavior.

---

## Known limitations

The limitations below are **not yet resolved** and affect how far the conclusions can be trusted:

- **Trading frictions such as slippage and full prepayment are modeled with simplified assumptions**, not precise estimates of market microstructure. During disposition, trading happens in batch auctions every 5 or 20 minutes, where orders from the whole interval are matched together, so the fill price can be far from the price seen when the order is placed. **This is the weakest assumption in the whole study.**

- **Full prepayment is not modeled.** During disposition, brokers collect the full purchase amount in advance; margin is not allowed and capital efficiency is 1:1. It does not affect per-trade returns, but it severely limits how many positions can be held at once at the portfolio level, so `total P&L` (the sum of NT$1M invested independently per trade) cannot be read directly as an achievable total return.

- **About 1,120 TWSE events cannot be confirmed as using the standard trading method.** Their `measure` field has only two values, `第一次處置` / `第二次處置` (first / second disposition), with no specification information. A keyword scan (`變更交易方法` changed trading method / `分盤` split session / `集合競價` call auction) finds 0 hits — but only because the field holds no information to search. The TWSE part of the final dataset **may therefore still include stocks with non-standard trading methods**, so its scope is not really consistent with the TPEx side. Fixing this requires a separate changed-trading-method dataset.

- **Up to 75 events of stocks that moved from the emerging board to TWSE/TPEx are still wrongly excluded.** L1 uses a single row of `TaiwanStockInfo` to determine the market, but 156 stocks change `type` over time (80 emerging→tpex, 66 emerging→twse), so dispositions that happened after the move are filtered out as emerging-board stocks. The problem has been located but not fixed: the `date` in `TaiwanStockInfo` is the record-creation date rather than an effective date, so a direct as-of join would wrongly delete 94% of the data; a separate source of historical market type is needed.

---

## Conclusions and next steps

**The current backtest results do not support live trading.** The strategy has an edge under optimistic assumptions, but under reasonably conservative slippage assumptions the edge disappears. Twice during the research, "seemingly valid" performance turned out to come from holes in the model's assumptions — first the logically impossible stop exit price (inflating returns by 1.92 pp), second an overly optimistic slippage assumption — a reminder that **until the assumptions are confirmed, any parameter optimization is fitting noise**.

**The next step should be estimating the real slippage of disposition-stock batch matching**, not further tuning of entry and exit parameters. A feasible approach: use FinMind's price-volume distribution or tick data to estimate the actual spread and impact cost of 5/20-minute batch matching during disposition. Until then, every row of every table above is only a function of the assumptions.

Other to-dos, in priority order:

1. Add the changed-trading-method dataset to close the gap of 1,120 TWSE events whose specification cannot be verified
2. Find a historical market-type source to fix the up to 75 wrongly excluded board-transfer events
3. Model the effect of full prepayment on portfolio-level capital efficiency
4. Build a full daily equity curve to compute a credible Sharpe ratio and maximum drawdown
5. Check fill feasibility for stocks locked at limit-up (only 1.1% of entry days are locked at limit-up, with a measured effect of only 0.04 pp on results, but in live trading these are exactly the hardest stocks to buy)

---

## Project closure

This project is now **closed and will not be developed further under the old rules**.

### Reason for closure: the new disposition rules took effect on 8/10

The whole basis of this research — the TWSE / TPEx rules on announcing or notifying attention-stock trading information and disposition — **changed with the new rules effective August 10**. The three known changes below remove the core premises of this research:

**(1) Shorter disposition period: 10/12 trading days → 5 trading days for all**

Whether first or second-or-later, the disposition period is cut to **5 trading days**; the old rule "extended to 12 trading days for second-or-later dispositions with heavy day trading" is adjusted too.

The whole backtest framework is built on **10/12-trading-day disposition periods** — the `STANDARD_TRADING_DAYS = (10, 12)` filter of the `clean` dataset, the entry-day scan over days 1–11, and the baseline "enter at the day-2 open, hold to the `period_end` close for about 9 days" are all tied to the old period length. With only 5 days under the new rules, the holding period is halved, and **the entry-day scan results cannot be carried over**.

**(2) Unified matching frequency: 5/20 minutes → about 2 minutes for all**

The old distinction "first dispositions match about every 5 minutes, second-or-later about every 20 minutes" is **abolished**; the new rules match **about every 2 minutes** for all.

This change does the most damage: **the core "three disposition groups" analysis loses its basis**. The grouping first disposition / escalated 20-minute / independent 20-minute is essentially a proxy for "5-minute vs 20-minute matching frequency" — on TPEx, `disposition_order` is inferred precisely from the matching minutes in the `measure` text (5 → first, 20 → second or later). With no 5/20-minute difference under the new rules, **this grouping simply does not exist**, and every group-based performance comparison, clause-6 breakdown and escalation-chain analysis in this document loses its subject.

Incidentally, 2-minute matching is **much more frequent** than the old 5/20 minutes, so liquidity and the price-impact structure of batch matching will change — this research's "weakest assumption" (0.1% slippage) would have to be fully re-estimated under the new rules, not reused.

**(3) Adjusted price-difference thresholds for high-priced stocks (related to clause 11)**

For closes above **NT$1,000**, the 6-business-day price-difference threshold becomes **NT$300 or more**; above **NT$2,000**, the threshold rises by another **NT$150** for each additional NT$1,000.

The reconstructed clause-1 key-price formula contains an absolute price-difference term (TWSE `base+50`, TPEx `base+40`), and since the thresholds for high-priced stocks have changed, **the reconstructed key-price formula is no longer accurate for high-priced stocks**. The whole early long signal exploration rests on this reconstructed formula (that signal was also disproved separately because of the entry-price bug).

> **This section records only the three confirmed changes above.** Whether the new rules also changed thresholds for other clauses has not been verified, so no old-vs-new comparison of the 14 clauses is given, and none is guessed.

### Research content invalidated as a result

The content below **no longer applies to live trading decisions** and is kept only as a historical record:

- **All analysis tied to 10/12-trading-day disposition periods:** the baseline settings and results, the day 1–11 entry scan, stop variants, slippage sensitivity, and all holding-period numbers.
- **All analysis based on 5/20-minute matching groups:** the three-group results (first disposition / escalated 20-minute / independent 20-minute) and their performance, each group's entry-day curve, the clause-6 effect by group, and all escalation-chain and overlap conclusions. **This grouping does not exist under the new rules.**
- **Threshold and key-price formulas:** the clause-1 key price (`min(base×1.32, max(base×1.25, base+50))` etc., different for TWSE and TPEx), the high-priced-stock price-difference threshold, and every signal reconstructed from them.
- **Specific clause statistics:** clause combinations, single-clause marginal results, the clause-6 "with vs without" tests, and the clause 1–8 × three-group distribution statistics.
- **All statistics of the early long signal exploration** (that signal was also disproved separately because of the entry-price bug).

Using the conclusions of this document to place orders would be wrong — not because the methods are flawed, but because they describe **a regulatory environment that no longer exists**. This document is now a historical research record.

### What is kept: the methodology

The specific numbers are invalid, but **the research process and methodology still have reference value**, so they are kept in full. A future study under the new rules can reuse the same framework directly:

**Data layer**
- The layer-by-layer cleaning pipeline (L0–L6) and the habit of recording counts at each funnel step
- Handling of phantom trading days in the calendar, and the negative-index look-ahead trap
- The as-of join problem caused by market type in `TaiwanStockInfo` changing over time (located, not solved)
- The attention-stock history download pipeline (dated endpoints on the TWSE/TPEx websites, multi-hot clause encoding, rate-limit back-off and retry)

**Backtest layer**
- The event-backtest design: expanding events × entry days in two dimensions, day-by-day simulation within the disposition period, and separate handling of stop triggers and fill prices
- A consistent cost model (commission / tax / slippage from one set of parameters)
- The "no look-ahead" discipline: any grouping or label must use only information known at the time of the event

**Statistics layer**
- Two-sample tests (Welch t-test and Mann-Whitney U side by side) with standard errors shown
- The habit of re-testing within groups to rule out composition effects (Simpson's paradox) — this is how the clause-6 work found that "the significance actually came from group composition"
- Explicitly marking small samples as uninterpretable instead of drawing conclusions anyway

**Analysis techniques** (clause thresholds will change, but these cuts apply directly to the new clauses)
- **Direction splits of a clause:** splitting one clause into "up trigger vs down trigger" and comparing results — the clause-1 direction split is one of the strongest findings of this research, while clauses 2 and 11 were excluded after checking because the direction could not be identified or the samples were too lopsided. The procedure "first confirm the direction is identifiable, then split, then check both sides' sample sizes" does not depend on the rules.
- **Single clause vs combinations:** distinguishing "companion enhancers" from "signals that work alone" — clause 6 on its own (3.37%) is clearly weaker than in combinations with other clauses; this cut applies equally under the new rules.
- **Using attention-stock trigger records as the population and comparing against disposition periods:** when checking "whether a clause is triggered during the restricted trading period", use all attention triggers as the population and compute a baseline first (11.11% in this study), then look at each clause's multiple of the baseline, instead of comparing an absolute share against 0.
- **Reconstructing clauses within a look-back window** (no look-ahead), and alertness to distribution artifacts caused by "mechanical labels" (under the old rules, "three consecutive days" mapping directly to clause 1 is one example).

**Verification discipline (the most valuable part)**

Four times during this research, "seemingly valid" performance turned out to come from holes in the model's assumptions or the program logic:

1. **The logically impossible stop exit price** — inflated returns by 1.92 pp
2. **An overly optimistic slippage assumption** — the edge disappears under conservative assumptions
3. **The entry-price bug in the early entry signal** — checking only `high ≥ key` and not `low ≤ key` meant 67% of fills could not happen in reality; after the fix, the "72–74% win rate" flipped to negative returns and the signal was disproved
4. **The broken escalation chain in the disposition grouping** — adjacent-only comparison misgrouped 104 events

Checklist to take away:

- **When results look unreasonably good, suspect your own code before writing them into the conclusions.**
- A limit-order fill must be confirmed to lie within the day's `[low, high]`; checking only one side is never enough.
- When one subgroup's edge looks especially good, **first check whether the bug's distribution is concentrated in the same group**.
- Audit a grouping or label definition for mutual exclusivity and coverage before using it downstream.
- Mechanical labels (such as "three consecutive days" mapping directly to clause 1) create distribution artifacts; rule them out before interpreting.
- **Record your own mistakes honestly**, including small ones such as using the wrong convention or citing outdated numbers — the many "later correction" and "excluded after checking" sections in this document exist for this purpose.

### Final state

- `BASELINE_CONFIG` and the core backtest logic in `event_backtest.py` remain as they were at closure and were not changed because of it.
- All known limitations (see "Known limitations") remain as they are, unresolved, and are kept as a record.
- The to-dos listed in "Conclusions and next steps" **will not be carried out** — they were to-dos under the old rules.
