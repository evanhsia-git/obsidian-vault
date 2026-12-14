---
title: "全站漲跌幅期間統一與跨市場交易日補足——Phase 0 唯讀盤點報告"
summary: "MKLAB-STOCK 全站漲跌幅期間統一 Phase 0 唯讀盤點：三套計算系統、五種命名、兩種口徑，並列出 180D→126D 遷移清單與風險決策項。"
type: report
status: active
tags: [stock, data, finance]
created: 2026-12-09
updated: 2026-12-14
---

# MKLAB_STOCK_RETURN_PERIOD_UNIFICATION_PHASE0_AUDIT.md
# 全站漲跌幅期間統一與跨市場交易日補足——Phase 0 唯讀盤點報告

- 日期：2026-12-09（台灣時間）
- 盤點基準：main `4792d9ab9`（工作目錄乾淨，唯讀未動任何檔案）
- 盤點人：Hermes Agent（依 Ivan 指令，方案 C 最終整合版）

---

## 0. 執行摘要

全站漲跌幅計算目前存在 **三套並存系統、五種命名、兩種口徑**：

| 系統 | 檔案 | 口徑 | 產出 |
|---|---|---|---|
| 台股個股（技術指標鏈） | skills/data/compute_indicators.py | **交易日**（新欄 chg_5d/20d/60d/180d）＋**日曆天**（chg_1m/3m/6m/1y/2y/3y） | stocks.json |
| 產業聚合 | skills/data/compute_industry.py | **日曆天**（w1/m1/m3/m6/ytd/y1/y5） | industry.json |
| 美股管線 | skills/data/fetch_us_returns.py | **交易日**（chg_1m=21 session、chg_1y=252 session）＋chg_ytd | us/us-stocks.json、us-etfs.json |

另有第四處獨立計算：indices/etfs/macro 的 chg_20d（fetch_data.py `calc_chg_20d`，交易日，PR #67）。

**核心結論（PASS，可進入 Phase 1）**：
- 期間參數散落 3 檔 5 處，無單一來源——統一條件成熟。
- 交易日回溯補足機制**已在個股新欄實作**（calc_chg_td 以有效筆數計算），產業與 indices 尚未套用。
- 180D→126D 遷移範圍**小**（僅 3 檔引用），不可直接改名、必須重算——已列出完整遷移清單。
- 上游 K 線歷史深度足夠（kline 中位 329 筆、LOOKBACK 280），126D 需 127 筆——**現有資料即可支撐**，僅 54 檔新上市/新收錄標的不足。
- 發現 1 項 BLOCK 級設計決策（180D 語意）、2 項 WARN（indices chg_20d transient 資料洞、美股 chg_ytd 命名不一致）。

---

## 1. 專案目前實際計算架構

### 1.1 台股個股（compute_indicators.py → stocks.json）

**VERIFIED**（L191/L196/L32）：
```
CHG_PERIODS    = {"chg_1m": 30, "chg_3m": 91, "chg_6m": 182, "chg_1y": 365, "chg_2y": 730, "chg_3y": 1095}  # 日曆天
CHG_TD_PERIODS = {"chg_5d": 5, "chg_20d": 20, "chg_60d": 60, "chg_180d": 180}                                # 交易日（2026-12-09 PR #70 新增）
LOOKBACK_DAYS  = 280  # load_series 預設截斷（MA/RSI/MACD/KD 需求）
```
- 日曆天計算 `calc_chg(rows, days)`：基準=不晚於「最新日−days 個日曆天」的最近收盤。
- 交易日計算 `calc_chg_td(rows, n)`：**有效收盤序列**（過濾 None）的第 −(n+1) 筆為基準——**已實現「回溯補足」語意**（序列長度足即可，不看日曆天）。
- 指標來源取 `max(load_series(), load_kline_rows())` 較長者（L240-241）——K 線檔可長達上市以來（max 3,824 筆）。

### 1.2 產業聚合（compute_industry.py → industry.json）

**VERIFIED**（L21-17/L60/L65-70）：
```
ret_since(rows, days)   # 日曆天口徑：基準=不晚於「最新日−days」的最近收盤
w1=7, m1=30, m3=91, m6=182, y1=365（天）；ytd=當年首筆；y5=1825（L70 之外另有）
"chg": statistics.mean(chgs)  # 產業內成分股當日漲跌等權平均
```
- 母體：`security_type=="stock" and ind`（L42）——ETF/無產業不進入。
- **聚合=個股報酬先算再平均**（avg_of）——期間統一時「先各股後平均」的架構可保留。

### 1.3 美股（fetch_us_returns.py → us/us-*.json）

**VERIFIED**（L9-11/L58-63）：
```
chg_1m  : 最後收盤 ÷ 21 個交易日前收盤（MONTH_SESSIONS=21）
chg_1y  : 最後收盤 ÷ 252 個交易日前收盤（YEAR_SESSIONS=252）
chg_ytd : 最後收盤 ÷ 上一年度最後一個收盤
來源：yfinance period="2y"
```
- **命名與台股不同**：美股 `chg_ytd` vs 台股 `ytd`；美股 `chg_1m`（21 交易日）vs 台股 `chg_1m`（日曆 30 天）——**同名不同義**（WARN）。
- data_rules.py L909 已記載美股 chg（市價）與 chg_1y（收盤）口徑不一致的既有問題。

### 1.4 indices/etfs/macro（fetch_data.py `calc_chg_20d` → indices.json）

**VERIFIED**（L1246-1272/L1313）：PR #67 的正式函式——有效收盤（`c == c` 過濾 NaN）第 −21 筆基準；`history(period="3mo", interval="1d")`。

---

## 2. 所有漲跌幅欄位清單（實測 JSON）

**VERIFIED**（直接解析 data/*.json 全量）：

| JSON | 欄位（覆蓋率） |
|---|---|
| stocks.json（1,461 檔） | chg 1358｜chg_5d 1458｜chg_20d 1450｜chg_60d 1437｜**chg_180d 1378**｜chg_1y 1360｜ytd 1458｜chg_1m 1451｜chg_3m 1439｜chg_6m 1410｜chg_2y 95｜chg_3y 7 |
| industry.json（32 產業） | chg 32｜w1/m1/m3/m6/ytd/y1 32｜y5 **0**（無值——序列僅 ~1.4 年，5Y 註定長期 null） |
| indices.json | indices: chg_pct 16/21、**chg_20d 13/21**；etfs: chg_pct 17/19、chg_20d 15/19 |
| us-stocks.json（530） | chg 529｜chg_1m 527｜chg_1y 522 |
| us-etfs.json（120） | chg/chg_1m/chg_1y 全 120 |

**indices.json chg_20d 缺口明細**：^TWIIE/^TWIIF/^TPX/^HSCEI/^HSTECH（close=None＝來源整體失敗，非窗口問題）；000300.SS/399006（chg_pct=0.0 可疑）；**^N225（close/chg_pct 有值但 chg_20d=None）**。

### 2.1 ⚠️ WARN：日經 225 的 chg_20d=None 是 transient 資料洞，非口徑問題

**VERIFIED**（12-09 盤點當下用 quant venv yfinance 實抓）：
- `^N225 history(period="3mo")` = **60 筆有效收盤（0 NaN）**，重算 20D = **-3.09%**——完全可算。
- 班次時間軸：PR #67 merged 06:00Z → 班次 commit 07:06-07:13Z（**已用新 code**，commit 內 fetch_data.py 含 `period="3mo"`）。
- 結論：班次執行當下 yfinance 回傳序列存在**大量 None/NaN 洞**（僅末段少數筆有效→有效 <21→None），**現在已恢復**。下一班次大概率自癒；但這正是「回溯補足＋跨市場假期」需求的有效案例——回溯補足機制（Phase 2）能讓這類洞不再造成 null。

---

## 3. 期間參數定義位置彙總（遷移點）

**VERIFIED**（grep 全 repo）：

| 位置 | 內容 | 遷移動作 |
|---|---|---|
| compute_indicators.py L191 | CHG_PERIODS（日曆 6 欄） | 改 import 共用模組 |
| compute_indicators.py L196 | CHG_TD_PERIODS（交易日 4 欄） | 改 import＋180→126 重算 |
| compute_industry.py L65-70 | w1/m1/m3/m6/y1 days 硬編碼 | 改 import＋口徑切換交易日 |
| fetch_us_returns.py L56-60 | MONTH_SESSIONS=21/YEAR_SESSIONS=252 | 評估是否併入（美股名稱對齊） |
| fetch_data.py L1246 | calc_chg_20d（indices 用，內含 21 邏輯） | 改 import 共用 calc_chg_td |

---

## 4. 個股與產業口徑差異（統一前的對照）

**VERIFIED**：

| 顯示概念 | 產業（日曆天） | 個股新欄（交易日） | 差異 |
|---|---|---|---|
| 1週 vs 5D | 7 天 | 5 筆 | ≈相同（差 0-2 日曆天） |
| 1月 vs 20D | 30 天 | 20 筆 | 假日多時差 2-8 天 |
| 3月 vs 60D | 91 天 | 60 筆 | ≈差 2-3 交易日 |
| 6月 vs 180D | 182 天 | 180 筆 | **180 交易日≈9 個月，非半年** |
| YTD | 當年首筆 | 當年首筆 | 相同 |
| 1年 vs 1Y | 365 天 | 365 天 | 相同 |

---

## 5. 上游 K 線資料抓取機制

**VERIFIED**：
- **data/history/**：329 個每日全市場快照（2025-08-01 起，TWSE 官方 MI_INDEX 逐日班次累積）。
- **data/kline/**：1,458 檔，**中位 329 筆**（2025-08-01~12-08），最長 3,824 筆（上市以來回補檔）；54 檔 <127 筆（多為 A 類主動式 ETF——2025 下半年後上市，屬真實歷史不足非抓取缺陷）。
- **compute_indicators.load_series(LOOKBACK_DAYS=280)**：280 交易日 ≥ 126D 所需 127 筆——**現有資料即可支撐 126D**。
- **K 線回補機制已存在**：data/etf-price-history-bfill.json（B 尾 102 檔×3 年 yfinance 回補，PR #50）；kline 併入後指標取兩者較長。
- **yfinance 窗口**：indices/etfs/macro `period="3mo"`；美股 `period="2y"`；TWII K 線 `period="{days+20}d"`。
- **INFERRED（回溯補足可行性）**：交易日口徑計算本就以「有效序列筆數」為準（calc_chg_td）——連續假期只要序列夠長自動回溯，**無需額外補抓機制**；需要補抓的只有「序列總長度不足」（新上市/新收錄），已有 bfill 先例可沿用。

---

## 6. 180D 遷移至 126D 的影響（完整引用清單）

**VERIFIED**（grep 全 repo，`chg_180d` 僅 3 檔引用）：

| 檔案 | 引用 | 遷移動作 |
|---|---|---|
| skills/data/compute_indicators.py | CHG_TD_PERIODS 定義＋寫入迴圈 | 180→126（**重算**，非改名） |
| assets/js/mklab-core.js | COLUMNS.chg_180d（label '180D'） | 新增 chg_126d 定義＋label '126D'（舊欄保留至遷移完成） |
| mklab-stock-industry.html | cols 陣列 | chg_180d→chg_126d |
| data/stocks.json | 1,461 檔 chg_180d 值 | 重算（Phase 5） |
| stocks.json 體積 | +1 欄≈+15KB | 預算內（qa_gate WARN 1500KB，現 1277KB） |

**無外部下游依賴**（無 CSV 匯出/圖表/其他頁引用 chg_180d）——遷移風險低。

---

## 7. 全站 JSON/HTML/Screener 相依性

**VERIFIED**（引用矩陣見盤點 4）：
- **screener 頁已使用 chg_2y**（5 處）——「chg_2y 前端暫不開放」的舊記載已過時。
- **美股頁**用 chg_1m/chg_1y（us.html 10 處）＋**mklab-stock-us.html 與台股共用 COLUMNS**（chg_1y label '年漲跌%'）。
- **compare.html 用 w1**（4 處）——但語意是 ETF 持股 1 週變動（etf_holdings_diff.py），**與產業 w1 同名不同義**（WARN：統一命名時不得誤傷）。
- **mklab-returns.js** 存在且引用 ytd（2 處）——需在 Phase 4 盤點其角色。
- **schema_validator.py 對期間欄位零引用**（不阻擋遷移）。
- **qa_gate.py**：chg 13 處（價格合理性）；_BUDGETS stocks.json **WARN 1500KB/ERROR 2000KB**（⚠️ 更正：非先前口頭報告的 1300KB——現況 1277KB 距 WARN 尚有 223KB）。
- **data_rules.py**：L902 `_mark_units(doc, "ytd")`（美股 ETF ytd 單位標記）、L958 chg_1m 缺值統計、L1065 listing_date_eligible——遷移時需同步。

---

## 8. 建議的共用模組 API（Phase 1 設計草案）

**位置建議**：`skills/data/compute_periods.py`（新檔，唯 Python 標準庫，兩模組同層 import）

```python
# 期間標籤 → 定義（單一來源）
TRADING_DAY_PERIODS = {"5D": 5, "20D": 20, "60D": 60, "126D": 126}   # 有效收盤筆數（含最新）
CALENDAR_DAY_PERIODS = {"1Y": 365, "3Y": 1095, "5Y": 1825}           # 日曆天
SPECIAL = {"1D": "daily_change", "YTD": "year_start_first_valid_close"}

def calc_chg_td(rows, n): ...        # 交易日口徑（從 compute_indicators.calc_chg_td 上移）
def calc_chg_cal(rows, days): ...    # 日曆天口徑（從 compute_indicators.calc_chg 上移）
def calc_ytd(rows): ...              # 年初至今
def calc_daily(rows): ...            # 1D（當日 vs 前一筆有效收盤）
# 欄位名映射：stocks.json 用 chg_5d/chg_20d/chg_60d/chg_126d/chg_1y/chg_3y/ytd/chg
# industry.json 舊欄（w1/m1/m3/m6/y1/y5）Phase 4 遷移時並存讀取
```

**相容性**：個股欄位名維持 `chg_5d` 等（前端 COLUMNS 不必改 id，僅 180D→126D）；產業舊欄（w1/m1/m3/m6）**保留並存**至前端遷移完成（Ivan 規則：不刪除仍有依賴的舊欄位）。

---

## 9. 建議的資料回補策略

- **不需要新回補機制**：交易日口徑天然回溯（有效筆數制）；history 329 快照＋kline 長歷史已覆蓋 126D 需求（127 筆）。
- **僅 54 檔 kline<127 筆**（主動式 ETF 为主）＝真實歷史不足→chg_126d=NULL，**符合資料誠信契約**（不得補 0/不得冒充）。
- **indices 的 transient 資料洞**（^N225 案例）：Phase 2 可在 run_indices 的 fallback 鏈上加「洞偵測」（有效筆數不足時 warning 記錄），明班自癒＋QA 可見。

---

## 10. 歷史相容性與遷移方案

1. ** stocks.json 新增 chg_126d**（保留 chg_180d 至前端切換）→ 2. **industry.json 新增 5D/20D/60D/126D 交易日欄**（保留 w1/m1/m3/m6）→ 3. **前端 industry 成分股表 cols 切 chg_126d**＋產業表切新欄 → 4. **全站驗證後**（qa_gate/known_errors/瀏覽器）下一版再考慮移除舊欄（另案批准）。
-美股 chg_ytd→ytd 命名統一列為獨立小項（不阻塞主線）。

---

## 11. 預估修改檔案及工作量

| Phase | 檔案 | 工作量 |
|---|---|---|
| 1 | +skills/data/compute_periods.py（新）＋test_known_errors.py 新增測試 | ~0.5 天 |
| 2 | compute_indicators.py（import＋180→126）＋compute_industry.py（期間切換＋有效樣本數）＋fetch_data.py（calc_chg_20d 改 import） | ~1 天 |
| 3 | 無需新回補（見 §9）；僅洞偵測 warning | ~0.25 天 |
| 4 | mklab-core.js（COLUMNS +chg_126d）＋industry.html（cols）＋screener（若切 126D） | ~0.5 天 |
| 5 | 重算 stocks.json＋industry.json＋QA 全套＋瀏覽器驗收 | ~0.5 天 |
| 6 | Draft PR＋人工 Diff 審查 | — |

**合計約 2.5-3 個工作天**（含測試與驗收）。

---

## 12. 風險與待決策事項

| # | 項目 | 等級 | 說明 |
|---|---|---|---|
| 1 | **180D→126D 語意** | **BLOCK（待決策）** | 需 Ivan 確認：126D（半年）取代 180D（9 個月）後，原本想看「9 個月」的使用者語意由 60D+126D 之間哪一檔承接？或兩檔並存？ |
| 2 | indices chg_20d transient 洞 | WARN | 現已自癒；Phase 2 加洞偵測記錄即可 |
| 3 | 美股 chg_ytd/ytd 命名不一致 | WARN | 同語意不同名；統一時需同步 us.html/us_returns/data_rules |
| 4 | 產業 y5 永遠 null | WARN | 歷史僅 ~1.4 年，5Y 註定 null——考慮從產業表移除或標「資料未滿」 |
| 5 | compare.html 的 w1 同名不同義 | WARN | ETF 持股 1 週變動 vs 產業 1 週報酬——統一命名時需區分 |
| 6 | stocks.json 體積 | WARN | +126D 一欄≈+15KB（現 1277KB/WARN 1500KB——餘裕充足） |
| 7 | calc_chg_td 的 None 過濾 | INFO | fetch_data 版用 `c == c`（NaN 防護）；compute_indicators 版用 `r[4] is not None`——統一時採前者（NaN+None 都防） |

---

## 13. Phase 1-6 實施計畫（依 Ivan 十、節）

- **Phase 1**：建 compute_periods.py（含 calc_chg_td 上移＋單元測試 13+ 項）；不改正式輸出。
- **Phase 2**：compute_indicators/compute_industry/fetch_data 切共用模組；產業加「先各股後平均」交易日口徑＋有效樣本數記錄。
- **Phase 3**：洞偵測（indices）＋確認 54 檔短歷史標的清單公告。
- **Phase 4**：前端 cols 切換（industry 成分股表 chg_126d；產業表新欄）＋labels 統一。
- **Phase 5**：重算兩 JSON＋qa_gate/known_errors/瀏覽器（金融保險 31 檔實看）＋體積驗證。
- **Phase 6**：Draft PR→CI→人工 Diff 審查→等批准合併。

---

*本報告所有 VERIFIED 項目均有檔案行號或實測數據佐證；INFERRED/WARN/BLOCK 已明確標記。*
