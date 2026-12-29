# Taiwan Disposition Stock Research

Research that uses TWSE / TPEx **attention-stock and disposition-stock** announcements as signals. ("Disposition" is a restriction the exchanges impose on stocks with abnormal trading: orders are matched in periodic batch auctions and buyers must prepay.) The repository holds one main strategy and one exploratory signal that was **disproved**:

| Item | In one sentence | Entry → exit | Document |
|---|---|---|---|
| **Main strategy: long disposition stocks** | Buy during the disposition period after the announcement and hold to release | Day-2 open → `period_end` close (about 9 days) | [README_main_strategy.md](README_main_strategy.md) |
| **Early long signal (disproved)** | An idea for entering before the disposition announcement; **shown not to hold after checking** | — | [README_early_entry_signal.md](README_early_entry_signal.md) |

- **Main strategy** is the core of the research: no stop-loss, entry at the day-2 open, mean return about 4% per trade under a 0.1% slippage assumption. A supplementary variant (20% fixed stop × market × direction of the first trigger clause) is included.
- **The early long signal is disproved and is not a usable strategy.** The original analysis assumed an entry price that was wrong (it checked only `high ≥ key` and not `low ≤ key`, so 67% of entries used prices that never traded that day). With truly tradable prices, the clean executable subset has **negative returns**: TWSE win rate 40.9% / median −0.97%, TPEx win rate 41.8% / median −1.33%. The document keeps the debugging process as a research record.

> **Main-strategy caveat:** returns rest on a 0.1% slippage assumption that has not been checked against market-microstructure data. Disposition stocks trade in batch auctions, so real slippage may be much higher. **The results do not yet support live trading.** (The main strategy is **not affected by the bug above**: it trades at real open and close prices and makes no limit-order fill assumption.)

> **Regime change:** the disposition rules changed on 2026-08-10 (disposition period cut to 5 trading days; batch auctions about every 2 minutes). The main strategy's results apply to the previous regime only; research under the new regime is ongoing.

---

## Documents

- **[README_main_strategy.md](README_main_strategy.md)** — main strategy: settings, results, three disposition groups, 20% stop variant, how to run, file layout.
- **[README_early_entry_signal.md](README_early_entry_signal.md)** — early long signal **(disproved)**: what the bug was, why the "entered disposition" edge was an artifact, the corrected negative returns, and the withdrawn original numbers (in Chinese).
- **[RESEARCH.md](RESEARCH.md)** — full research process (weekly timeline), data-cleaning pipeline, how the backtest methodology evolved, clause combinations and first-clause direction split, the early-signal exploration and its disproof, and all known limitations (in Chinese).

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

The analysis code for the early long signal (disproved) and its 20% stop variant lives in a temporary job folder and is not in the repository.

> `portfolio_backtest.py` / `signals.py` / `strategy.py` / `backtest.py` / `main.py` belong to an existing **day-trading backtest engine** unrelated to this research and were not modified.
