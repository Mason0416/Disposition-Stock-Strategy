# Early long signal exploration (disproved)

> # ⚠️ Conclusion: this signal does not hold and is not a usable strategy
>
> The idea of using **two consecutive days of attention-stock clause 1** as the signal and going long when the key price is touched on day 3 **turned out, after checking, to rest on a wrong entry-price assumption**: the original analysis only checked "day-3 high ≥ key price" and treated that as a fill at the key price, **without checking that the low ≤ key price**. In fact, in **67.1%** of entries the key price **never traded that day** (the low stayed above the key price all day), so a limit order could not have filled at that price — those trades used a price that did not exist that day.
>
> After correcting to prices that could really fill, **the clean executable subset has negative returns**: **TWSE win rate 40.9%, median −0.97%; TPEx win rate 41.8%, median −1.33%**. The "72–74% win rate, 6.2–6.4% median" seen before was an artifact of this bug.
>
> This document keeps the original analysis and the debugging process **as a research record**; it is no longer a strategy document. The main strategy ([long disposition stocks](README_main_strategy.md)) **is not affected** — it fills at real open/close prices and has no limit-order fill assumption.

---

## Original idea of the signal (for understanding what follows; not a usable strategy)

Use "attention-stock clause 1 triggered on 2 consecutive business days" as the signal, go long when the price touches the reconstructed official key price intraday on day 3, and exit at the close of the next day (day 4). Entry happens during the escalation, without waiting for the disposition announcement.

| Parameter | Value |
|---|---|
| Signal | Clause 1 triggered on 2 consecutive business days |
| Entry | Key price touched intraday on day 3 → **original rule `high ≥ key` (this is the bug)** |
| Exit | Day-4 close (1-day hold) |
| Key price (TWSE) | `min(base×1.32, max(base×1.25, base+50))`, `base` = close 6 trading days before day 3 |
| Key price (TPEx) | `min(base×1.30, max(base×1.23, base+40))` |
| Sample | 4-digit common stocks only (5–6-digit warrants / TDRs excluded) |
| Commission / tax / slippage | 0.001425×20% / 0.003 / 0.1% (same as `BASELINE_CONFIG`) |
| Capital | NT$1,000,000 per trade |

> The analysis code lives in job tmp (`liansan_long.py` / `liansan_long_net.py` / `variant_early_stop20.py` / `audit.py`), **not in the repository**, and **does not touch** `BASELINE_CONFIG` / `event_backtest.py`. The key price is an approximation reconstructed from daily closes.

---

## How it was disproved

### What the bug was

The entry condition treated "day-3 high ≥ key price" as a fill at the **key price**. But a high above the key price **does not mean the key price traded that day** — if the stock gapped up and its low stayed above the key price all day, a limit buy at the key price **would never fill**. The correct fill condition is **`low ≤ key ≤ high`** (the key price lies within the day's price range).

Missing the `low ≤ key` check is especially damaging for this signal, because the signal itself selects **strong breakout stocks that triggered clause 1 two days in a row**, and large gap-ups on day 3 are normal for them:

| | Trades | Share |
|---|---|---|
| All entries (4-digit common stocks) | 3,978 | 100% |
| Of which **`low > key` (key price never traded)** | **2,671** | **67.1%** |
| Of which locked at limit-up all day (`high = low`, impossible to buy anyway) | 272 | 6.8% |

**Two thirds of the "entries" are fills that could not have happened.**

### Why the "entered disposition" edge is an artifact

The original analysis's strongest selling point was "the edge is concentrated in the group that entered disposition" (net win rate 76–77%, median about 6.6%). But the bug's distribution **is concentrated in exactly the same group** — the stronger the momentum of stocks that later really entered disposition, the harder they gapped up on day 3, and the higher the share of unfilled key prices:

| Market | `low > key` share, entered disposition | `low > key` share, did not |
|---|---|---|
| TWSE | **69.5%** | 46.7% |
| TPEx | **71.6%** | 43.5% |

In other words, the "entered disposition" group's attractive returns exist **precisely because those stocks rose so hard that day that the key price could not be bought**, while the bug let the backtest fill at that unavailable lower price. The edge and the bug line up completely — this is not a signal disturbed by noise but **a number produced directly by a pricing error**.

### Corrected results

Keeping only the clean executable subset where **the key price really lies within the day's range** (`low ≤ key ≤ high`, and not locked all day):

| Market | Trades | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|
| TWSE | 484 | **40.9** | **−0.80** | **−0.97** | −3,853,418 |
| TPEx | 823 | **41.8** | **−1.04** | **−1.33** | −8,533,268 |

**Win rate below 50%, negative median, negative total P&L. The signal does not hold.**

The "entered disposition vs did not" split also collapses after the correction:

| Market | Group | Trades | Win rate % | Mean % | Median % | Original median % |
|---|---|---|---|---|---|---|
| TWSE | Entered disposition | 314 | 47.8 | 0.10 | −0.17 | ~~6.63~~ |
| TWSE | Did not | 170 | 28.2 | −2.45 | −2.62 | ~~0.32~~ |
| TPEx | Entered disposition | 514 | 47.3 | −0.22 | −0.44 | ~~6.65~~ |
| TPEx | Did not | 309 | 32.7 | −2.40 | −2.56 | ~~1.25~~ |

The "entered disposition" group, once treated as the "robust core", has a corrected median of −0.17% / −0.44% and a win rate below 48% — **the edge disappears entirely**.

### Even a loose correction cannot rescue it

Instead of dropping gap-up cases, assume a fill at the day's low (`fill = max(key, low)`), an assumption **clearly favorable to the strategy** — it admits the key price cannot be bought and chases at the best price of the day. Even then the result is barely break-even:

| Market | Executable subset n | Original win rate / median | After loose correction |
|---|---|---|---|
| TWSE | 1,350 | 70.4% / 5.23% | **54.5% / 0.85%** |
| TPEx | 2,356 | 72.4% / 5.46% | **57.7% / 1.20%** |

And this assumption is not executable either — "the day's low" is only known afterwards, so such an order cannot be placed live. The truly executable version is the clean subset in the previous section, which is negative.

### A sample-count mismatch cleared up along the way

The original document had two counts that did not match: the full sample **3,980 vs 3,978**, and "TPEx up triggers 2,531" larger than "TPEx total 2,529".

The cause: the **2 extra trades are both the same stock, 6103** (`d2` = 2020-06-12 and 2020-12-29), whose **closing prices are 0 in the data** (a data error). `liansan_long_net.py` filters `c2 <= 0` and drops them (3,978); `variant_early_stop20.py` has no such filter (3,980). **The correct number is 3,978**; the filtered version is right.

---

## Additional variant: 20% fixed stop — voided as well

> **It rests on the same bug, so its conclusions are invalid.** The variant uses the same `high ≥ key` entry rule, so all its results (TWSE up triggers 72.1% / 6.48%, TPEx up triggers 73.9% / 6.40%, etc.) carry the same pricing error as the main version. They are not accepted and not recalculated — the underlying signal is disproved, so recalculating is pointless.

The only things in that section that still hold are two **structural observations** unrelated to pricing, kept for reference:

- **A 20% fixed stop barely does anything on a 1-day hold:** it triggered only 3 times out of 3,978 trades. A 20% intraday drop on day 4 is very rare.
- **"Two consecutive days of clause 1" catches no down triggers:** 3,802 up triggers, **0 down triggers**, 178 with unclear direction. This is not missing data but the nature of the signal — it selects strong momentum breakouts. Clause-1 down triggers do exist in the population (2,958 records, 1,036 stocks in the full database), but they rarely build up to two consecutive days. Structurally this differs from the main strategy's "buy the rebound on down triggers" route.

---

## Voided original numbers (for reference only; do not cite)

The numbers below are from before the correction and **all rest on the wrong fill assumption**; they are listed only to show how large the bug's effect was:

| Market | Entries | Win rate % | Mean % | Median % | Total P&L (NT$) |
|---|---|---|---|---|---|
| ~~TWSE~~ | ~~1,449~~ | ~~72.0~~ | ~~8.59~~ | ~~6.21~~ | ~~124,431,231~~ |
| ~~TPEx~~ | ~~2,529~~ | ~~73.9~~ | ~~9.10~~ | ~~6.40~~ | ~~230,160,679~~ |

Compare the corrected clean subset: TWSE 40.9% / −0.97%, TPEx 41.8% / −1.33%. **The difference in median, about 7 pp, comes entirely from the pricing error.**

---

## Lessons

This is the third time in this research that "performance that looks valid actually came from a hole in the model's assumptions" — the first two were the logically impossible stop exit price (inflating returns by 1.92 pp) and the overly optimistic slippage assumption. The common thread this time: **the backtest allowed a fill that cannot happen in reality**.

Checklist to take away:

- **A limit-order fill must be checked to lie within the day's `[low, high]`**; checking only one side (`high ≥ key` or `low ≤ key`) is never enough.
- **When one subgroup's edge looks especially good, first check whether the bug's distribution is concentrated in the same group** — here the "entered disposition" group's edge lined up exactly with its gap-up share; that was a warning sign, not a pleasant surprise.
- The more a signal selects "strong breakouts", the more normal gaps become, and **the more costly the fill assumption**.

The full research context (reconstructing the clause-1 threshold, the "dodging disposition with closing-auction pricing" hypothesis, the key-price short hypothesis) is in **[RESEARCH.md](RESEARCH.md)**, section "Early long signal exploration: two consecutive days of clause 1" and the "Later correction" that follows it.
