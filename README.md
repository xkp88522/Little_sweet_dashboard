# 小可仔甜 — 甜點販售與成本利潤分析工作區

本專案為行政助理作業環境（`P:\嘉均\小可仔甜`），用於協助核算甜點販售金額、食材成本、利潤計算、定價估算與配方製程優化。

## 目錄結構

- `.venv/`：Python 3.15 虛擬環境
- `01_原始銷售資料/`：各通路原始匯出報表與訂單紀錄
  - `UberEats/`：Uber Eats 訂單 `.docx`、銷售 Excel 與對帳單壓縮檔（`statements.zip`）
  - `Foodpanda/`：Foodpanda 匯出銷售紀錄（`foodpanda.csv`）
  - `日銷售紀錄/`：門市／每日銷售紀錄（`日銷售.xlsx`）
- `02_基礎成本與配方資料/`：食材單價、配方表、平台費率設定檔（CSV / JSON）
  - `ingredients.csv`：食材採購規格、單價與損耗率
  - `recipes.csv`：各品項配方用量、批次產出份數與包材/人工成本
  - `platform_fees.json`：Uber Eats 抽成與目標毛利率設定
- `03_分析與試算腳本/`：自動化計算與分析腳本
  - `parse_orders.py`：解析 Uber Eats 訂單 `.docx` 並產出銷售統計與 Excel 報表
  - `cost_calculator.py`：計算食材單位成本、單品成本、平台實拿金額與建議售價
  - `recipe_optimizer.py`：利用線性規劃 (`scipy.optimize.linprog`) 進行產能與利潤組合最佳化
- `04_分析報表輸出/`：輸出的 Excel 報表與分析結果

## 常用指令（於 `P:\嘉均\小可仔甜` 目錄下執行）

```powershell
# 解析 Uber Eats 訂單 Word 檔並產出報表
.\.venv\Scripts\python.exe .\03_分析與試算腳本\parse_orders.py

# 執行食材成本與定價估算
.\.venv\Scripts\python.exe .\03_分析與試算腳本\cost_calculator.py

# 執行配方與產能利潤最佳化試算
.\.venv\Scripts\python.exe .\03_分析與試算腳本\recipe_optimizer.py
```
