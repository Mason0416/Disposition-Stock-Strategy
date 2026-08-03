# 處置股策略研究

以台灣證交所／櫃買中心的**注意股／處置股**公告為訊號的做多策略研究。
目前有兩個獨立策略：

目前有一個正式研究主體，以及一個**已證偽**的探索訊號：

| 項目 | 一句話 | 進場 → 出場 | 文件 |
|---|---|---|---|
| **主策略：處置股做多** | 處置公告後於處置期間進場、抱到出關 | 處置第 2 天開盤 → `period_end` 收盤（約 9 天） | [README_main_strategy.md](README_main_strategy.md) |
| **早期做多訊號（已證偽）** | 不等處置公告提早進場的構想，**查證後發現不成立** | — | [README_early_entry_signal.md](README_early_entry_signal.md) |

- **主策略**是正式研究主體：無停損、第 2 天開盤進場，整體平均約 4%（0.1% 滑價
  假設下）。另附「20% 固定停損 × 市場 × 第一款方向」補充變體。
- **早期做多訊號已證偽、不是可用策略。** 原分析的進場價格假設有誤（只檢查
  `high ≥ key`、漏檢查 `low ≤ key`，導致 67% 的進場用了當天根本沒成交過的價格）。
  修正為真實可成交價後，乾淨可執行子集為**負報酬**——TWSE 勝率 40.9%／中位數
  −0.97%，TPEx 勝率 41.8%／中位數 −1.33%。文件保留除錯過程作為研究記錄。

> **主策略警語：** 報酬建立在 0.1% 滑價假設上，尚未經市場微結構資料驗證；
> 處置股為批次集合競價，實際滑價可能顯著較高。**目前不足以支持實盤。**
> （主策略**不受上述 bug 影響**——它用真實開盤／收盤價成交，沒有限價單成交假設。）

---

## 文件導覽

- **[README_main_strategy.md](README_main_strategy.md)** — 主策略：設定、績效摘要、
  處置分級三組、20% 停損變體、執行方式、檔案結構。
- **[README_early_entry_signal.md](README_early_entry_signal.md)** — 早期做多訊號
  **（已證偽）**：bug 是什麼、為何「有進處置」的 edge 是假象、修正後的負報酬、
  已作廢的原始數字。
- **[RESEARCH.md](RESEARCH.md)** — 完整研究過程（逐週時間軸）、資料清理 pipeline、
  回測方法論演變、款號組合與第一款方向拆分、早期做多訊號探索與其證偽、
  所有已知限制。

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

早期做多訊號（已證偽）與其 20% 停損變體的分析碼在 job tmp、未進 repo。

> `portfolio_backtest.py` / `signals.py` / `strategy.py` / `backtest.py` /
> `main.py` 屬於既有的**當沖回測引擎**，與本研究無關，全程未修改。
