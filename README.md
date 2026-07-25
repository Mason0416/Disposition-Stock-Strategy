# 處置股策略研究

以台灣證交所／櫃買中心的**注意股／處置股**公告為訊號的做多策略研究。
目前有兩個獨立策略：

| 策略 | 一句話 | 進場 → 出場 | 文件 |
|---|---|---|---|
| **主策略：處置股做多** | 處置公告後於處置期間進場、抱到出關 | 處置第 2 天開盤 → `period_end` 收盤（約 9 天） | [README_main_strategy.md](README_main_strategy.md) |
| **早期進場訊號：連兩天第一款** | 不等處置公告，在升級途中提早進場的短線動能版 | 第 3 天摸關鍵價 → 第 4 天收盤（1 天） | [README_early_entry_signal.md](README_early_entry_signal.md) |

- **主策略**是正式研究主體：無停損、第 2 天開盤進場，整體平均約 4%（0.1% 滑價
  假設下）。另附「20% 固定停損 × 市場 × 第一款方向」補充變體。
- **早期進場訊號**是與主策略高度重疊的探索性訊號（約 76~77% 的候選最終真的
  進處置），限 4 碼普通股、已扣成本，TWSE 中位數 6.21%／TPEx 6.40%。同樣附
  20% 固定停損 × 市場 × 方向的變體。

> **共同警語：** 兩策略的報酬都建立在 0.1% 滑價假設上，尚未經市場微結構資料
> 驗證；處置股為批次集合競價，實際滑價可能顯著較高。**目前皆不足以支持實盤。**

---

## 文件導覽

- **[README_main_strategy.md](README_main_strategy.md)** — 主策略：設定、績效摘要、
  處置分級三組、20% 停損變體、執行方式、檔案結構。
- **[README_early_entry_signal.md](README_early_entry_signal.md)** — 早期進場訊號：
  設定、分市場績效、有進處置拆解、20% 停損變體。
- **[RESEARCH.md](RESEARCH.md)** — 完整研究過程（逐週時間軸）、資料清理 pipeline、
  回測方法論演變、款號組合與第一款方向拆分、早期做多訊號探索、所有已知限制。

---

## 執行方式（主策略）

```bash
# .env 需設定 FINMIND_TOKEN（Sponsor 層級，處置股清單為付費資料集）
echo 'FINMIND_TOKEN=<your_token>' > .env

python verify_disposition_data.py    # 驗證原始資料格式
python clean_disposition_data.py     # 產出 disposition_events_clean.csv
python event_backtest.py             # 回測、baseline、滑價敏感度
python make_charts.py                # 產出圖表
```

早期進場訊號與兩支 20% 停損變體目前為探索性分析，程式碼在 job tmp、未進 repo。

> `portfolio_backtest.py` / `signals.py` / `strategy.py` / `backtest.py` /
> `main.py` 屬於既有的**當沖回測引擎**，與本研究無關，全程未修改。
