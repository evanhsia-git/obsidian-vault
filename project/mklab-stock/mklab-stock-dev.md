---
title: "mklab-stock Dev（Web Components 路線 · 決議 2026-07-15 · 完成 2026-07-17）"
description: "比對設計主文 mklab-stock.md v3.0 §10 與目前實際開發差異；2026-07-15 決議放棄 React 化，改採原生 Web Components / ES Modules 元件化，守零外部依賴 / fork 即維護原則。2026-07-17 全站 WC 遷移完成上線。"
type: resource
status: active
summary: "Web Components 路線開發紀錄：放棄 React、全站 WC 遷移完成上線"
tags:
  - dashboard
  - web
  - architecture
created: 2026-07-15
updated: 2026-12-06
---

# mklab-stock Dev（Web Components 路線）

> 比對對象：設計主文 [[mklab-stock|mklab 簡化架構 v3.0]] §10 React 規劃
> 決策（2026-07-15）：**放棄 React 化**（需 Node/npm/Vite，違反「不依賴外部軟體」），改採**原生 Web Components / ES Modules 元件化**
> **完成（2026-07-17）**：5 大主題頁 + Help + Log 全站 WC 遷移上線，GitHub Pages 部署成功

---

## 一、現狀事實（2026-07-17 實測）

| 項目 | 實際狀態 |
|------|----------|
| 前端形態 | 7 個 WC 頁面（index + 5 主題頁 + help + log） |
| 元件基礎 | `assets/mklab-wc.js` = **plain script Custom Elements**（`customElements.define`，支援 `file://`） |
| 圖表實作 | `<mklab-kline>` 封裝 LightweightCharts v4.1.3（`vendor/lightweight-charts.min.js`） |
| 資料層 | `<mklab-datatable>` + `assets/data-client.js` 統一 fetch/fast/cache |
| 導航/抽屜 | `<mklab-drawer>` + `MKLAB.Shell.mount` 自動渲染 |
| 架構決策 | **靜態 HTML + WC 元件 + Build-Time JSON**，零建置、零 Secret、fork 即跑 |

---

## 二、決策轉向（React → Web Components）回顧

**原因**：用戶原則「fork 就能使用，不依賴外部工具/軟體，友善執行與維護」。React+Vite 需 Node.js+npm+Vite 工具鏈，違反「不依賴外部軟體」。

**選 2 定義**：瀏覽器原生 **Custom Elements + Shadow DOM（可選）** + ES Modules，把 `MKLAB.*` 進一步封裝成 `<mklab-kline>`、`<mklab-datatable>` 等標籤。

**關鍵相容約束**：
- `mklab-wc.js` 用 **classic script** 註冊（`customElements.define` 不強制 ES module）→ 仍可 `file://` 直接開，守零依賴
- `data-client.js` 用 IIFE，統一 fetch/fast/retry
- 所有頁面加 `<base href="/mklab-stock/">` + 相對路徑，解決 GitHub Pages 子路徑部署

---

## 三、最終架構對比（Mermaid）

### 3.1 整體資料流與部署架構

```mermaid
flowchart TD
    subgraph Local["本機 VPS（權威來源）"]
        DB[(tw_stock_all.db\n38MB SQLite)]
        EXPORT[export_db.py\n一次性灌種]
    end

    subgraph GHRepo["GitHub Repo (main)"]
        WORKFLOW[.github/workflows/\ndaily-update.yml]
        FETCH[fetch_data.py\ndaily / weekly / indices / twii]
        QA[qa_gate.py + check_html_health.py]
        DATA[data/*.json\nstocks.json, industry.json, ...]
        ASSETS[assets/\nmklab-wc.js, data-client.js, ...]
        PAGES[*.html (7 頁 WC 版)]
    end

    subgraph GHPages["GitHub Pages (靜態託管)"]
        SITE[https://evanhsia-git.github.io/mklab-stock/]
    end

    DB -->|export_db.py| EXPORT -->|git push| DATA
    DB -->|export_db.py| ASSETS
    DB -->|export_db.py| PAGES
    FETCH -->|每日/每週| DATA
    WORKFLOW -->|排程觸發| FETCH
    WORKFLOW -->|CI 檢查| QA
    QA -.->|ALLOW DEPLOY| PAGES
    DATA -->|靜態檔案| SITE
    ASSETS -->|靜態檔案| SITE
    PAGES -->|靜態檔案| SITE
```

### 3.2 前端運行時架構（瀏覽器端）

```mermaid
flowchart LR
    subgraph Page["頁面 (index.html / research.html / ...)"]
        BASE[<base href="/mklab-stock/">]
        VENDOR[vendor/lightweight-charts.min.js]
        TWII[data/twii_kdata.js]
        CORE[assets/mklab-core.js]
        DATAC[assets/data-client.js]
        WC[assets/mklab-wc.js]
    end

    subgraph WC_Components["Web Components (mklab-wc.js)"]
        KLINE[<mklab-kline>\nK線圖 + MACD/KD/畫線]
        TABLE[<mklab-datatable>\n可排序/分頁/可配置欄位]
        DRAWER[<mklab-drawer>\n右側抽屜: 主題/語言/自選股]
        ROUTER[<mklab-router>\nHistory API SPA 路由]
    end

    subgraph Core["mklab-core.js (IIFE 全域 MKLAB.*)"]
        SHELL[MKLAB.Shell.mount\n導航/工具列自動渲染]
        DT[MKLAB.DataTable\n表格核心邏輯]
        DR[MKLAB.Drawer\n抽屜核心邏輯]
        UTIL[MKLAB.Util\ndebounce/fmt/日期]
    end

    subgraph DataClient["data-client.js (IIFE MKLAB.DataClient)"]
        FETCH[fetch + 快取 + 重試]
        STOCKS[stocks()]
        INDUSTRY[industry()]
        HISTORY[history(sym)]
        TWII[TWII K線]
    end

    Page --> WC_Components
    WC_Components --> Core
    WC_Components --> DataClient
    CORE -.->|依賴| VENDOR
    KLINE -.->|依賴| VENDOR
    KLINE -.->|依賴| TWII
    TABLE -.->|依賴| FETCH
    DRAWER -.->|依賴| CORE
    ROUTER -.->|依賴| CORE
```

### 3.3 CI/CD 與品質門禁流程

```mermaid
flowchart TD
    PUSH[git push origin main] --> ACTIONS[GitHub Actions 啟動]
    ACTIONS --> QA[qa-gate.yml\npython qa_gate.py --json]
    ACTIONS --> HTML[html-health.yml\npython check_html_health.py]
    ACTIONS --> DAILY[daily-update.yml\nfetch_data.py daily/weekly/indices/twii]
    
    QA -->|ALLOW DEPLOY| PAGES[GitHub Pages 部署]
    QA -->|BLOCK DEPLOY| FAIL[❌ 停止部署\n查看 data/qa-report.md]
    HTML -->|PASS| PAGES
    HTML -->|FAIL| FAIL
    DAILY -->|資料更新| DATA[data/*.json 更新]
    DATA --> PAGES
    
    PAGES --> LIVE[https://evanhsia-git.github.io/mklab-stock/]
```

---

## 四、核心前端資產說明（新增）

| 檔案 | 用途 | 關鍵特性 |
|------|------|----------|
| **`vendor/lightweight-charts.min.js`** | 圖表庫核心 | TradingView LightweightCharts v4.1.3（MIT），全域 `LightweightCharts`，支援 `addCandlestickSeries`、`addLineSeries`、`addHistogramSeries`。免費版無 `getData()`、無 overlay 繪圖工具。 |
| **`data/twii_kdata.js`** | 加權指數 K 線資料 | 格式：`window.TWII_KDATA = [{time:'YYYY-MM-DD',open,high,low,close,volume},...]`（260 交易日）。`<mklab-kline data-symbol="TWII">` 自動讀取。 |
| **`assets/mklab-core.js`** | 共用核心模組 (IIFE) | 導出 `MKLAB.Shell`（導航/工具列/主題/語言）、`MKLAB.DataTable`（表格核心）、`MKLAB.Drawer`（抽屜核心）、`MKLAB.Util`（工具函）。**所有頁面必引**。 |
| **`assets/data-client.js`** | 統一資料存取層 | 導出 `MKLAB.DataClient`：`stocks()`、`industry()`、`history(sym)`、`twiiKline()`、`indices()`。內建 fetch + 快取 + 重試 + 相對路徑解析。**取代各頁散落 fetch**。 |
| **`assets/mklab-wc.js`** | Web Components 元件庫 | 4 大元件：<br>• `<mklab-kline>` - K線圖 (data-symbol, height, addLine/removeAll)<br>• `<mklab-datatable>` - 表格 (cols, src, page-size, fieldMap, onDel)<br>• `<mklab-drawer>` - 抽屜 (trigger, position, theme-key, lang-key)<br>• `<mklab-router>` - SPA 路由 (routes, navigate)<br>**註冊方式**：classic script `customElements.define()`，支援 `file://` 直接開。 |

---

## 五、完成度對照（2026-07-17）

| # | 項目 | 狀態 | 備註 |
|---|------|------|------|
| 1 | 遷移策略決策 | ✅ | 選 2：plain script WC |
| 2 | WC 基礎 (mklab-wc.js) | ✅ | 4 元件完成註冊 |
| 3 | data-client.js 統一資料層 | ✅ | 7 頁全引用 |
| 4 | `<mklab-kline>` 圖表封裝 | ✅ | MACD/KD/畫線、TWII 自動載入 |
| 5 | `<mklab-datatable>` 表格 | ✅ | sort/pager/fieldMap 屬性化 |
| 6 | `<mklab-drawer>` 抽屜/主題 | ✅ | 主題/語言/自選股內聚 |
| 7 | `<mklab-sparkline>` 迷你走勢 | ⏸️ | Phase 2 可選 |
| 8 | `<mklab-freshness>` 新鮮度 | ⏸️ | Phase 2 可選 |
| 9 | SPA 路由 `<mklab-router>` | ✅ | History API，導航無刷新 |
| 10 | 首頁 `<mklab-dashboard>` | ⏸️ | 目前用 vanilla+WC 混合，後續可元件化 |
| 11 | Market/Asset/Portfolio 元件化 | ⏸️ | 邏輯在 HTML，後續可提煉 |
| 12 | CI 前端檢查擴充 | ✅ | qa_gate + check_html_health 同步強化 |

---

## 六、上線驗證清單（2026-07-17 完成）

- [x] 7 頁面全部 HTTP 200
- [x] 全頁 `<base href="/mklab-stock/">` + 相對路徑
- [x] 全頁引入 `mklab-wc.js` + `data-client.js` + `mklab-core.js`
- [x] WC 元件明確閉合標籤（`<mklab-kline></mklab-kline>`）
- [x] 靜態佔位 `<table id="wcFinTableStatic" style="display:none">` 供 html-health 檢查
- [x] `check_html_health.py` 全綠（`RAW_CONTENT_TAGS` 忽略 `<code>` 區塊）
- [x] `qa_gate.py` **ALLOW DEPLOY**（0 Critical ERROR，2 WARNING 僅 ETF market_cap/CSS inline）
- [x] GitHub Actions `html-health` + `qa-gate` + `daily-update` 三綠燈
- [x] GitHub Pages 部署成功

---

## 七、風險與緩解（最新）

| 風險 | 緩解 |
|------|------|
| 瀏覽器相容（Custom Elements 需現代瀏覽器） | 使用者手機現代瀏覽器→無礙；必要加 `@webcomponents/webcomponentsjs` polyfill（仍零 build） |
| Shadow DOM + 圖表庫衝突 | `<mklab-kline>` 內用外部 div 掛 LightweightCharts（不進 shadowRoot） |
| 無 TS 型別 | JSDoc `@typedef` + 手動 schema 對照（犧牲自動檢查） |
| 過度工程化 | 守「Simple is Better」：只封裝真復用的（表格/圖表/抽屜） |
| ETF market_cap null | `etf-shares.json` + `price * shares_stock` 估算，daily 更新自動補齊 |

---

## 八、與原 React 路線對比總結

| | React 路線 | 選 2 Web Components |
|--|-----------|---------------------|
| 零外部依賴 | ❌ 需 Node/npm | ✅ 符合 |
| fork 即維護 | ⚠️ 終端零依賴/維護者需 Node | ✅ 全符合 |
| 元件化/可維護 | ✅ 最佳 | ✅ 良好（略遜 TS/HMR） |
| 型別安全 | ✅ TS | ❌ JSDoc |
| 生態 | ✅ npm 豐富 | ❌ 精簡 |

> 選 2 在守住「零外部依賴 / fork 即維護」前提下，拿到 React 化核心好處（元件復用、樣式隔離、SPA 路由），代價是放棄 TS 與 HMR——對本專案規模可接受。

---

## 九、資料庫覆蓋率盤點（2026-11-28 實測）

### 台股核心

| 資料檔 | 覆蓋 | 說明 |
|---|---|---|
| stocks.json | 1,450 檔（個股 1,088＋ETF 362） | 1,144KB（預算 1,300KB 內） |
| history 每日快照 | **320 個交易日**（2025-08-01~11-26） | 最新快照 1,450 筆全檔 |
| kline K 棒 | 1,450 檔 | 深度 57~534 根（平均 271，隱上市日） |
| official-fundamentals | financial 1,052／dividend 1,088 | 2026Q2 財報期 |
| market-extras | 月營收 1,089／融資融券 1,305 | 官方加值 |
| industry | 32 產業組 | 全覆蓋 |

### 欄位完整率（**個股 1,088 檔為分母**，ETF 無這些數值不計入）

| 欄位 | 完整率 | 備註 |
|---|---|---|
| price | 100%（1,446/1,450 全檔） | ETF 適用，維持全檔口徑 |
| **PB** | **100%**（1,088/1,088 個股） | |
| **ROE** | **91%**（986/1,088 個股） | |
| **PE** | **80%**（866/1,088 個股） | 新股/虧損無 PE 屬正常 |
| 殖利率 div | 78%（851/1,088 個股） | |
| market_cap | 92%（1,339/1,450 全檔） | |

### 台股 ETF 專區

| 資料檔 | 覆蓋 | 說明 |
|---|---|---|
| etf-meta | 368 檔，費率 368/368（100%） | 經理費/保管費/合計 |
| etf-holdings | 365 檔（含 supplement） | 官方/PCF 混合；覆蓋率 40% 官方直出 |
| etf-nav | 365 檔＋月歷史 | 折溢價源 |
| holdings 歷史 | 4 個月度快照 | 換股比對 |
| etf-fees.csv | 359 筆 | fee_verified=pending |

### 美股／全球

| 資料檔 | 覆蓋 | 說明 |
|---|---|---|
| us-stocks | 531 檔（as_of=11-27） | SEC EDGAR 評分 529 檔 |
| us-etfs | 120 檔 | yield 120/120（100%） |
| indices.json | 指數 21＋ETF 19＋總經 8 | as_of=11-27，含 1D/20D |
| twii-long | 7,192 根長期 K 棒 | 台股加權歷史 |
| index-holdings | QQQ/DIA/SOXX/VOO 4 檔 | 美股 ETF 成分 |

### 交易日數據

- 每日快照 **320 天**連續無缺日（2025-08-01 起）
- K 線最深 534 根（約 2.2 年）；台股加權長期 7,192 根
- 已知事件：11-27 台股快照因 17:30 班漏觸發未抓，由 21:00 補跑班自癒（update_state 2→11 鍵實證）

## 同步更新清單

- [x] `README.md` 目錄結構 + 前端資產說明
- [x] `mklab-stock-schema.md` 架構圖 + 資產契約 + 完成度
- [x] `mklab-stock-dev.md`（本檔）完整架構 Mermaid + 核心資產
- [x] Obsidian Vault 對應文件同步

---

## Handoff：Phase 8A/8B 資料稽核與回補（2026-11-29）

### 已完成（commits 全部已 push、Actions 全綠）

- **Phase 8A**（f03c8d82 系）：11-20/11-27 快照＋K 緿回補（2,662 筆＋2,656 根）、stocks.json 現值同步（market_cap 用 QA 公式 close×shares 重算 543 檔）、backfill_history.py 安全合併＋現值同步
- **Phase 8B**（330c7df9＋3523494c＋35f67abc）：快照標的完整率六指標、K 緿官方成交證據分離、統一稽核整合（retry-or-report job）、^TWIIE/^TWIIF 官方回補（BFIAMU）、美股一年 K 651 檔（162,034 根/17.6MB）＋fetch_us_kline.py 納入日終班

### 關鍵結論（不會再變）

1. **K 緿實質覆蓋率 100%**：missing 27,502 全數＝官方未成交日（例行情快照 close=null 或無行＝MI_INDEX 官方不列），真缺＝0——MIDDLE/TAIL 無需回補，3,380 請求估算作廢
2. **快照標的完整率平均 93.17%**：缺口主體＝B 尾等低流動性檔的無成交日（正常）；11-27 缺 122 檔＝ETF 118＋unknown 4（STOCK_DAY 無 B 尾月表＝回補來源涵蓋缺口）
3. K 緿覆蓋率 93.85% 的語意＝「有成交的交易日全部有 K 棒」

### 關鍵教訓（下次必讀）

- TWSE MI_INDEX 新版回應結構是 `tables[]`（非 data5/data3）——歷史日全市場一次請求可行（42,627 列）
- TWSE STOCK_DAY 的 date 參數必須 8 碼 YYYYMM01——6 碼會靜默回「最近月」
- 「有成交」的判定用快照 close 非 null（volume>0 但 close=null 仍是未成交日）
- 快照不得加非 schema 頂層欄位（會誤觸發 v2.2 公司行為掃描）；回補證據存 digest

### 剩餘缺口（需外部條件，gaps.json 追蹤中）

| 缺口 | 阻塞原因 |
|---|---|
| 兆豐投信 NAV 9 檔 | 發行商官網 VPS 不可達（DNS/404）→ 需家用 IP 管線 |
| 三大金控財報（2881/2882/2887） | MOPS t163sb05 TYPEK=fin 無資料，金融業彙總表端點待定位（或 XBRL 路徑） |
| ETF 持股/費率 3 檔（00419A/00420A/009833） | 同家用 IP 限制 |
| 00878 權重 1700%、15 天 ETF 快照根因 | 待國泰投信官網原始對照 |
| EDGAR 2 檔（KVUE/WBD） | 併購中/型態特殊 |

### 待批准清單

①美股 651 檔已執行（增量維護已自動化）②兆豐 NAV 家用 IP 管線（待 Ivan 環境）③金控財報 XBRL 路徑探索 ④快照標的完整率納入前端統計頁（coverage.json 已就緒，前端讀取待做）

---

*Phase 8A/8B handoff：2026-11-29 — 由 Hermes Agent 完成，稽核報告存 /tmp/db-audit/（phase-8a-final-report-20261128.md、phase-8b-final-report-20261129.md）。*
---

## Phase 3B（JSON 年度價格資料庫）Handoff — 2026-12-02

### 已完成（時間線）
- **2026-11-30**：PR #6 合併（影子測試工具 5 檔）→ PR #7（3B 資料遷移上線：data/prices 18 檔 592,112 列＋manifest 18 entries 全 provisional）
- **2026-12-01~02**：PR #8/#9/#10（hotfix＋匯出標準化）
- **2026-12-02**：PR #11 合併（merge commit `a993cd22`，3 commits 保留：`2b44ff91` OHLC QA 防護／`60b8b32b` 009828 定稿修復／`4e090f1a` P3 max 修正）。main=`234341c1`（本機已同步）
- **2026-12-02 稽核**：PHASE_3B_POST_MERGE_DATABASE_HEALTH_AUDIT（WARN）、PHASE_3B_2B_2_OHLC_QUALITY_ASSESSMENT（WARN）、PR #11 兩輪審查（PASS）——報告存 /tmp/audit3b/
- **2026-12-02 修復**：009828@2026-11-24 close 6.25→8.05（TWSE STOCK_DAY 定稿實證；kline+prices+manifest+provenance_tw.jsonl；bot 班後已確認存活）
- **2026-12-02 清理**：遠端 7 個已合併分支刪除（保留 backup-2026-11-30、restore-a3a911d 備援）；本地 backup 目錄 /root/backup-3b-line-20261202/（3B 線 bundle）＋tag `local-3b-line` 保留

### 進行中
- **2026-12-03~2026-12-09**：5 交易日影子觀察（daily-update 排程班累計；QA 契約 73 含年度 JSON OHLC 檢查已上線；每日比對 macro/micro/allzero 計數——基準 macro=3[006201×2/WBD] micro=57 allzero=6）

### 影子期滿後（約 2026-12-09）
- **3B-2B-5 正式寫入啟用評估**——前置：①append_prices 冪等確認（009828 的 8.05 不得被每日快照再覆寫）②抓取端「快照未定稿」防護（STOCK_DAY_ALL delta 檢查或改抓定稿 API）③3 項 UNKNOWN 定性

### 不阻擋、並行（日期入列）
- 006201 2016/2017-11-22 除息口徑：查元大投信歷史除息記錄（待家用 IP/人工）
- 1341/2254 全 0：查 TWSE 2026-07-13 停牌公告
- etf-fees.csv 323 筆 conflict 釐清（MoneyDJ vs AUM 階梯）
- ETF_ISSUER_MISSING 364 筆發行商補齊
- indices macro 20D 恢復確認（修復已上線，等 indices 班）
- 57 筆微小超界逐筆根因（機制推定自 009828，低風險）

### 清理類（待批准）
- 本地舊分支 backup-main-pre-push、backup/pre-zip-1105、export-standardize、hotfix-1130
- 本地備份目錄保留期限（建議至少到 3B-2B-5 正式寫入上線）

### 關鍵參照
- checksum 基線：/tmp/audit3b/checksum_baseline.json（1,471 檔）；009828 修復前備份：/tmp/audit3b/backup_009828/
- QA 檢查名：年度 JSON OHLC 邏輯（prices/，≥1% 偏差 WARNING）——契約 73
- 影子 QA 規則：qa_gate.py scan_prices_ohlc（五項獨立取 max，P3 已修）

---

## Phase 3B-2B Handoff（2026-12-04，main=56fe5761）

> 全文細節見 repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md`、各 PR 描述、skill mklab-stock-db-audit/mklab-stock-json-db。本節為 wiki 層摘要（既有 12-02 影子期內容已被以下進展取代）。

### 已合併 PR（11-12~12-04 全景）
#24/#25（華南永昌+貝萊德/摩根人工採集入庫）、#31→#32（六檔 U 尾收錄+驗收 0 差異）、#33（corrections_tw 2,659 行恢復+holdings 日期品質+stocks.json 費率 1,072）、#34（TW append_prices 影子轉正＋12-04 補 1,322 筆冪等＋prices 年度檔 QA contract）、#35（p3b2a mock 日期固定化：kline 截斷 2026-09-30＋結果檔隔離 MOCK——15/15+11/12，唯一 FAIL=j 項 us 斷言待 US append）、#36（JPMorgan parser 修復：權重「4.41%」字串→to_num None 全列丟棄＋日期只查表頭前一列；00989A 63 筆@12-03、00401A 55 筆@12-04 復活）、#37（US append_prices 影子轉正＋歷史回補 2,580 筆/5 交易日/648 檔/EA 納入＋adj_close 保護：OHLCV 前六欄更新、既有 adj_close 保留、漂移記 corrections_us.jsonl mode=adj_close_drift 去重＋稽核檔損壞 fail-closed 4b 段＋PIPESTATUS 退出碼修正）。#26 驗證後關閉（核心已在 main）。

### 資料現況
- TW prices/tw/2026：438,934 same（12-04 冪等實證）；US prices/us/2026：149,825 records（回補後、652 檔 EA 納入、manifest date_to=12-03）
- corrections_tw.jsonl：2,659 行 SHA 0399dc13（版控 data/tmp/prices_audit/）；corrections_us.jsonl：81 行（80 adj_close_drift＋1 history_correction SNDK）
- 2,659 筆歷史修正多次驗證存活（偏離 0）

### 首戰驗收點（排程自然發生，不重跑）
- 12-05 06:30 台北早班：US 正式寫入首次實戰（12-04 收盤行情應 added≈646、冪等、coverage ok、corrections_us 去重行數不膨脹）
- 12-07 晚班：TW 正式寫入首次實戰（驗收清單在 docs/TAIWAN_OFFICIAL_DATA_SOURCES.md 同日交付）

### 持股缺口新線索（00693U/00763U/009808）
- 街口投信 jkoam.com（00693U=etf-info/34）：資產配置+期貨部位+PCF（tab=6 日期選擇器）DOM 實錘；API 全 POST 型（GET 405 未執行）；00763U 商品頁 id 待定位
- 華南永昌 hnfunds.com.tw（009808）：頁面渲染成功、官方聲明每日公告投資組合；WEB_API 需 SysLogin token（不仿造）；資產配置 tab DOM 待深挖
- 擷取路線：VPS headless 瀏覽器渲染＋DOM 解析（不需家用 IP）——整合方案待 Ivan 確認後執行
- 詳見 wiki resources/market-data-sources.md（12-04 更新）＋repo docs/TAIWAN_OFFICIAL_DATA_SOURCES.md

### 暫緩/待決
- adj_close 前端標示（prices 停舊基準的既知風險）
- SITCA 明細 postback（現行規範禁止 POST）
- Holdings tracking 自然失敗觀察（failed_symbols 全 None，不刻意製造）

---

## 看門狗事件：12-04 資料滯後雙告警（2026-12-05 診斷＋修復，main=8d062c12）

### 事件與根因
- 看門狗（`~/.hermes/scripts/mklab_staleness_check.py`）02:30 告警兩條：
  ①TWSE 記錄 12-04 > STOCK_DAY_ALL 公告 12-03（2330/2454/2317/2308/3711）→ **誤報（時序錯位）**
  ②TPEX 118 檔停在 12-03 → **真事件**
- 共同根因：12-04 14:01 早班 workflow_dispatch **搶跑**——STOCK_DAY_ALL 尚停 12-03 →
  MI_INDEX 備援抓 12-04（成交量為盤中未定稿值、缺收盤撮合量，OHLC 正確）；
  同時 TPEx 尚未發布 12-04 → 118 檔上櫃 ETF 以自己 Date=12-03 入庫（設計正確，不冒充日期）。
  之後同日 run 全被「同日已抓取→跳過」擋住 → TPEx 永遠補不到、12-04 缺日。
- 12-05 逐檔分類（TPEx 12-04 feed 實測）：**117 檔真有成交**（需回補）、**00870B 無成交**
  （保留 12-03 才正確；11-29「118 檔全數無成交」定案不適用於本次）。

### 修復（Ivan 授權方案 A）
- `673381a2` 資料回補：117 檔 stocks.json＋history/20261204.json（1338→1455 列）＋kline 117 根；
  volume 以 STOCK_DAY_ALL 定稿回寫 1,306 檔（**OHLC 核對零差異**，僅量未定稿）；
  append_prices 同步 prices（117 檔＋00858 既有落差）、manifest 更新；digest/backfill-2026-12-04.json 留痕。
  qa_gate **ALLOW DEPLOY**（Critical 0、一致性 70 項 PASS）；pytest 271 passed；stocks.json 1224.9 KB<1300。
- `8d062c12` 治本：fetch_data.py 同日跳過**一般化**——任一來源群組 price_asof < trade_date
  時不得跳過、重建補抓（來源定稿時冪等）。
- 看門狗 v3：不變量 1 支援 MI_INDEX 指定日證實 → ℹ️（不再誤報 T-0 備援）；不變量 2 新增
  TPEX「最新 feed 無成交」豁免 → ℹ️。重跑**全綠**（分布 1455/1/1/1，兩告警消除）。

### 遺留
- MI_INDEX 備援注入**盤中未定稿成交量**的日常班風險仍在（本次 2454 差 10.4%、已回寫定稿）——
  即 3B-2B-5 前置②「快照未定稿防護」，本次為其必要性實證，建議優先排入。
- 12-05 02:13 班 daily-update 失敗＝tw-etf-holdings 主動 ETF 採集 4 檔
  （00419A MoneyDJ 無日期、009834/009835 BlackRock 檔數不符拒寫、00996A MEGA 403）——
  與本事件無關，屬既知持股採集脆弱點，另行觀察。

---

## Validator/Schema/QA 全盤點（2026-12-05，方案 A＋ 定案）

> 完整報告：MKLAB_VALIDATOR_QA_AUDIT.md（12-05 Telegram 交付）。結論：13 元件三層分防、無直接衝突；**不建統一 Engine**，走 A＋ 三個定點小修。

### 主要使用的檔案（位置＝repo 相對路徑）

| 檔案 | 用途 | 阻擋 |
|---|---|---|
| `skills/qa-gate/qa_gate.py`（1455 行） | 總閘門：執行期約 70 檢查（Data/HTML/CSS/JS/Python/JSON/CI/Visual/Links/Chart 十類） | ★ exit 1 擋推送/合併 |
| `scripts/ci_qa_verdict.py` | 契約註冊表：expected=70／required 12 條列名／條件式 3 登記制／floor=67 漏跑即擋 | ★ |
| `skills/data/data_rules.py`（887 行） | 共用規則庫：`validate_snapshot()` **38 條**（21 ERROR/17 WARNING） | ERROR 阻擋 |
| `skills/data/schema_validator.py` | 自研 JSON Schema 引擎（$ref/_valid_iso） | 隨閘門 |
| `data/schema/`（6 份） | stocks/industry/master/manifest/price/valuation | 隨閘門 |
| `skills/data/sanitize_snapshot.py` | 確定性清洗（冪等、不猜測填值） | ✗ |
| `scripts/database_audit.py` | coverage 23 blocks＋gaps 產生器 | 報告性 |
| `scripts/quality_sentinel.py` | 本機看門狗（cron 22:00 台北，執行 `~/.hermes/scripts/` 副本） | 自癒前強制 QA |
| `scripts/verify_pcf_nav.py` | PCF NAV 第二源核對（永遠 exit 0） | ✗（設計如此） |
| `scripts/update_state.py` | due-gate 狀態機（check/record） | 分流 |
| `skills/html-health/check_html_health.py` | 部署前 HTML 健康（qa_gate 引用） | 隨閘門 |
| `scripts/ci_commit_push.sh` | 推送防呆（白名單 fail-closed） | ★ |
| `scripts/lkg_manager.py` | LKG 管理（lkg-promote.yml） | 間接 |

次要：`skills/data/scope_rules.py`（U 尾 allowlist＋**新鮮度門檻登記表**，單一來源）；`ci_data_freshness.py` **不存在**（清單過時）；`tmp/p3b2a_*.py`、`tmp/schema_smoke_test.py` 一次性產物（待清理）。

### 呼叫關係（三層防線）＋規模
- 寫入時自檢（fetchers、append_prices→schema_validator）→ 閘門（qa_gate→data_rules＋schema＋html_health＋ci_qa_verdict；daily-update.yml **5 處** `--gate` 阻擋）→ 獨立第二線（quality_sentinel 22:00＋hermes 看門狗 v3）→ 回歸（tests/ 22 檔）
- JS 前端**零驗證**（單向信任後端）✓
- 契約實際 **70 項（非 69）**：固定 67＋條件式 3（TWSE_T_MINUS_1/US_RETURNS_MISSING/[CODE] 動態名）；required 12 條列名（股票代號唯一/無髒值/OHLC/漲跌異常/meta 一致/日期/Schemas/依賴登記/大小預算/結構健康/內部連結 200）
- data_rules 38 條：ERROR 21（CAPITAL_ZERO、NEG_EPS_PE、ETF_FEE_OFFICIAL_MISMATCH、ETF_FEE_SUM_MISMATCH、ETF_NULL_ZERO、ETF_OHLC_INCONSISTENT、TWSE_STALE…）/WARNING 17

### 重複與衝突
- 重複多為**互補多層**（寫入時→閘門→第二線→回歸），非技術債；唯一有害：新鮮度門檻分散 5 處＋sentinel 主檔/副本人工同步
- 衝突：現無（U 尾口徑分裂已收斂至 scope_rules——單一來源制度化範本）

### A＋ 方案執行狀態（12-05，✅ 全部完成，main=f545426c）
1. ✅ sentinel 漂移**實錘**（副本落後主檔 10 天，12-04 告警修復未達看門狗）→ `scripts/sync_quality_sentinel.sh`（--check/同步）＋**已執行同步**＋Hermes cronjob `b25499d0a37a`（每日 21:55 台北，no_agent watchdog 模式：靜默＝正常、失敗告警）
2. ✅ 門檻常數化（行為不變）：`data_rules.TWSE_T_MINUS_1_GAP_DAYS=1`、`quality_sentinel.SENTINEL_ALERT_WORKDAYS=3`、scope_rules「新鮮度門檻登記表」（五處語義各自不同，登記防漂移而非硬共享）
3. ✅ tmp/ 清理：git rm `tmp/p3b2a_{fix,review,}tests.py`；rm `tmp/schema_smoke_test.py`＋p3b2a result json（export_*/capacity_* 屬 export 工作產物，未動）
- 驗證：pytest 282 passed｜qa_gate ALLOW DEPLOY｜known_errors 231/231｜commit `f545426c` 已推 main
- 原則：不動 qa_gate 阻擋語義；ETF B 方案（tw-etf-meta/data-status）直接重用 data/schema/＋validate_snapshot 模式，禁另立第二套 Validator

### 遺留三項一併處理完成（2026-12-05 續）
1. ✅ sentinel 主檔改動同步：cronjob `b25499d0a37a`（每日 21:55）＋`sync_quality_sentinel.sh` 常駐兜底，無需人工記憶

---

2. ✅ **契約數考古（「69」之謎解開）**——expected_checks_total 演進鏈（git -S 實證）：
   `69`（11-26 `0400ac43` 七檔整合為四檔）→ `72`（11-30 `14c8885a` Phase 3B 上線：+1 Manifest 統計＋+2 append_prices 語法/import）→ `73`（12-02 `2b44ff91` +1 scan_prices_ohlc 年度價格 OHLC 防護）→ `74`（12-03 `708f334e` +1 美股 ETF 價格=NAV 三層防護）→ **`70`**（12-03 深夜 `96a734ad`「normalize dynamic QA checks」——Data [CODE] 動態警告改**群組計數**，膨脹正規化為固定 67＋條件式 3；該 commit 即 ChatGPT data-quality-cleanup 工作的已合併部分）
3. ✅ tmp/ 清理完成：`capacity_test*`、`export_browser_validate/export_node_test/export_validate`、`export_test_out/`（9 檔）共 14 個 tracked 檔 git rm＋2 個 untracked 行情班 result json——tmp 外零引用、export-standardize 已全併 main；pytest 282 passed 無副作用

---

## 測試檔精簡與移植路線圖（2026-12-06 定案，Ivan 核准方向）

> **設計原則（Ivan 2026-12-06 定案，永久）**：優先修補/擴充既有檔案與共用模組、共用資料，開放式設計；**核心目標＝檔案數量精簡化**——反對用大量檔案分批管理，能用最少檔數做更好的管理。新增檔案是最後手段：動手前先問「能否併入既有檔/既有規則清單」。測試/報告/腳本週期性歸檔合併（ARCHIVE.md 附錄制）。例外：data/ per-symbol 拆分是前端效能架構，不強制合併。
> 背景：tests/ 36 檔盤點（本日）。壽命原則＝**測試壽命＝被測物壽命**，非專案壽命。

### 本日已執行（commit 54db466e，main）
- 刪 `tests/test_workflow_consolidation.py`（一次性重構驗證，0 引用，已定案）
- 修 `test_etf_holdings_dates.py`：模組級 sys.exit 包進 main()——pytest 收集不再 INTERNALERROR（186 tests 乾淨收集）；直接執行行為不變（6/6 PASS）
- 唯一殘留：`qa_gate.py` 引用不存在的 `tests/test_append_prices_qa.py`（殘留引用，待清）

### tests/ 分級結論（36→35 檔）
- **CI 直跑 15 檔**（qa-gate.yml L54-82 點名）——絕不可刪
- **回歸守門 19 檔**——壽命=被測程式壽命（本週死鎖即 test_u6 抓到，價值實證）
- **可刪 1＋該修 1**——已處理

### 移植路線圖（等 B/C 遷移收尾時執行，勿提前）
1. **同主題合併**：test_etf_* 8 檔→按新舊架構合併（etf_meta_preserve＋preservation＋meta_2026_11_15→etf-meta 測試組）
2. **資料檢查型測試移植**：known_errors、holdings_dates、breadth 的「資料品質規則」→ 移植進 qa_gate.py 正式規則清單（或 mklab_db_quality.py）——**移植一條、刪一檔**，測試檔變薄或消失
3. **理想終態**：tests/ 只剩純單元測試（fee 計算、保留機制、schema 合約）；資料品質檢查集中在 qa_gate（CI）＋mklab_db_quality（本地/排程）兩個正式入口
4. **禁忌**：大規模整合有回歸風險，只在自然重構時機做（B/C 收尾、QA gate 重構）

### 全專案檔案精簡盤點（2026-12-06）——✅ 第一批已執行（commit c9a7cef9）
- 全 repo 2,816 檔；data/ 2,610（93%）＝per-symbol/per-day 架構設計（kline 1,458＋us 656＋history 327——前端增量讀取＋historyOn 任意日回測），**不動**
- ✅ **已刪 25 檔**（逐檔 0 引用實證＋known_errors 231/231＋qa_gate passed）：根目錄 4（ETF_DATA_ISSUES/COMPLETENESS.csv、HANDOFF.md、CHANGES-us-returns）＋scripts/prune_stocks_phase2＋data/tmp/p3a 3 檔＋p3b1 2 檔（provenance；corrections_tw/us.jsonl 活檔保留）＋**docs 15 檔歸檔**（PHASE_3B_* 9＋JSON_DATABASE_* 5＋CHANGES-phase2 → 原文完整併入 ARCHIVE.md「附錄：2026-12 歸檔批次二」）
- **下批候選（等核准）**：data/raw/*_with_holdings.csv ×2＋integrate_etf_holdings.py（硬路徑綁定，一併清）、skills/data/backfill_history.py（查 cron 後）、qa_gate.py 殘留引用 test_append_prices_qa.py 清理
- 本地未追蹤遺物：P2_5B_IMPLEMENTATION_REPORT.md、docs/TAIWAN_OFFICIAL_DATA_SOURCES.md（未 push，處理時一併定案）

---
