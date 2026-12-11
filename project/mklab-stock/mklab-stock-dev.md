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
---
## 後續獨立任務（本 PR 不實作）
- 預定上市日期資料串接：TWSE 公開申購/申請上市、TPEX 申請上櫃公告→預定掛牌日期欄位→PRE_LISTING 真實觸發

---
## 2026-12-07 四項剩餘工作最終執行評估（唯讀 HANDOFF，已傳 Telegram）
- ④ MI_INDEX：證據鏈完整（wiki L392-410＋2454 差 10.4%＋fetch_data.py L626-644 掃描含「今天」無定稿判斷）——最小方案＝備援迴圈跳過今日未定稿（定稿時刻待查 TWSE 官方結算公告）
- ② DOM：三檔 holdings 明細**已存在但 asof=None**（00693U 現值 99.93% vs 12-04 DOM 實抓 100.20% 疑過期）——任務本質＝官方化＋as_of；00693U DOM 實錘、00763U 頁面定位未完成、009808 token（不逆向）；整合點 fetch_etf_holdings_active.py L835
- ③ fees-SSOT：吸收目標＝build_tw_etf_b.py L119-125（21 檔 partial 回升 verified）；41 verified 組件就緒；fund.legacy=0（fallback 未觸發）；**status 升級語義待 Ivan 核准**；必須在 C 切換前
- ① tests：origin/main 35 檔，CI 點名 13 檔——**17 檔 py 無 CI 覆蓋**（僅本機）；路線＝先納入 CI（只加不減）→B/C 收尾時合併 etf_* 10 檔→規則移植 qa_gate（expected_checks_total=70 考古）；qa_gate.py L546 殘留引用仍待清
- 跨項：origin/main 013638bb（#48 已合併）；watchdog 觀察期至 ~12-14；4 個已合併任務 worktree 待清（/tmp/guardian、fee-backfill、p2-5b-fee-verify、phase-b-fee）；本地 main 落後 13 commits
- 順序建議：④→②（並行）→③→①

---
## 2026-12-07 MI_INDEX 定稿防護第一階段（3B-2B-5 前置②，本地 commit 466194a9 待核准）
- 官方定稿時間查證：data.gov.tw dataset 11549 僅承諾「每 1 日」，無供應時刻——**不得自訂 14:30**；防護採「日期保守」＝備援不採信今日（`_d > _today_d` → `>=`），今日行情等隔日班次
- fetch_data.py L626-650：+8 行（註解＋>=＋LOG.warn 留跳過原因）；零資料格式/冪等/stale gate 變更
- 測試 13 項（tests/test_mi_index_freshness_guard.py）：日期掃描＝源碼字面提取片段 exec（測真碼）；_mi_index_rows＝真模組＋mock fetch_json；13/13＋標準 ignore 全套 518 passed＋known_errors 231/231＋qa_gate passed＋data/ SHA256 零變動
- ⚠️ 既有發現：①test_known_errors.py L1999 模組層 sys.exit→pytest 全套 INTERNALERROR（已知，標準跑法＝--ignore＋另跑）②test_etf_meta_preserve.py::test_06 本機失敗（斷言過時漂移：fee_source_url=None 欄位存在≠被補值；PRESERVE_FIELDS L274 實證不含）——該檔屬 17 檔無 CI 覆蓋，歸 ①任務處理
- worktree：/tmp/mi-index-guard（fix/mi-index-freshness-guard，未 push）

---
## 2026-12-07 MI_INDEX Guard 推送前最終驗收（commit 5e581f04，未 push）
- LOG 通用化（移除寫死 2454 事件敘述，保留日期＋原因）＋amend 單一集中提交：466194a9→5e581f04
- 日期掃描實跑展示：快照落後兩交易日（12-02）、12-03 缺→continue、12-04（今日）被 >= 擋→break 留紀錄不虛構 trade_date；12-03 有資料→短路採用（test_2b，防護不影響成功路徑）
- 測試品質：核心日期判斷＝源碼字面提取片段 exec（實際邏輯）；源碼斷言僅防退回
- 驗收：13/13＋518 passed（1 failed＝test_etf_meta_preserve::test_06 既有漂移歸①任務）＋231/231＋qa_gate passed＋SHA256 零變動
- ⚠️ 待 Ivan 決策：qa-gate.yml 是否加一行 `python3 tests/test_mi_index_freshness_guard.py`（一行同主題，CI 即驗證；不加則歸①任務）

---
## 2026-12-07 PR #49 合併（MI_INDEX 定稿防護，3B-2B-5 前置② 完成）
- merge commit efce0fd8；main qa-gate success（efce0fd8 completed）；單一 commit fc02a9b6（核心修正＋13 項測試＋qa-gate.yml 接線）
- 效果：14:01 班次/同日重跑不再把「今日」未定稿成交量寫入；今日行情隔日由正常快照或隔日備援補齊
- 統一資料品質核心計畫：Phase 0 完成 → Phase 1（品質規則唯讀盤點：fetch_data/ETF US fetchers/data_rules/schema_validator/qa_gate/watchdog 對照表）等核准
- 既有本機失敗（歸①任務）：test_etf_meta_preserve::test_06 斷言過時（fee_source_url=None 欄位存在≠補值）；test_known_errors L1999 模組層 sys.exit（pytest INTERNALERROR，標準跑法＝--ignore＋另跑）


---
## 2026-12-07 Phase 1 統一品質規則唯讀盤點（origin/main efce0fd8，零修改）
- 呼叫鏈實證：data_rules.validate_snapshot 被 qa_gate L494/mklab_db_quality L637 呼叫（48 規則聚合）；watchdog 對 data_rules/snapshot_completeness 零引用（七不變量獨立實作，時點不同非純重複）
- 四大重複：meta.count 三處／日期解析工具三處（date_utils.py 已存在但零引用）／重複代碼強度不一／舊資料保護四份分散
- 六大缺口：volume_sanity 無／TPEX 採信未防護（L676 14:01）／REQUIRED 無直接測試／P0-2 無直接測試／US 未入 validate_snapshot／qa_gate L546 殘留
- 14 條規則對照表＋Phase 2 四批最小方案（pre_write_check+protect_existing→meta.count 單一→volume/TPEX 採信宣告→US 對接）——meta.count 動 watchdog 應待觀察期（~12-14）後


---
## 2026-12-07 Phase 2 第一批設計審查（origin/main efce0fd8，零修改）
- **架構決策：不新增檔案**——mklab_db_quality.py 已存在（P2-5B），第一批只新增 pre_write_check()/protect_existing() 兩協調函式；規則擁有者=data_rules（48 規則零複製）；協調者=mklab_db_quality；部署前=qa_gate；事後監控=watchdog
- pre_write_check 簽名：(market, incoming, trade_date, source_status, prev_snapshot, source_rules, mode, existing)→{verdict: PASS/WARNING/BLOCK/ERROR, blocked, warnings, issues, details, state_updated}；MI_INDEX 今日禁令由 TW 來源顯式傳入（source_rules），核心不硬套
- protect_existing **兩層分離**：記錄級保護共用（日期倒退/來源失敗沿用/空集合阻擋）＋欄位級繼承來源端保留（roe/roa/eps=欄位所有權非保護；停牌 null=語意不得被 prev 覆蓋；market_cap 不補 0）——P0-2 TPEX_KEEP_TYPES 過濾由呼叫端傳 keep_types
- Phase 1 修正：date_utils.py 已被 append_prices L45 接入（未接入的是 fetch_data/watchdog）
- 第一批範圍：mklab_db_quality（+2 函式純新增）＋fetch_data（snapshot_completeness 呼叫點替換，原函式保留 parity 並行）＋test_mklab_db_quality（+22 項）；parity 六維（verdict/決策/stale/欄位/序列化逐字元）


---
## 2026-12-07 Phase 2 Batch 1 設計審查修訂 v2（六項問題修正）
1. **撤回 mklab_db_quality.py 建議**——巡檢（批處+state）與寫入前（流量+無 state）模式不匹配；pre_write_check/protect_existing 改放 **data_rules.py**（純函式集、fetch_data L34 既有 import、qa_gate 同源）
2. validate_snapshot 實簽名＝吃 doc dict（L566 stocks_doc.get("stocks")）——pre_write_check 內部組裝 {"stocks": incoming, "meta": {"as_of": ...}}；**本批限定 TW**；snapshot_completeness 需搬移至 data_rules（防循環 import）
3. REQUIRED 五欄位真相＝_strip_row_nulls（L519-530）**序列化白名單非驗證**；「缺任一 BLOCK DEPLOY」是 qa_gate 端；六狀態對應：ETL 端缺欄位存在性/空字串/格式錯誤三項＝缺口（格式錯誤與停牌同為 null 不可區分＝語義縫）
4. protect_existing 縮小＝記錄級三情境（日期倒退/來源失敗沿用/空集合）；欄位繼承/停牌 null/Manifest/Schema/Coverage 全留原模組；keep_types 呼叫端傳
5. 兩種舊日期保護分離：stale gate L650-657（快照<history 最新→exit 2 中止班次）vs 覆蓋保護 L1125-1131（stocks.json 比本次新→跳過寫入流程繼續）——目的/對象/後果不同不抽共用
6. parity baseline 凍結：efce0fd8 實碼產生 expected_*.json 於實作前凍結；六組案例 C1-C6；結構化比較（LOG 時間戳/stats 動態排除）
- 結論 READY FOR IMPLEMENTATION REVIEW（未獲實作授權，停止等待）


---
## 2026-12-07 Phase 2 Batch 1 設計修訂 v3（三項 P0）
- **P0-1**：protect_existing 移除日期保護（prev_asof/skip_write 分支全刪）——與修正 5 矛盾消除；日期保護完全留 fetch_data.py L1125-1131 原位
- **P0-2**：TPEX 子集專用化——參數逐項對應實碼五要素（incoming_tpex/tpex_raw_count/prev_tpex/keep_types/tpex_min_raw=300/min_ratio=0.8）；80% 只比較有效 TPEX 對有效 TPEX（不得傳整份 TW 快照）；carry_prev 只替換上櫃子集（L1009 all_stocks=stocks+tpex_stocks 上市照寫）
- **P0-3**：pre_write_check 10 項 verdict 映射表＋5 步執行順序（結構預檢先行——validate_snapshot L582 直接索引 s["sym"] 缺 sym 會 KeyError）；completeness.issues 不得忽略（重複/無效→BLOCK；TWSE 主源失敗單獨→WARNING 沿用語義）；最嚴格者勝
- 結論 READY FOR IMPLEMENTATION REVIEW（未獲實作授權，停止等待）


---
## 2026-12-07 Phase 2 Batch 1 設計修訂 v4｜最終實作契約
- **V4-1 ERROR/BLOCK 雙軌**：資料品質問題→BLOCK（阻止寫入）；程式例外→ERROR＋exception{type,message,traceback}（fail-closed 修 bug 訊號）——同一 ERROR 名稱不得雙義；回傳結構新增 exception 欄
- **V4-2 completeness.issues 逐項表**（L484-496 五產生點）：無當日記錄/重複代碼/無效紀錄（缺 name 可達面）→BLOCK；TWSE 主源失敗→WARNING（沿用）；blocked/warnings 陣列各自歸級——issues 與 blocked 兩列表原樣保留不重複計入
- **V4-3 TPEX 分類一致性契約**：incoming_tpex/prev_tpex 皆經同一 classify_security＋TPEX_KEEP_TYPES 過濾（呼叫端責任）；protect_existing 不重分類；簽名層面已限制不得傳整份 TW 快照
- **V4-4 C5 拆分**：C5a history 保護（L650-657 exit 2 中止班次）／C5b meta.as_of（L1125-1131 跳過覆蓋續跑）——互不取代、互不觸發實證要求
- 結論 READY FOR IMPLEMENTATION REVIEW（未獲實作授權，停止等待）


---
## 2026-12-07 Phase 2 Batch 1 設計修訂 v5｜最終契約
- **P0-1 兩函式拆開**：protect_existing 由 fetch_data 在 TPEX 合併前（L993 原位）獨立呼叫（incoming_tpex/tpex_raw_count/prev_tpex/tpex_min_raw/min_ratio）→carry_rows 併入 all_stocks；pre_write_check 驗「最終組裝快照」（protect_result 傳入僅供 verdict 映射）——呼叫順序：TPEX 流程→protect_existing→合併→pre_write_check→寫入決策
- **P0-2 TWSE 失敗五情境**：①備援成功+分類>0→WARNING（issue 明示）②主源+備援均敗→BLOCK（上市=0）③上市個股缺→BLOCK④上市 ETF 缺→BLOCK⑤個別停牌→資料內語義——**fetch_data 無 TWSE 整批沿用機制（虛構已移除；沿用僅 TPEX）**
- **P0-3 comp.ok**：ok=not blocked and not issues 含 TWSE 訊息——**不得單獨作 BLOCK**；分開處理三列表逐項映射；搬移保持 ok 原行為
- **P1-1 例外契約**：三函式各自 try/except→ERROR＋exception{type,message,traceback}（fail-closed）——不得降級 WARNING
- **P1-2 keep_types 移除**：分類完全由呼叫端（fetch_data）；protect_existing 只管原始筆數/有效筆數/80%/carry_rows
- 結論 READY FOR IMPLEMENTATION REVIEW（未獲實作授權，停止等待）


---
## 2026-12-07 Phase 2 Batch 1 設計修訂 v6｜最終契約
- **P0-1 source_status 加 MI_INDEX 欄**：{TWSE,TPEX,MI_INDEX}——主源失敗歸 WARNING 三條件（備援成功＋有效當日上市資料＋分類達標）；備援失敗/分類不完整→BLOCK；不得以 TWSE=False 單獨判 WARNING；MI_INDEX 今日禁令/日期規則/採信政策原樣不動
- **P0-2 回傳契約統一**：{ok, carry_prev, carry_rows, reason}——carry_prev=是否實際啟用沿用；carry_prev=True＋carry_rows=[]（沿用失敗）＝BLOCK 不得當空清單照寫；pre_write_check 只讀結果不重跑 TPEX 判斷
- **P1-1 三函式例外統一表**：三函式 try/except→ERROR＋exception{type,message,traceback}；例外後一律不寫入；protect_existing 例外→呼叫端 fail-closed 不得默認 carry_rows=[] 續跑
- **測試矩陣 T1-T7**：備援成敗矩陣＋三函式例外＋carry_prev 正常；確認 BLOCK/ERROR 不寫、WARNING 寫、carry 不影響上市、日期保護不變
- 結論 READY FOR IMPLEMENTATION REVIEW（未獲實作授權，停止等待）


---
## 2026-12-07 Phase 2 Batch 1 設計修訂 v7｜最終設計（READY FOR FINAL DESIGN REVIEW）
- **P0-1 MI_INDEX 語義修正**：實碼核對 L582-592（TWSE 失敗/空→LOG.finish(False)+return 中止，到不了 pwc）＋L626-650（MI_INDEX=快照滯後日期備援，主源成功後才執行）——撤銷 v6「主源失敗備援→WARNING」虛構設計；source_status 改 tpex_ok+date_fallback_used 兩參數（內部轉換為 completeness {'TWSE':True,'TPEX':tpex_ok}——TWSE 恒 True 契約＋轉換位置明示；L495-496 TWSE issue 分支保留但不可達）
- **P0-2 TPEX 無前次政策**：carry_prev=「實際有前次資料被沿用」（非沿用嘗試）；三狀態表（通過/沿用 stale/無前次→WARNING 不 BLOCK）——撤銷 v6 沿用失敗 BLOCK（偷偷新增政策）；verbatim 標記「行為等價重構，非新增缺失阻擋政策」
- **P1 例外責任表統一**：protect_existing 否/向上拋出/fetch_data 捕捉停止；snapshot_completeness 否/向上拋出/pwc 捕捉；pwc 是/ERROR+exception/fetch_data 停止寫入——不得出現「捕捉後回傳正常空清單」路徑
- **測試矩陣 v7**：T1 移除改 T1a/T1b（原有中止/休市）＋T3/T3b（日期備援未採/採用）＋T4/T4a/T4b（TPEX 三態）＋T5/T6/T7（例外按新責任分工）——全部基於 efce0fd8 既有行為，無需修改政策
- 結論 READY FOR FINAL DESIGN REVIEW（≠實作授權，停止等待）


---
## 2026-12-07 每日報告部署 404 誤報修正（PR 候選，未推送）
- 根因：GITHUB_TOKEN 無 pages:read→/pages/builds/latest 404（匿名也 404 實證）——telegram_report.py 舊邏輯「查不到=不正常」誤報（網站實際全 200、builds 全 built）
- 選項 C（Ivan 核准）：主判定=公開網站 HEAD（_head_site，零權限）＋補充 Pages API（無權限標 N/A 不反轉）＋daily-update.yml permissions 加 pages: read（唯讀短效 token 不外流——已向 Ivan 說明 fork 安全性）
- 分支 fix/pages-report-404（worktree /tmp/pages-report-check）commit 9b92a6fa；unittest 51/51（+D1-D7）、known_errors 231/231、database_audit 27/27、etf_holdings_dates 6/6、etf_holdings 30/30、qa_gate allow_deploy=True、data/ 零變動
- 教訓：pytest 整套收集會炸（test_etf_holdings 等 6 檔是腳本式 main()）——回歸照 qa-gate.yml 逐檔直跑；「發布結果/GitHub Pages 兩行共用同一變數」是複寫錯誤模式，同變數多行輸出要分離語義

- **Push 後驗證**：PR #51 建立（gh pr create 可用，舊 403 記錄過時）；qa-gate PR 觸發 run 47819870511 **success**（qa-gate.yml L18 pull_request 實證——舊「PR 無 checks」記錄過時）；等 Ivan 合併


---
## 2026-12-08 PR #59 合併後 VPS 部署與 Cronjob 驗證（唯讀）
- **VPS 落後 58 commits（FAIL）**：HEAD=c9a7cef9（12-06 21:02 台北）無 775c6506（PR #59）——**連 PR #48 watchdog 初版都沒有**（Guardian 7fb5d6874 在 VPS HEAD 之後合入）；scripts/ 無 mklab_watchdog.py；untracked 僅 2 檔無衝突
- Cronjob ad9ad91a1c40：mklab_staleness_watch.sh（線上 JSON+staleness_check.py，不依賴 repo watchdog）30 2 * * *，近三次全 ok
- PR #59 程式驗證（origin/main 實碼）：ZoneInfo/taipei_today×7/無裸 today/analyse 注入/resume_date_missed L83+L342——全過；test_mklab_watchdog 104/104；watchdog --mode check exit 0
- 時區：TZ=UTC 強制下 taipei_today 仍回台北日（不依賴系統）；as_of=12-07 落後 1 天 ✓；**修正認知：VPS 系統時區實為 +0800 非 UTC**
- 0053：資料完整（1拆8/12-08 pending），四情境模擬全過，現況 ℹ️ 資訊級不誤報；2431：main 無復牌資料（ratio=null/resume_date=null，等 PR #58）
- 風險：12-08 15:00 後 0053 無程序升級 DATA_ERROR（VPS 未部署）——建議 pull（等授權）


---
## 2026-12-08 VPS Watchdog 正式接管設計（唯讀盤點，未動工）
- **新 watchdog＝三套舊程式單檔整合**（staleness_watch.sh 的 curl/Exit 契約→fetch_online_snapshot＋staleness_check v3 七不變量→analyse 原樣移植（11 標記全在）＋quality_sentinel（workday_gap L388/SELFHEAL 雙閘））——「行為逐項保留，判斷不刪減不放寬」
- 功能對照 10 項全 VERIFIED；Telegram 純 stdout 由 Cronjob deliver（同舊制）；自癒停用雙閘
- 重疊標記：22:00 哨兵 cron（workday_gap 重疊但含自癒評估）＋21:55 同步班——本階段保留不動（12-11 評估排程已案）
- 接管設計：唯一修改＝/root/.hermes/scripts/mklal_staleness_watch.sh wrapper 一行（exec watchdog --mode check）；Cronjob 本體零改動；舊 check.py 保留回退
- 0053 analyse 層級四情境：14:59 OK／15:01 DATA_ERROR／12-09 DATA_ERROR／有新行情 OK——全過
- 建議：今天先 pull（0053 15:00 硬時限）→PR #58 合併後二次 pull；等授權


---
## 2026-12-08 VPS Watchdog 正式接管完成（Ivan 授權執行）
- git pull --ff-only：c9a7cef9→**1627b6ce7**（與 GitHub main 一致，0 behind/0 ahead——main 含 PR #59＋ETF NAV retry）；工作樹僅既有 2 untracked
- 驗證：test_mklab_watchdog **104/104**｜qa_gate **allow_deploy=True**
- wrapper 切換：mklab_staleness_watch.sh→exec watchdog --mode check（備份 .bak-20261208；切換後 exit 0 新格式輸出正常）
- Cronjob ad9ad91a1c40 原設定維持（02:30/deliver=origin）；明晚起由新版 watchdog 執行
- 0053 15:01 特別驗收：一次性背景作業（proc_b91e655f8f3e，15:02 自動 check＋Telegram 回報，persist_on_release）
- 回退：wrapper 恢復 .bak 即時生效；舊 staleness_check.py 保留

- **0053 15:02 特別驗收 PASS**：實際線上資料仍無新行情→watchdog 正確升級 DATA_ERROR（exit 1，❌ 已到預定復牌日仍無新行情 0053）；2431 ℹ️ 不誤報；NEEDS_REVIEW 7 檔正常——復牌防護在 VPS 正式生效

- **3 天正式觀察期開始（12-09~12-11）**：02:30 cron 自動執行＋02:40 觀察程序（proc_e98bda838c3f，persist 3 天）每日回報（cron 結果/0053/DATA_ERROR/誤報判讀）；12-11 三天總結；異常即時告警

- **Phase 0 雙 AI 盤點（12-08，唯讀）**：Hermes v0.23.6/nvidia；API Server/MCP server/Webhook 全 NOT AVAILABLE（mcp-serve 需裝 plugin、webhook 未啟用）；**RAM 1.9GB gateway 佔 52%——只能加輕量協調**；gh 可建 PR（#51）；worktree 殘留 9 個；方案 A webhook 先行→B MCP 後續；報告 cron/output/MKLAB_DUAL_AGENT_PHASE0_AUDIT.md

- **PR #65 部署前驗收（12-08 唯讀）**：main=66799398 vs VPS=1627b6ce7 behind 34/ahead 0；PR 內容=ETF 新上市成熟度共用契約（data_rules.classify_new_listing_market_data+listing_date_eligible）+watchdog/database_audit 導入+build_tw_etf_b 動態母體（⑦集合一致性）；Pages build=66799398 已反映；VPS 依賴檔全在位（schema_validator@skills/data）——安全部署條件具備，等批准 pull+重跑測試

- **PR #65 VPS 同步+部署後驗收 PASS（12-08，Ivan 授權）**：1627b6ce7→667993986（ff，0/0）；測試：PR65 四項 54 passed＋watchdog 104/104＋known_errors 231/231＋database_audit 33/33（+6）＋etf_holdings_dates 6/6＋mi_index OK＋qa_gate allow_deploy=True；六分類（GRACE=5/WINDOW=60+官方證據）9 情境+5 邊界全過；動態母體 ⑦+U尾六檔+0050 費率在位；untracked 2 檔保留；零資料更新觸發；觀察期 12-09~11（新增加成熟度/母體檢查項）

- **PR 上線推進（12-08）**：#64 Draft→Ready（QA comment 7517043201；override=摩根，官方公告待 maintainer 核對）；#50 基底更新 0f3700ff→6906f5461（merge main 零衝突，data_rules 含 #65+protect_existing 共存，comment 7517527596）；#58 0053=12-09 班次入庫預期；#54 根因證實（UTC 混用，MI_INDEX 12/07 stat=OK 1395 檔）；#56 設計意見已給；#61 維持暫緩。known_errors 230=條件式動態項（非退化）

- **PR #64 最終核對（12-08 晚）**：官方公告 6 路線全 NOT VERIFIED（openapi/CSV/ISIN/新上市專區/MOPS 瀏覽器）→**暫緩合併**（按指令誠實標記）；回歸 7 例+摩根零洩漏 PASS；QA 重跑全過；等 Ivan 核對公告。#50 依條件停步（等 #64 合併）；#54 修正動工待授權

- **PR #64 官方證據 VERIFIED（12-08 晚）**：TWSE 公告臺證商字第 1152503440 號（115/12/07）——經理公司=摩根證券投資信託股份有限公司（統編 86385124，兩檔同傘型「摩根收益傘型」）；00421A=主動摩根日本鑫收（ISIN TW00000421A9）、00422A=主動摩根歐洲鑫收（TW00000422A7）；上市日 2026-12-09；override 逐字一致——**可合併**（comment 7518203419）；關鍵路線=TWSE 公告 API rwd/zh/announcement/announcement（12/07-08 區間+瀏覽器 detail 頁全文）

- **#64 接續任務停止（12-08 深夜）**：PR #64 仍 OPEN 未合併（mergeCommit=null、main 無 ISSUER_OVERRIDES）——依指令停止條件不進入 #50 第二步；#50 基底 6906f5461 已就緒；12-09 監控（0053+00421A/00422A）由觀察程序自動執行；等 Ivan 合併 #64 後接續

- **#64 已合併（7afb1a62，12-08T13:34Z）→ #50 最終驗收 PASS（12-08 晚）**：#50 HEAD 6906f5461→27dfcdf70cfd（merge main 零衝突）；八項整合+額外 5 項全過；QA：schema 15/A1 19/A2 21/watchdog 104/db_audit 64/known_errors 230/holdings 6/data_rules 60/qa_gate True；報告 comment 7518897945；Ready for Review；等 Ivan 合併 #50→3 天觀察

- **PR #50 已合併（892140eb，12-08T13:53Z）→ 合併後驗收+觀察啟動（12-08 深夜）**：main=892140eb（#64+#65+#50 三契約共存實碼確認）；Pages built@892140eb；**VPS 落後 19（未授權 pull——低風險：寫入在 Actions 端已受 gate 保護，VPS watchdog 唯讀零差異）**；觀察程序 v2（proc_878c165181a6）12-09~11 每日 02:40（新增 00421A/00422A 收錄/Pages/QA-run/as_of 檢查）；等 Ivan 批准 VPS pull

- **PR #50 VPS 同步完成（12-08 深夜，Ivan 授權）**：667993986→892140eb（ff，0/0）；測試全過（pytest 批次 159＋db_audit 64＋known_errors 231（動態+1）＋holdings 6＋data_rules 71）＋qa_gate True；untracked 保留；觀察期繼續（v2 程序，12-09~11）；**部署鏈全綠：main=Pages=VPS=892140eb**

- **12-09 觀察 D1＋Ivan 兩問（09:5x）**：①「落後 2 天」＝02:30 時點真實（12-08 晚班 17:32 failure→12-08 行情未入庫），補跑班 05:47/07:55/09:04/09:20 自癒——09:45 線上 as_of=12-08、**0053 復牌入庫 24.96 active（❌ 解除）**✓；晚班 failure 根因待查（run 48165736581）②日經 20d 缺＝系統性（21 檔只有 FTSE 有 chg_20d）——根因 fetch_data L1290 period="1mo" 不足 21 交易日（日本假日+yfinance 洞），FTSE 唯一達標——既有缺口非 PR 回歸，修正（2mo/3mo）待授權

- **PR #67 建立（12-09 10:0x，Ivan 授權）**：fix/global-index-20d-window（8d8a625bd，基底 ddd598b66）——fetch_data fetch_one period 1mo→3mo（chg_20d 需≥21 交易日，1mo 月初不足）＋新測試 3 案；QA 全過＋qa_gate True；揭露：test_phase_a1 test_01 硬編碼 370 vs 實際 373（00421A/00422A/009830 已收錄）既有失敗+qa-gate.yml 不含 phase_a1（盲點）；12-08 晚班 failure 根因=PR #66 已修（holdings 部分成功不中止）；等 Ivan 合併 #67

- **ETF 三問實查（12-09 10:2x）**：①B 尾 chg_1m 95% 有值（5 檔=0 真值）——缺的是 6m/1y（93% null）——根因=B 尾快照自 2026-07-09（62 筆 vs 股票 328）；②history 涵蓋 2025-08-01~12-07（328 交易日/16.4 月）——chg_1y 只有 ≥1 年標的可算（B 尾不能）；③3 年需回補 20 個月（MI_INDEX 指定日逐日 ~500 請求可行）+CHG_PERIODS 加 chg_3y+LOOKBACK 780+前端——⚠️ 未含息揭露（債券月配失真）；方案 A（B 尾回補至 2025-08）/B（3 年回補）/C 依序——待 Ivan 選

- **方案 A 執行翻轉（12-09 10:5x）**：B 尾 99 檔是上櫃 TPEx（source=TPEX）；87 檔上市 2 年+（1y 可解鎖 89 檔）；根因=低流動性零成交（MI_INDEX/STOCK_DAY 無資料——2025-08 整月 B 尾僅 13 檔有成交）+TPEx 當日端點無歷史參數+新版官網 SPA；**A5=yfinance 驗證成功**（00679B.TWO 727 筆 3 年日線）——bfill 檔+compute_indicators 合併設計草案已提，等 Ivan 決策（非官方備援進計算鏈 vs 官方源續挖 vs 接受 null）

- **A5 完成（12-09 11:2x，Ivan 同意）**：bfill 102 檔 yfinance 3 年日線（etf-price-history-bfill.json 標記非官方）→kline 前插（官方列優先）→compute_indicators 加 chg_3y（1095）→B 尾 chg_6m 93%→3% 空、chg_1y 93%→6%、chg_2y 14% 空（上市晚）、chg_3y 明天起自然有值（序列差 2 天）；誠信：bfill vs TPEx 60 點 0 誤差>1%；本地 commit 25e01f78a 未 push；官方 TPEx 歷史端點未破解（SPA）——家用 IP CSV 為備選；等 push 授權

- **A5 上線（12-09 12:4x）**：main=2a9b8bc68（qa-gate+pages 全綠）——B 尾 102 檔 chg_6m/1y/2y 已上網站（線上實查 00679B 6m=+2.2/1y=+1.72）；過程：首次 push 86cd689e 紅燈（bfill 13 檔前導同價未 strip＋rebase 蓋掉 stocks.json 12-08 版）→修復 rebase 續推綠燈；force-with-lease 被 protected branch 拒（準則一致）改 rebase；chg_3y 預寫 12-11 自然有值；臨時腳本已刪；二期=前端接 chg_3y

- **PR #68 建立＋PR #67 基底更新（12-09 13:0x，Ivan 授權）**：#68=fix/phase-a1-dynamic-population（60ab771dd）——test_01 母體斷言動態化（370→len(etf-meta)，防新上市/下市假警報）+qa-gate.yml 補 phase_a1（CI 盲點）+qa_gate _BUDGETS 登記 bfill 2574KB；QA 全綠。#67 基底 merge 2a9b8bc68→901bfe364（known_errors 231/231+qa_gate True）+PR 說明更新（test_01 揭露項已由 #68 修）；兩 PR 無檔案衝突，等 Ivan 合併

- **PR #67 第二輪補強（12-09 13:3x，Ivan 指令）**：HEAD 2b8aa9ead——①calc_chg_20d 抽正式函式（fetch_one 呼叫＋測試直接驗證，刪複製公式）②mock yfinance 6 案（3mo/1d 參數+fallback_yf+全 NaN+窗口不足 graceful degradation——不連真實 Yahoo）③build()/macro 失敗分支補 chg_20d None（結構一致）；測試 3→18 案全 OK；回歸全綠（231/231+140+64）qa_gate True；一次提交；PR 摘要已留

- **PR #67 文件整理完成（12-09 14:0x，Ivan 指令）**：HEAD 0644c8279——macro 註解 1mo→3mo 統一（一行，邏輯零改動）；PR 描述重寫（18 passed/calc_chg_20d/mock/fallback/qa_gate=True/**預期效果正確表述：3mo 是窗口非保證，來源不足允許 null**）；CI qa-gate success @ 0644c8279；等 Ivan 合併

- **PR #67 合併（12-09 14:0x，Ivan 授權）**：merge commit 4a213ab5c——日經 20d 修正上線（3mo 窗口+calc_chg_20d 正式函式+mock 測試 18 案+失敗分支結構一致）；main CI 全綠（qa-gate+pages）；VPS ff-only 同步至 4a213ab5c；驗收點=下次 indices 班後查 chg_20d 分布（多數應解鎖，個別 null=來源不足正常）

- **PR #68 補強完成（12-09 14:5x，Ivan 指令）**：HEAD 67af2158b（含 merge main 4a213ab5c 同步 #67）——test_01 去 or 鏈模糊 fallback（etfs 存在/list/非空/直接取長度）+代碼集合直比；新增 DynamicPopulationTests 6 案（新增+1/移除-1/不同步抓到/重複攔截/空母體失敗/SHA256 一致——隔離 fixture）；揭露 build_status 四來源聯集補位行為；bfill 預算確認合理；phase_a1 19→25 案全 OK；qa_gate --gate passed；data SHA 與 main 一致；CI success；等 Ivan 合併

- **PR #68 合併（12-09 14:4x，Ivan 同意）**：merge commit 023160a9c——動態母體測試+phase_a1 進 CI 上線；main CI 全綠；VPS ff-only 同步；今日累積 #67+#68 兩 PR；待辦=觀察期/chg_20d 驗收/chg_3y 前端二期

- **PR #70 建立（12-09 15:5x，Ivan 需求）**：industry 成分股績效表漲跌欄位（1D/5D/20D/60D/180D/YTD/1Y/3Y）——HEAD 06aeb05b3（feat 27820f96f＋merge main 154f42fdc＋重算）；口徑：5D/20D/60D/180D 交易日（calc_chg_td 與 indices chg_20d 同）、YTD 資料最新年 1/1、1Y/3Y 日曆天沿用；覆蓋 5D/20D/YTD 100%/60D 99%/180D 95%/3Y 12-11 起；stocks.json 1277KB（預算餘裕 23KB⚠️）；測試全綠 qa_gate passed；等 Ivan 合併

- **PR #70 第二輪補強（12-09 16:4x，Ivan 指令）**：HEAD 9a2a0dbe1——①刪 ytd 重複定義（既有 L132 生效中）＋新增 chg1y label '1Y'（既有 chg_1y '年漲跌%' 留 screener）②known_errors +13 項（calc_chg_td/calc_ytd 正式函式直測 9 條件+K 線一致性）231→244 全 PASS ③覆蓋率重核 1461 檔（1D 93%/5D 99.8%/20D 99.2%/60D 98.4%/180D 94.3%/YTD 99.8%/1Y 93.1%/3Y 0.5%）④極端值 5 檔 K 線重現 100% 一致（還原價正確，真實行情保留）⑤瀏覽器實看 15 欄/分頁/排序/null/手機 390px/screener 回歸全過；qa_gate passed；PR 報告已留；**PASS** 等 Ivan 驗收

- **PR #70 最終驗收（12-09 17:0x，Ivan 指令，唯讀）**：**PASS 建議合併**——A-1 新增 3 檔=00421A/00422A/009830（新上市 ETF，TWSE 班次自然收錄，產業統計母體條件排除 etf 零影響）；A-2 第 13 項測試=K 線重算一致性 check（2883/2330/2454，_cimod 正式函式，PASS）；Diff 5 檔皆預期、無重複定義（calc_chg_td/calc_ytd 各 1、ytd 註冊 0）、mergeable MERGEABLE、qa-gate workflow 只觸發 main（PR 無 CI=設計預期）、本地 QA 全過；PR 報告已留；**等 Ivan 明確同意合併**

- **PR #70 合併（12-09 17:3x，Ivan 同意）**：merge commit eb523b9d9——industry 漲跌欄位上線（1D/5D/20D/60D/180D/YTD/1Y/3Y＋交易日口徑 calc_chg_td/calc_ytd）；main CI 全綠（qa-gate+pages）；VPS ff-only 同步；今日累積 #67/#68/#70 三 PR；後續觀察=chg_3y 12-11 起有值、stocks.json 1277KB 餘裕 23KB、觀察期 12-09~11

- **1D/1Y 排序失效修復（12-09 18:1x，Ivan 實測回報）**：main 4792d9ab9——根因=getVal 以 col.key||col.id 取值，自創 id（chg1d/chg1y）無對應資料鍵→排序值 undefined→靜默失效（顯示正常故難察覺）；修=COLUMNS 加 key:'chg'/'chg_1y'（一行×2，ind 欄先例）；瀏覽器實測 12 欄全過（點1排序+點2反向+箭頭）；screener 回歸正常；known_errors 244/244；CI 綠燈

- **Phase 0 唯讀盤點完成（12-09 19:0x，Ivan 指令）**：PASS——三套系統（個股交易日+日曆/產業日曆/美股 session）五種命名兩種口徑；180D→126D 遷移僅 3 檔（BLOCK=語意決策待 Ivan）；日經 20D transient 洞已自癒（實抓 60 筆可算）；kline 126D 資料足（54 檔短歷史維持 null）；報告存 wiki MKLAB_STOCK_RETURN_PERIOD_UNIFICATION_PHASE0_AUDIT.md；預估 2.5-3 天；等批准 Phase 1

- **Phase 1 完成（12-09 19:4x，Ivan 指令）**：compute_periods.py 單一來源（120D 取代 126D、180D 保留、新增 1Y=250/3Y=750/5Y=1250/10Y=2500 全交易日筆數）——Draft PR #71（feature/return-periods-single-source，HEAD 90298f312）；語意定案=chg_N%=(closes[-1]/closes[-N]-1)*100（含最新 N 筆，基準=第 N 筆——與 PR #67 的 -21 語意不同，Phase 2 切換）；test_return_periods 43/43（連假回溯/長期/異常/防禦/validate）；正式 JSON 與 main hash 一致；known_errors 244/244；qa_gate passed；等人工審查

- **PR #71 測試品質修正（12-09 20:0x，Ivan 唯讀審查回饋）**：cb2ed6825——移除 2 處 or True（歷史缺漏/停牌→真斷言+對照組）、YTD 重複改獨立情境（1/1-1/3 休市→基準 1/5＋baseline_date 追蹤）；45/45（+2）；known_errors 244/244；qa_gate passed；PR 描述同步更新

- **PR #71 最終驗收 PASS（12-09 20:2x，Ivan 唯讀審查指令）**：HEAD cb2ed6825（＝預期）——Diff 僅 2 檔、正式 JSON/前端/CI 零觸碰、週期定義 12 項實查全過、45/244/7/qa_gate 實跑全過、**GitHub CI qa-gate [success]@PR HEAD（更正：workflow 有 pull_request 觸發，PR 也有 CI 關卡）**；PASS 建議合併，等 Ivan 指示

- **PR #71 已合併（12-09 21:3x，Ivan 同意）**：main=dc873fbb7——Draft→ready→merge commit（#68/#70 慣例）；compute_periods.py（120D/180D 並存、1Y=250/3Y=750/5Y=1250/10Y=2500 全交易日筆數＋1D/YTD 特殊）+45 項測試進 main；CI 全綠（qa-gate/pages/telegram-notify）；正式 JSON 零變動（Phase 2 才接入）；等指示啟動 Phase 2

- **Phase 2 完成（12-09 22:1x，Ivan「執行下一步」）**：Draft PR #73（feature/return-periods-integration，e08f77475）——4 檔接入（indicators/industry/fetch_data 委派 cp＋_parse_date 雙格式修 kline 解析）＋2 檔重算（stocks.json 1301KB +chg_120d 1408/1461＋chg_1y=250 交易日口徑中位差 2.10%；industry.json +交易日欄+n_valid）；語意全站切換（第 N 筆含最新）；known_errors 246/246（契約測試更新＋預算 1330）；global_index_20d 19 OK；qa_gate ALLOW；indices 明班重算；等審查

- **PR #73 日期對齊修正（12-09 23:0x，Ivan 審查回饋）**：91c03b1fe——industry_eligible_members 正式函式（price>0+price_asof=as_of+kline 最新日=as_of，2431/6655/1725 排除）；CHG_TD_PERIODS 改 TRADING_DAY_PERIODS×_CHG_TD_LABELS 產生（5Y/10Y 不寫 JSON）；n_*＝真正參與數（口徑釐清：valid=chg 統計 vs n_5d=報酬統計，差集 4 檔全有效）；known_errors 263/263（+17）；CI 綠燈；等重新審查

- **PR #73 邊界修正（12-09 23:4x，Ivan 二輪審查）**：e4c4722ac——cp 新增 latest_valid_close/is_valid_price 公開介面（重用 _valid_closes 同源規則）；industry_eligible_members 改驗「最新有效收盤日」（rows[-1] 日期陷阱修復）；+11 邊界案（known_errors 274/274）；industry.json 防禦性重算（正式資料無此案例）；stocks.json 零變更；CI 綠燈；等三輪審查

- **PR #73 同日重複補強（12-10 00:0x，Ivan 三輪審查）**：638ca3653——_valid_closes 同日语意统一（最后出现无效=该日排除不回退；实现=无效也占位 seen[d]=None 后过滤）；唯读确认先行（正式资料 0/1462 同日重复、重算 industry.json 零差异仅时间戳已还原）；return_periods 52/52（+7）＋known_errors 277/277（+2）；stocks.json 零变更；CI 绿灯；等合并授权

- **PR #73 已合併＋Phase 3 完成（12-10 00:3x，Ivan 同意）**：#73 merge=bfd2e4551（main CI 全綠）；Phase 3=feature/return-periods-phase3（c5ac2b3db，Draft PR #74）——①indices 洞偵測（fetch_data chg_20d=None+close 有值→LOG.warn）②7835 快照漏日修復（TWSE 官方 11-03 補列，title 實證無撞號）③54 檔短歷史 API 實證分類（個股 11 檔=2026-07~10 真實新上市非收錄缺口——特力屋 2026-10-30 上市非 1997；結論=無需回補機制）④kline dict 契約陷阱（首版純 list 炸 load_kline_rows 已修）；known_errors 277/277；等審查 #74→Phase 4 前端

- **PR #74 洞偵測補強（12-10 01:1x，Ivan 審查）**：fd248aa85——洞偵測改三條件（is_valid_price+is_finite_number+chg_20d None）；筆數口徑改 cp._valid_closes_only 同源（Infinity 排除）；cp 加 is_finite_number 公開介面；global_index_20d 24 案（+5：三條件/洞場景/語意釘死）；data 零變更；7835 說明修正（重算差異明確化）；CI 綠燈；等合併授權

- **PR #74 描述整理（12-10 01:2x，Ivan）**：初版驗收標示＋19 OK→24/24＋「口徑值不變」刪除（7835 重算說明統一）；phase_a1/a2 PASS 格式統一；程式零變動（fd248aa85）；PASS 等合併授權

- **PR #74 已合併＋Phase 4 完成（12-10 02:0x，Ivan 同意）**：#74 merge=3c78cc10b；Phase 4=feature/frontend-cols-unification（40a9a0f57，Draft PR #75）——產業頁主表/熱力圖/火花線/成分股表全切交易日欄（5D~1Y，舊 w1 系停用 JSON 保留）；core COLUMNS +chg_120d/chg_ytd＋家族註解修正（250 交易日非日曆天）；美股表 +YTD；compare.html w1 保護釘死；screener_cols 15/15；瀏覽器實看通過；陷阱=8901 殘留舊伺服器吐舊檔＋script src 是 /mklab-stock/ 子路徑需 /root 掛載（8765）；等合併授權

- **PR #75 唯讀審查（12-10 02:3x，Ivan）**：A~H 全 PASS＋1 WARN（成分股表註解殘留「1Y/3Y 日曆天」過時說明——純文件非功能，待授權修正）；瀏覽器實證主表/成分股/熱力圖/美股 YTD（+30.69%）/手機 390 無爆版/10 欄無錯位；w1 三重保護驗證安全；CI 綠燈；判定 PASS 需補強 1 處註解；等授權

- **PR #75 註解修正（12-10 03:0x，Ivan 授權）**：e9b937d90——成分股表註解「1Y/3Y 日曆天」→交易日 250/750＋防回歸測試（screener_cols 16/16）；回復點 tag pre-op-p75-note-fix；data/compare 零變更；CI 綠燈；等合併授權

- **PR #75 已合併＋Phase 5 完成＝全案 Phase 0~6 完成（12-10 03:3x，Ivan 同意）**：#75 merge=34fcdf462（main CI 全綠）；Phase 5 驗證——①重算已由 12-09 班次完成（stocks as_of=12-08，chg_120d 1408/1461，chg_3y 7 檔誠信 null；industry n_120d 完整 chg_3y=None）②華南金 2880 前端 8 欄逐欄一致無錯位③金融保險 31 檔實看（分頁 4 頁）④體積 1301KB<WARN 1500（實碼預算 1500/2000，舊口語 1300 已過時）；全站交易日口徑單一來源上線完成

- **管理中心 drawer 卡住修正（12-10 04:0x，Ivan 回報）**：Draft PR #76（4784abb60，fix/drawer-bfcache-residue）——根因=bfcache/pageshow persisted 還原 DOM（DOMContentLoaded 不重跑，#72 修補攔不到）；修法=Drawer.init() 掛 pageshow persisted→close；驗證 persisted 關/正常不誤關；1 檔+8 行；⚠️ PR CI 紅=既有漂移（test_09 硬編碼 00989A 持股 63 筆，12-10 班次更新後實際 61——main 上也紅）；方案 A（跟隨 61）/B（自洽斷言不硬編碼，建議）待授權

- **test_09 方案 B 修正＋TW_B_SET_CONSISTENCY 地雷（12-10 04:3x，Ivan 授權方案 B）**：test_09 改自洽斷言（n>0/items_count==n/n_listed==n/src 標記/complete 保守 False——00989A 含美股單字元 'U' NYSE:U，CODE regex TWSE 慣例 ≥2 字元判不可識別——美股相容性後續議題）；15/15 ✓；⚠️ CI 揭露 main 既有地雷：00423A/00425A（12-10 新上市）已進 etf-nav.json 但 stocks/etf-meta/etf-holdings 母體未收錄→build_status 現算 375 vs meta 373→TW_B_SET_CONSISTENCY→daily-update 三連敗（00:15/00:35/01:07）；建議調查母體收錄流程，不放寬契約；等授權

- **daily-update #387/#388 三項 QA 失敗修正（12-10 05:3x，Ivan 授權）**：Draft PR #77（1c90fc59b，fix/daily-update-qa-failures，含 PR #76 修補 merge）——①2454 順序錯位（compute_indicators 在 build_kline 前→K 緿更新指標未重算→PR70 炸）＝workflow build_kline 提前；②6655/1725 硬編碼過時（12-10 已有行情）＝改資料事實驗證（synthetic 18 案保留、2431 過期實況驗證排除）；③build_status set 聯集污染（00423A/00425A NAV 班先到 meta 未收）＝meta 唯一母體＋orphan_sources 診斷＋test_01a；QA 278/278、52/52、15/15、22/22、ALLOW；data/compare 零變更；等審查合併

- **PR #77 合併＋VPS 同步驗收（12-10 上午，Ivan 指令）**：merge commit cc1fbe85a（qa-gate+github-pages workflow 均 success@02:11:53Z）；VPS ff-only 同步 9033543c2→cc1fbe85a（工作樹原停在 fix/daily-update-qa-failures@1c90fc59b＝PR 分支已全合併，checkout main 後 pull）；備份分支 backup/pre-sync-20261210@1c90fc59b；驗收：behind/ahead 0/0、0 modified、untracked 2 檔保留（P2_5B_IMPLEMENTATION_REPORT.md、docs/TAIWAN_OFFICIAL_DATA_SOURCES.md）、data/ 零異動；QA：phase_a2 23 OK、known_errors 278/278、etf_b_schema 15 passed、py/YAML 語法 OK、qa_gate ALLOW（allow_deploy=True）；判定 PASS。觀察：①pages/builds API 列表滯後（最新顯示 dc873fbb7）但 github-pages workflow run 已證 success——以 workflow run 為準；②發現進行中分支 fix/corporate-actions-2431-0053-main-20261210（0053 分割/2431 減資 finalize）其 qa-gate pull_request 紅（02:23，未合併，與本次無關）；③crontab 殘留一筆指向舊路徑 /root/Documents/mklab-stock 的週六 ROE/ROA 排程（非本次範圍）

- **共用模組化評估盤點完成＋P1~P3 待辦入列（12-10，Ivan「寫入待辦、寫入 handoff、擇日處理」）**：唯讀盤點全程（worktree@cc1fbe85a，origin/main 已至 82fbc747d #80，結構性結論不受影響；repo 零修改）。**待辦清單（等 Ivan 擇日指示，建議順序 P1→P2→P3，各階段獨立 PR 互不依賴）**：
  - **P1 測試白名單補齊**：20 個孤兒測試不在 qa-gate.yml（test_return_periods 52 案/test_global_index_20d 24 案/test_us_returns/test_us_valuation_fields/test_phase_b_fee_mapping/test_schema_validator_extensions/test_mklab_db_quality/test_telegram/test_etf_holdings 系/test_etf_meta_preserve* 系/test_etf_nav_fetch_retry/test_global_index_20d + 4 個事件型日期後綴 + 3 個 .js）——白名單制下 CI 不防回退
  - **P1 費率雙源收尾**：SSOT=tw-etf-fees.json，但 etf-fees.csv 仍被 4 檔引用（skills/data/fetch_etf_fees.py、skills/data/integrate_etf_extras.py、scripts/build_tw_etf_b.py、scripts/database_audit.py）
  - **P2 重複函式收斂**：compute_etf_fees 同一 wrapper 雙份（fetch_etf_meta.py L264／parse_etf_meta.py L197，真源=etf_fee_rules.compute_fee_fields）；load_kline 兩變體（backfill_futures_etf_history.py L163 dict 版／compute_indicators.py L74 rows 版語意不同）；抓取層 UA/retry 分散（fetch_official_fundamentals 8 處、fetch_etf_nav 3 處）——中期工程
  - **P2 同名異義測試檔**：test_etf_meta_preservation.py（U 尾六檔）vs test_etf_meta_preserve.py（fee_verified 欄位）——合併一檔兩 TestCase 或改名
  - **P3 文件歸檔（ARCHIVE.md 附錄制）**：docs/etf-audit/ 10 檔（ETF B 遷移歷史已完成）、docs/superpowers/plans/ 5 檔（2026-07~11 已執行完畢）、docs/design/ 與 docs/plans/ 各 1 檔（單檔目錄可上移）、根目錄 P2_5B_IMPLEMENTATION_REPORT.md（untracked）→ wiki 或歸檔
  - **不動清單（有明確理由）**：per-symbol 目錄（kline 1458/history 329/digest 63，效能例外）、data/schema/ 7 檔（標準做法）、indices 三檔（職責清晰）、etf-yield/shares/official/classified 小檔群（獨立管線＋預算登記制）、前端 15 頁（共用已抽 assets/js/ 6 模組）、etf-meta vs tw-etf-meta（schema 不同，僅建議加欄位互相指涉註記）

- **GitHub main 重同步（12-10 06:5x，Ivan「遠端為主」指令）**：cc1fbe85a→bec81728b（21 commits：#80/#84/#88/#89/#91 等，25 檔 +4755/-3785）；備份 backup/pre-resync-20261210@cc1fbe85a（backup/pre-sync-20261210 保留未覆蓋）；ff-only、驗收 behind/ahead 0/0、0 modified、untracked 2 檔保留；QA：known_errors 278/278、phase_a2 23 OK、etf_b_schema 16 passed（+1 新案）、workflows YAML OK、qa_gate ALLOW。**「本機較新」清查結果**：main 工作樹無較新內容（ahead=0 零 modified）；7 個舊分支（11-30~12-05）含未併入 main 提交，內容級核對後——readme-schedule-fix（README 17:30×6 已在 main）、agent-hermes-etf-fees-ssot（etf_fee_rules.py 已在 main，工作被後續遷移取代）＝非遺失；**兩個真實未上 main 項（僅存本機分支，等 Ivan 決策）**：①etf-meta-manual-ivan@028937d19＝12-03 Ivan 手動查詢資料 4 欄（official_url 34/dividend_freq 33/dividend_months 10/custodian 11，meta.manual_data_at=2026-12-03）——main 與本機 main 的 etf-meta.json 均無這些欄位（被每日管線重建洗掉，PRESERVE_FIELDS 只保護 fee_verified 三欄），分支上完整可救；②fix-digest-market-pollution@6cb1153e0 的資料部分＝data/digest/20261201.json 在 main 仍裝污染值 41252.01（正確 41540.04，歷史日 digest 管線不重生成）＋rss.xml 修正未進 main——程式碼防污染邏輯已在 main（L108 as_of 一致性），僅歷史資料檔未修

- **待辦工作上 GitHub Issues 看板（12-10 07:1x，Ivan 選定 B 方案）**：4 張 Issue 建立完成——**#93 [P1] 測試白名單補齊＋費率雙源收尾**、**#94 [P2] 重複函式收斂＋同名測試檔**、**#95 [P3] docs 文件歸檔**、**#96 [救援] etf-meta 手動 4 欄＋digest 12-01 修正（等決策）**，內容含實碼證據（檔案＋行號）與驗收條件；**狀態追蹤移轉：以 GitHub Issues 為準（open=待辦/closed=完成），wiki handoff 記錄摘要**。~~PAT 權限限制：labels 掛不上（addLabelsToLabelable 403）~~ **已解決（12-10，Ivan 補上 Fine-grained token 的 Issues Read and write 權限後重試成功）**——#93 [tech-debt]、#94 [tech-debt]、#95 [documentation]、#96 [question, tech-debt] 全部掛妥並實查驗證。qa-gate paths 不含 .md（文件變更不觸發 CI，已實查）；Pages workflow 對 main push 無 paths 過濾

- **PR #100 隔離環境完整資料庫稽核（12-10 17:2x+08，Ivan 指令，唯讀）**：Draft PR plan/database-gap-remediation（HEAD 92c3fb2a5，qa-gate pass）——隔離 worktree 跑 `database_audit.py --mode full`：✅ 成功（exit 0，寫入僅隔離副本，原子寫入 tmp→replace）；coverage 23 條目與提交版**完全一致**＋雙重跑可重現（剝時間戳後全等）。**gaps 60→59 消失 1 筆＝PR suspended 修復生效的證據**：決定性對照實驗＝origin/main 舊版 audit 程式重跑同份資料→60 gaps 完整重現（PARTIAL_SNAPSHOT 12-09: 1 stock+4 unknown），PR 新碼（09416eb8c suspended 排除僅最新快照日＋_etf_fee_symbols 讀 tw-etf-fees.json SSOT）→59。⚠️ 觀察：新碼 breakdown={stock:0,etf:0,unknown:4,total:4}——4 個 unknown_market 標的 12-09 仍缺但 emit 條件只看 etf/stock>0 不登記 gap（僅存 coverage extra）。60 筆分類：MISSING_DATASET_ENTRY 47（NAV/持股真缺）、SOURCE_UNAVAILABLE 5（global indices yfinance 下架）、SUSPENDED_NOT_APPLICABLE 3、MISSING 3（candidate）、PARTIAL_SNAPSHOT 1（重跑消失）、PARTIAL_KLINE_CANDIDATE 1（00682U 待 MI_INDEX 核實）；無重複鍵/>100%/負數；ETF 母體 meta 373=stocks.json 373 ✓、NAV/holdings 分母 366（排除 PRE_LISTING+suspended）。費率 SSOT ✓（程式只讀 tw-etf-fees.json funds=370，coverage 373/370=99.2%）。**程式問題 2 項**：①AUDIT_CUTOFF=2026-11-27 硬編碼過時（L25 無 CLI；資料已到 12-09，12 交易日未稽核；實證 tw-kline 98.38%→cutoff 12-09 為 100%，低估 1.62%）——最小修正=可推導+--cutoff 參數＋同步 test_database_audit 時間敏感斷言；②stocks.json 容量 95%（1,266,773/1,331,200B）接近 1300KB 上限——另案關注。報告已留 PR 評論（issuecomment-7581200856）；證據 /tmp/db-audit-100/（originals+run1/2/3/4+SHA256）；worktree 已清理；正式目錄零影響（僅原有 2 untracked）。⚠️ 系統時鐘教訓：VPS `date`=UTC（非記憶所載 +0800），wiki navigate 時間戳也是 UTC——跨時區對照一律顯式換算

- **PR #100 AUDIT_CUTOFF 動態化完成（12-10 18:0x+08，Ivan 授權）**：commit 6b44b06f5 已推 plan/database-gap-remediation（92c3fb2a5..6b44b06f5，非 force）——①移除硬編碼；resolve_cutoff=官方日曆推導最近已完成批次日（D 日批次隔曆日 06:00 定稿，原人工規則一般化；只依日曆+時鐘不讀資料檔）；②--cutoff CLI（驗證格式/交易日/未來/建置起點，無效 exit 2 不 fallback）；③單一 cutoff 契約（coverage/gaps/K 緿同變數；快照段改名 snap_stat_end）；④A6 新鮮度（DATA_STALE_BEYOND_CUTOFF P2＋CALENDAR_STALE_CANDIDATE P3，分母不縮短）；⑤交易日曆延伸 11-30~12-10 共 9 日（STOCK_DAY 2330 官方 12 月 8 日全相符+yfinance 同步）。測試+17 項=89/89 PASS；qa_gate ALLOW；CI pass@6b44b06f5。**關鍵修正前報告誤述**：前稱「延伸後 100%」是舊碼覆蓋率膨脹（cutoff>日曆末時 valid 數到 cutoff、expected 卡日曆末→valid>expected→100%，對帳鐵律案例）——真實=98.38%，missing 7,485 **全數 UNTRADED（官方未成交）**，12-09 應有 1,460 檔缺 13 檔全快照 close=null→真缺 0＝實質 100% ✓；新 gap 2431 UNTRADED_CANDIDATE（12-03/04/07 停牌待證實）。**發現呈現缺陷待授權**：tw-kline reconciliation 字串缺 UNTRADED 項（7,485=0+0+0+0 不對帳，應補＋UNTRADED n）。報告已留 PR（issuecomment-7582134570）；等審查不合併

- **PR #100 最終輪修正完成（12-10 18:5x+08，Ivan 授權）**：commit efbcc4b4f 已推（6b44b06f5..efbcc4b4f，2 檔 +99/−14）——①tw-kline reconciliation 補 UNTRADED 項＋抽出 kline_reconciliation() 純函式（五分類加總≠missing_total 即 raise，不可忽略差額）；②FULL_MISSING 改缺日數計入（原檔數單位使混合情境等式失效，當前資料 FULL=0 零影響）；③classify_kline_gap_date() 證據分級——close_null（快照有列 close=null，明確無成交）/snapshot_absent（快照無該標的列，MI_INDEX type=00 語義候選 2026-11-29 定案，維持 candidate）/整日快照缺失→位置分類（原碼誤列 UNTRADED 已修）/快照有成交→真缺；④coverage extra 增 untraded_evidence 分級計數。測試+9=98/98 PASS（固定日期）；qa_gate ALLOW；CI pass@efbcc4b4f。隔離 full audit：cutoff=12-09、expected 460,983/valid 453,498/missing 7,485/pct 98.38%、**reconciliation 等式 7,485=0+0+0+0+7,485 ✓**、證據分級 close_null 1,551/snapshot_absent 5,934（近八成缺席型——印證 MI_INDEX 語義）、gaps 60 與上輪完全一致（零新增零消失）、2431 UNTRADED_CANDIDATE 保留。報告已留 PR（issuecomment-7582813281）；正式目錄零覆寫；維持 Draft 等審查不合併

- **PR #100 治理補強完成（12-10 19:1x+08，Ivan 授權）**：commit c43fb8fe5 已推（efbcc4b4f..c43fb8fe5，2 檔 +86/−9）——UNTRADED 缺口納入 gaps.json 逐檔登錄：untraded_gap_entry() 一 symbol 一筆、evidence 分 close_null/snapshot_absent 兩級日期明細全量可追蹤、suspended 附加欄位標記（2431 一筆）、重複登錄即 raise、舊停牌專屬發射移除（不重複計數）。**gaps 60→344 筆**（UNTRADED_CANDIDATE 1→285、MISSING_DATASET_ENTRY 47/SOURCE_UNAVAILABLE 5/MISSING 3/SUSPENDED 3/PARTIAL_KLINE 1 不變）、gaps.json 23KB→504KB（_BUDGETS 無此檔條目不觸發警告）；coverage 剝時間戳與 efbcc4b4f **完全一致**（460,983/453,498/7,485/98.38%）；讀取端實查安全（status 頁 disposition+slice(0,100)、build_tw_etf_b 只計 status=open、mklab_db_quality 頂層鍵）。測試+9=107/107 PASS；qa_gate ALLOW；CI pass@c43fb8fe5。**PR body 已重寫為唯一有效驗收基準**（過時 11-27 cutoff/舊 CI #924/Pages #98/60 筆舊分類標示於歷史段）；留言 issuecomment-7583384527；正式目錄零覆寫；維持 Draft 等審查不合併

- **PR #100 最終審查文件修正（12-10 19:4x+08，Ivan 指令，僅 body）**：修正 UNTRADED 證據過度定性——移除「官方未成交日／真缺 0 筆／K 緿實質覆蓋率 100%」斷言（grep 殘留 0）與 close_null「明確無成交」措辭；改為唯一有效說法＝K 線稽核結果（cutoff 12-09/460,983/453,498/7,485/98.38%/reconciliation 等式）＋UNTRADED 證據分類表（close_null 1,551/snapshot_absent 5,934/合計 7,485 尚待官方逐日核實）＋重要限制（close_null≠官方無成交證據、snapshot_absent 不排除快照不完整、MI_INDEX type=00 僅判斷線索、兩類維持 candidate、不得宣稱真缺 0／實質覆蓋率 100%／不得自動升級）。**零 commit 零 CI 觸發**（僅 gh pr edit body）、HEAD 仍 c43fb8fe5、Draft/OPEN 不變、程式與正式資料零修改。等人工最終審查與合併授權

- **PR #100 已合併（12-10 11:44Z，Ivan）**：merge 2f80a452a；main=35a32e821（+daily audit commit）。三輪治理（cutoff 動態化/UNTRADED 登錄/文件定性修正）全數落地 main
- **PR #101 唯讀審查完成（12-10 19:5x+08，Ivan 指令，僅第一二階段）**：Draft plan/database-gap-batch2-3 @ 845684e65——**純計畫文件 PR**（僅 docs/plans/DATABASE_GAP_BATCH2_3_PLAN.md +174，Batch 2A 00682U 核對/Batch 2B SEC EDGAR EA-KVUE-WBD/Batch 3 Global Indices 五代號）。事實核對：00682U ✓（PARTIAL_KLINE_CANDIDATE）、EA/KVUE/WBD ✓（us-edgar.json 527 家 12-10 抓取，三者缺席屬實）、五代號 ✓（SOURCE_UNAVAILABLE 5 筆一致、main indices.json 全空值）。**發現：①P1 UA 主張錯誤**——plan 稱「UA email 尚未完成設定」但 fetch_sec_edgar.py L34 已設定 UA=Ivan Admin evan.hsia@gmail.com 且管線當日成功，EA/KVUE/WBD 缺席真因待查（CIK/清單涵蓋，非 UA）；②P1 分支 behind main 17（#100 已合併 2f80a452a，前置條件已滿足）；③P2 線索未引用——TWSE BFIAMU 曾實測可用（TWIIE/TWIIF 欄序已知）但 main indices.json 歷史全空值（實測從未入庫）。分類：P0 無、P1-1 UA 主張修正（建議合併前）、P1-2 merge main、P2 BFIAMU 線索補充/時態標注、P3 放棄。mergeable MERGEABLE/CLEAN；build-check pass、qa-gate 不觸發（docs-only）。審查報告已留 PR（issuecomment-7585224088）；**未修改未推送未合併**，等授權第三階段

- **PR #101 第三階段完成（12-10 20:1x+08，Ivan 授權）**：①GitHub Update branch（merge 94d1a13bb）同步 main（behind 17→0，docs-only 無衝突）；②commit 26dd3b542 已推（僅 plan 檔 +7/−6）：UA 主張校正（已設定 Ivan Admin evan.hsia@gmail.com、527 家成功，EA/KVUE/WBD 缺席改調查 CIK/清單）、#100 已合併時態更新（§1/§5.1/標頭）、Batch 3 補 BFIAMU 既有實測線索（TWIIE/TWIIF 欄序已知但從未落地 main——列為後續驗證事項）、待辦 UA 完成[x]＋缺席調查項、停損條件移除已解決 email 項；③驗收：diff vs main 僅 plan 檔 +175、8 章節全保留、behind 0、CI build-check pass（qa-gate docs-only 不觸發）、MERGEABLE/CLEAN；④PR body 重寫（第三階段摘要＋驗收＋歷史段標注繼承自 #100）。worktree 已清理；**未合併，等 Ivan 最後確認合併 PR #101**

- **PR #101 已合併（12-10 12:16Z，Ivan 正式授權）**：Draft→Ready→merge（保留歷史），**merge commit bef0fc2e3**；main=bef0fc2e3（＝PR HEAD 26dd3b542 直接成為 main 頂端，無額外 commit）；合併後 github-pages workflow success（34s，12:16:47Z）；qa-gate 未觸發（docs-only paths）。合併前三項確認：HEAD=26dd3b542 ✓、main 無新變更（behind 0）✓、build-check pass+CLEAN ✓。**PR #100/#101 全數結案**；後續 Batch 2A（00682U 核對）/2B（EA/KVUE/WBD CIK 調查，UA 已排除）/3（Global Indices 含 BFIAMU 線索重驗）待獨立 PR 規劃與授權——第一步＝以最新 main 重跑 full audit 刷新缺口母體

- **Full Audit 重新盤點完成（12-10 20:2x+08，唯讀，隔離 worktree @ bef0fc2e3）**：結果與 main 12-10 班**完全一致**（coverage 剝時間戳 0 差異、gaps 344 筆同、98.38%/7,485/cutoff 12-09）——可重現無漂移。**三大發現**：①**Batch 2B 根因翻轉**——EA/KVUE/WBD 已下市/註銷（SEC submissions 鐵證：EA 25-NSE 8/4+15-12G 8/14 私有化、KVUE 25-NSE 11/2+15-12G 11/12 併購、WBD 15-15D 10/16 分拆）→ company_tickers 無映射是正確行為、fail-closed 正常，Batch 2B 從「恢復資料源」翻轉為「delisted 標記＋3 筆 gaps 以 Form 25/15 結案」；②**BFIAMU 升級已驗證**——12-09 實測 stat=OK 34 列含電子類（1,541,699）/金融保險類（178,367）指數，欄序[名稱,量,額,收盤,漲跌?]，待驗：末欄語義+歷史回補；③**00682U 核實**——87 缺日（2025-08-11~12-09，close_null 72+snapshot_absent 15）100% 真缺 0 誤判，標的=期元大美元指數（2017 上市、2 億、246 受益人）流動性枯竭型無成交，仍掛牌，等官方月表核實即可結案無需回補；12-08/09 連續缺（12 月常態無成交群 6-14 檔/天無異常）。**P1=stocks.json 容量 99%**（1,319,704/1,331,200B，突破 95% 惡化中，另案提前）；P2=VPS 本機 checkout 落後 main（本機 coverage/gaps 仍 60 筆舊版 11-27 cutoff，GitHub main 344 筆為權威，git pull 待授權）。批次建議：PR-A=2B 結案+2A 核實（半天+1 輪）、PR-B=Batch 3（BFIAMU 語義/歷史回補+恒生 JPX 評估）、stocks.json 容量獨立案。報告留 PR #101（issuecomment-7586205449）；正式目錄 md5 前後一致零觸碰；等下一階段授權

- **stocks.json 99% 容量調查完成（12-10 21:0x+08，唯讀）**：上限=database_audit.py L706 `1300*1024`（85%預警/95%警告/100%滿須瘦身，無硬阻擋——歷史已 3 次破表 1,332,258B 仍提交成功）；**成長主因=chg 期間欄位擴充**（12-05→12-10 加 chg_5d/20d/60d/120d/180d/ytd 六欄=+117KB，每欄 ~20KB×1461 筆；新標的僅 +3 筆 2.7KB——欄位擴充≫標的成長；+12.7KB/天≈1 天爆表）；**無港股**（sym 全台股 4/6 碼）。結構：無單一巨欄（最大 listing_date 3%）；**halt_date/halt_resume 1460/1461 筆 null**（僅 2431 有值）=50KB null 佔位；pe_src/eps_src/fund_src 值集極集中；ETF 基本面欄位「無鍵」非 null（無開銷可省）；schema required 僅 3 欄、additionalProperties 未限→條件序列化不違 schema。讀取端：halt/src 前端 0 hits＋後端全 .get()（無直接下標）=零風險；trading_status 前端嚴格 ===（不可 default 化）；price_asof watchdog 契約（meta 化中高風險）。**方案：A1 null 條件序列化 -50KB→95.3%（採用，寫入端 1-2 檔+測試，revert 易）→ PR-B A2 src default 化再 -69KB→90.2%（可選，須盤點 pe_src 判斷）**；B metadata 遷移/C 放寬上限（不單獨）/D4 price_asof meta（暫緩）不採。建議 PR-A 與 PR-B 分開（回復粒度）；執行順序=data_rules.py null 過濾→既有測試+schema→隔離 audit 驗 95.3%→Pages 煙霧→觀察一班。報告留 PR #101（issuecomment-7586746590）；等授權

- **VPS 同步 main 完成（12-10 13:0x+08，Ivan 指令，ETF 整併前置）**：本機 bec81728b（behind 27/ahead 0）→ **pull --ff-only 至 bef0fc2e3**（0/0）；本機無未提交修改（僅原有 2 untracked：P2_5B_IMPLEMENTATION_REPORT.md＋docs/TAIWAN_OFFICIAL_DATA_SOURCES.md——已備份）；**備份**=/root/mklab-backup/pre-sync-20261210/（6 檔：2 untracked+stocks/tw-etf-meta/data-status/fees 舊版）＋backup/pre-sync-20261210-b 分支（bec81728b；舊 backup 分支全保留）。驗收：7 檔 JSON 與 main 逐 byte 一致（stocks 1,319,704B/1461 筆、tw-etf-meta 493KB/373、data-status 234KB/373、fees 479KB/370、etf-meta 344KB/373、coverage 16KB/gaps 504KB 344 筆——本機從 60 筆舊版更新至治理版）；Actions 無執行中；未推送未觸發。**本機與 GitHub main 完全一致，PR #82/#83 可開工**

- **PR-A stocks.json null 條件序列化完成（12-10 21:4x+08，Ivan 授權，PR #102）**：根因=integrate_market_extras.py 寫回無 strip——merge_record 無條件賦 halt_date/halt_resume=None（復牌清空語義），每班 reintroduce 1,460×2 筆 null（fetch_data/compute_indicators 既有 strip 被後續 step 覆寫；唯一 reintroduce 點，其他寫回點讀入已 strip 檔不引入新 null——已逐檔盤點）。**修改+10 行**（與 compute_indicators 同款：寫回前省略 null、保留 QA REQUIRED {sym,name,price,open,high,low,volume}）。**隔離 worktree 重新產生驗證**：1461 筆不變、halt null 0 筆、2314 有值保留（11-10 停/11-11 復）、容量 1,319,704→1,267,144B（-52.6KB）→**95.19%**、master.schema 1463 錯誤與 main 原版完全相同（既有漂移零新增——halt/src 非 required）、test_known_errors 278/278+phase_a2+market_extras+phase_a1 過、qa_gate --gate passed、full audit gaps 344 reconciliation 正常、讀取端相容（前端 halt 0 存取/後端全 .get()）。commit f7eb7c260、僅 1 檔+10 行、CI 雙綠（build-check 20s+qa-gate 3m13s——改 skills/data 觸發 paths）、MERGEABLE。**未合併等 Ivan 授權**；存量 null 由下次班次重寫自動清除。本機已切回 main@bef0fc2e3

- **PR #102 已合併（12-10 13:38Z，Ivan）**：merge 26be86afc；main=26be86afc；合併後 qa-gate on main success（2m52s）；本機 pull --ff-only 至 26be86afc（0/0）。**注意：data/stocks.json 資料檔仍是 12-10 班版（1,319,704B）——瘦身在下次 daily 班重寫時才落地（程式已合併），12-11 班後應降至 ~1,267,144B/95.19%，屆時驗證**；本機 status 僅原有 2 untracked

- **Schema 契約調查＋Draft PR #103（12-10 22:1x+08，Ivan 指令，唯讀調查）**：**1,463 錯誤正式證實**＝根 2（schema_version/updated_at missing）＋`$.stocks[*]` market×1,461 恰好、無其他掩蓋；**根因**＝master.schema.json（11-30 Phase 3B 14c8885ab 新增設計契約）**誕生即漂移**——從未匹配 stocks.json 實際格式（頂層 {meta,stocks}、項內從無 market；4 個歷史版本抽樣實證）。產出點=mklab_db_quality check_schemas（VPS 巡檢非 Actions——Schema 失敗**不阻擋** daily/Pages）。**連帶發現**：①etf-meta↔etf.schema 3 錯（$.etfs type object vs 實際 list＋頂層 2）②**tw-etf-fees 被錯配 tw-etf-b.schema**（check_schemas L742-744 配對錯誤——B 尾契約套 fees 檔，oneOf 0 命中，掩蓋 fees 無契約事實）③兩套契約並存（qa_gate L1005 自訂 7 欄存在性 vs master.schema——名實不符互不引用）④唯一真把關點=build_tw_etf_b safe_publish（tw-etf-b 兩檔，通過中）⑤**結構性缺口=qa_gate 無型別檢查**（字串價格可過 CI）⑥前端 market 零存取（.market 命中=market_cap 前綴誤中）⑦真正缺欄標的=0。**方案 A+D**（首選）：master/etf schema 對齊實際格式＋check_schemas 錯配修正＋對照表（Phase 1，4 檔，三組假漂移歸零）；Phase 2 另案=stocks.json 型別契約+qa_gate 單一入口；不採完全統一入口/盲目放寬/補造 market。**PR #103 Draft**（plan/schema-contract-alignment @ 7942c923a，僅 docs/plans/SCHEMA_CONTRACT_ALIGNMENT_PLAN.md +125，無程式資料修改）、build-check pass、Draft/OPEN。等審查授權 Phase 1

- **Schema Phase 1 執行完成（12-10 22:5x+08，Ivan 授權，PR #105）**：branch fix/align-schema-contracts @ **71987d6af**（5 檔 +143/−30）。**執行前差異分析**：etf.schema.json 深查發現為 holdings 快照設計（sym→{asof,n,items}）且**無任何真實對象**（etf-holdings.json 假設鍵名對齊後仍 4,444 錯）——比 #103 計畫假設更深，誠實修法＝移除錯配標 NO_SCHEMA 而非表面修 $.etfs type。**修改**：①master.schema.json 對齊 stocks.json（頂層 required [meta,stocks]；item required [sym,name]；price/open/high/low/volume type=[number,null] 型別把關——字串價格 FAIL/null 合法；移除從未存在的 market/schema_version/updated_at required——不補造；欄位全集不逐欄枚舉防重演漂移）②check_schemas 移除兩組錯配→NO_SCHEMA（SKIPPED 非 PASS——不美化）③README Schema 契約對照表（資料集/Schema/入口/狀態＋無消費者 schema 警示）④測試：SchemaContractAlignmentTests 6 案＋SchemaIntegration 適配（原「1460」硬編碼過時）＋fixture 補 name。**結果**：1,463→**0 錯 PASS**、3 組假漂移全消、safe_publish 零觸碰、正式資料 checksum 零變更（stocks d4b61918/etf-meta 164ce5d0/fees c7ce243d）、phase_a2 29/29+known_errors 278/278+fee_rules+tw_etf_b_schema+market_extras+phase_a1 全過、**test_mklab_db_quality 42/44（2 個既有失敗 test_09 mtime/test_16 0053 分割母體變動——stash 對照實證 main 原版同樣失敗非本次引入；本次淨改善 schemas 相關 1 個）**、CI 雙綠（build-check 22s+qa-gate 2m50s）、MERGEABLE。**PR #105 OPEN 等合併授權**；PR #103 保留 Draft。Phase 2 待辦：型別契約擴充+qa_gate 單一入口；Phase 3：etf.schema 對齊 holdings/fees schema/us-edgar

- **舊路徑 ROA cron 唯讀盤點（12-11 11:0x+08，Ivan 指令，未做任何修改）**：cron＝root crontab 每週六 03:00 UTC `cd /root/Documents/mklab-stock && python3 scripts/update_overview.py --cron --skip-finmind`。**結論＝死 cron 可安全停用**：①舊目錄存在（2026-10-31 ZIP overlay 時代，git HEAD 35978de、remote 同 GitHub 但**歷史與現行 repo 獨立**——rev-list 比對 Invalid range）②**scripts/ 目錄整個不存在**→cron 20+ 週連續失敗（log 20 次 No such file，最後 12-05 03:00 UTC）③現行 /root/mklab-stock 也無此腳本——**功能已被 GHA daily-update tw-stock-roe（週六 18:30 台北班）完全取代**④依賴檢查：其他 cron/systemd timer/hermes cron **零引用**；舊目錄 data/stocks.json（10-31 版）無消費者⑤舊目錄 git status 乾淨（可整目錄保留或擇期歸檔）。**建議**：刪除 cron 條目（零風險）；舊目錄擇期歸檔或刪除（Ivan 裁量）。**本輪未執行任何修改**

- **daily-update #395/#396 五檔持股修復（12-11 11:3x+08，Ivan 授權，PR #107 Draft，branch fix/etf-holdings-sources-395 @a5a692ef1）**：①**00422A JPM SAN×2/UNI×2 取證**（VPS 下載 Excel 實測：222 列/唯一 220）＝**跨交易所 ticker 撞號**（SAN＝Banco Santander NYSE vs Sanofi 巴黎；UNI＝Unipol vs Unicaja）——**不同證券不可合併**→validate_holdings 判重改 (ticker,name) 複合 key ②009834/009835 BlackRock 73vs62/132vs100＝iShares CSV 標準含現金/衍生品行→先加分類診斷（classify_blackrock_rows）**gate 暫保持原嚴格**、GHA force dispatch 取證後依證據調整口徑（VPS 403 Akamai 不可繞）③00419A MoneyDJ **VPS 實測頁面完全正常**（200＋日期 2026/12/10＋持股表）——GHA「找不到日期」＝環境差異（被擋）→moneydj_page_health 三態診斷；施羅德官網 React SPA 無直接 PCF（評估中）④00996A Megafunds 403 維持 stale（既有 11-24 資料 stale:true）＋**megafunds_resolve_date 移除 today() fallback**（不得偽造基準日）⑤stale carry：mark_stale_on_failure/apply_success 抽出（失敗標 stale/成功 pop；main 改用）。測試 test_holdings_sources_395.py 12 案＋既有 7 檔＋qa_gate 78 exit=0。**取證工具鏈**：daily-update dispatch `--ref branch -f group=tw-etf -f mode=dry-run` **只記錄不執行**（update_state holdings-run 的 dry 語意）；**mode=force 真跑**（branch 上推送條件 ref_name=='main' 擋住——結果棄置零副作用）——force run #48708625382 取證中

- **#395 經驗寫入資料來源文件（12-11 12:xx+08，Ivan 指示，PR #107 @b6e6e6b75）**：本機 wiki `resources/market-data-sources.md`（方法表＋總表＋非主動式表＋GHA 取證工具鏈段）＋repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md` 新 2.7 節（五檔實證：JPM 撞號/BlackRock 口徑＋雙重上市/MoneyDJ UTF-8/施羅德 SPA/兆豐三次確認＋GHA 取證法）＋`mklab-stock-sources.html`（Pages 表同步，修正「資料中心 IP 全封」舊結論→僅對 VPS 成立）。**核心新經驗**：①跨交易所 ticker 撞號（SAN/UNI、RIO PLC/Ltd）＝不同證券，判重一律 (ticker,name) 複合 key ②VPS 403 ≠ GHA 403（BlackRock Akamai 只擋 VPS IP 段）③GHA 環境回應 charset 缺失→latin-1 mojibake，中文關鍵字解析前必須強制 encoding ④iShares CSV 口徑：Asset Class「指數股票型」＝頁面投資標的數，FX/現金行排除 ⑤GHA force dispatch 到 fix branch＝零副作用遠端取證（branch 不推送），四輪迭代全靠它

- **#395 最終驗收＋PR #107 交付定稿（12-11 12:4x+08，Ivan 授權，HEAD=1b2fb83c6，Draft OPEN 等待核准）**：①**run #48720484961 completed success＝五檔全結果**：00419A ✅10@12-10、00422A ✅222@12-10、009834 ✅62@12-10、**009835 ✅100@12-09（RIO PLC/Ltd 消歧生效——Location 英國/澳洲各自保留）**、00996A ❌403 維持 stale ②測試重跑：395 檔 21 案＋既有 6 檔＋qa_gate 78 exit=0 ③**PR CI 首輪 fail＝main 既有問題**：00425A（主動聯博 12-11 新上市）daily-update 標 security_type='unverified'（fetch_data.py 既有設計）但 master.schema enum 漏列——main qa-gate 自 #943 未再跑（main 紅未察覺）→enum 補 unverified（契約對齊 71987d6af 原則，非放寬）→**PR CI 雙綠**（build 17s＋qa-gate 3m11s run #48724093507）④main 未前進（=c12d2dc20=PR base，無衝突）⑤PR #107 body 已更新為完整交付紀錄（五檔表/取證/資料保護/測試/CI/未解事項/Run 索引）。**待 Ivan 核准合併**

- **PR #107 00996A POPOSTOCK 備援 adapter（12-11 16:4x+08，Ivan 指引 popostock.cc，HEAD=6d993b76f，Draft OPEN）**：五檔收尾——00996A stale 解除。**popostock.cc VPS 直連 200**（聲稱源＝兆豐官方揭露每日更新）→新 `fetch_popostock` adapter（meta description 提取日期+聲稱檔數；表頭識別持股表；無日期/表缺失/檔數不一致 fail-closed）＋**FALLBACK_SRCS 機制**（`00996A: [MEGAFUNDS, POPOSTOCK]`——官方恢復自動回鏈首；src 標記真實成功源）＋5 測試案（395 檔 21→26 全綠）。**寫入 52 檔 asof=2026-12-10**（n=52 來源聲稱完整且表列一致；權重 94.22%；與 MEGA 官方 11-24 資料 41 檔共同標的股數完全一致＝交叉驗證同源；併入平行 session 的 PoPoStock+StockIntelli 雙源核對＋MoneyDJ 前十大一致）。**撞車整合**：另一 session 手動寫入 00996A（src=THIRD_PARTY_CROSSCHECK）——rebase -X theirs 統一為 adapter 版（自動化取代一次性手動快照，下班起隨 tw-etf job 自動更新）。qa_gate 78 exit=0＋CI 雙綠 run #48741866113＋PR body 第九節

- **PR #107 持股資料補齊（12-11 13:3x+08，Ivan 授權，HEAD=1ec9653b0，Draft OPEN）**：四檔完整持股寫入 etf-holdings.json——①00419A/00422A＝**VPS 正式管線直跑**（fetch_etf_holdings_active.py --only；10/222 檔 asof=12-10）②009834/009835＝**VPS 403 需 GHA**——daily-update tw-etf job 加**條件式 artifact step**（workflow_dispatch && ref_name!=main——main 永不觸發；獨立 workflow 檔在 feature branch 無法 dispatch＝GitHub 平台限制）→ run #48731899895 四檔成功→artifact 下載合併（62/100 檔 asof=12-10）③**history 快照撞號丟行修復**：accumulate 唯一鍵加 stock_name（SAN 只剩 SANOFI/RIO 只剩澳洲＝靜默丟行）→四元鍵後 2026-12.tsv 四檔 10/222/62/100 列全入（冪等）④status 檔僅 holdings 段精準更新（--safe-write 會附帶刷新 trading_status→回退改手工；00422A/009830 suspended 保持）⑤資料保護：逐 sym 比對五檔外 363 檔零變動；00996A stale 保留（TWSE ETFPCF 無效＋兆豐整站 403 四次確認）；009830 維持缺漏 ⑥merge origin/main（f565216c9→Ivan 的 main dispatch 用舊代碼五檔全敗＝證明 PR #107 必要）無衝突 ⑦CI 雙綠（run #48734839078）＋PR body 已更新

- **PR #107 合併前最終審查 PASS（12-11 13:0x+08，Ivan 授權，HEAD=328924419，Draft OPEN 等待核准）**：unverified enum 影響分析——①security_type 全 repo **44 使用點**盤點（schema 1 定義＋3 生產端＋下游讀取）②schema diff 僅 1 行（enum 加 unverified）其他驗證未動 ③下游**零行為變化**（讀取端未動、值本就在資料集：build_tw_etf_b 不收/audit 落 stock 母體/db_status 不計入/data_rules 顯示 ETF——全現狀）④**零處 production 賦值 "active_etf"**（00425A 不會自動升級，維持待人工確認）⑤新增 test_04a（unverified 接受）＋test_04b（hacked/verified/equity/ACTIVE_ETF 仍拒）⑥完整 diff 審查：6 檔全在任務範圍、**資料檔零變動**（data/*.json/kline/registry diff 空）、gate 嚴格語意不變 ⑦CI 雙綠（build 19s＋qa-gate 2m51s run #48725005649）。**結論 PASS 建議合併**，審查紀錄已留 PR comment

- **PR #90 已合併＋VPS 同步（12-11 10:5x+08，main=df624711）**：fast-forward 同步完成（pre-sync 116bd9c45→df624711，9 commits，backup=/root/mklab-backup/20261211-025727：HEAD/branches/registry/stocks.bak）。驗收：qa_gate 78 檢查 exit=0（6 個 CORPORATE_ACTION_* 全 PASS）＋30/30 測試＋corporate-actions.json checksum 與備份一致（資料零變動）。**盤點發現**：①VPS 本機 cron 僅週六 03:00 UTC update_overview（**指向舊路徑 /root/Documents/mklab-stock 歷史殘留**——與 /root/mklab-stock 不同目錄，未動待 Ivan 裁量）②02:30 watchdog wrapper **已不在本機排程**（無 cron.d/systemd timer）——watchdog/巡檢由 GHA 承擔（db_quality_state 01:56 UTC=qa-gate #943 更新）③未追蹤 2 檔（P2_5B_IMPLEMENTATION_REPORT.md、docs/TAIWAN_OFFICIAL_DATA_SOURCES.md）保留未清④GHA daily-update 同步當下執行中（遠端，不影響本機）

- **PR #90 最終補強（12-11 02:2x+08，HEAD 116bd9c45，CI 雙綠）**：schema_gate_from_file 的 `return schema_gate(doc)` 原在檔案讀取 try/except 之外——驗證階段非預期例外會向外拋出跳過 qa_gate error 分支——已納入 try/except（任何驗證例外→(error,原因,None)）＋測試 monkeypatch schema_gate 拋 RuntimeError 驗證不拋出＝**30/30 綠**；qa_gate 78 檢查 exit=0 正式 33 筆 PASS；CI build 16s/qa 3m11s。registry/stocks/K 線零變更。**教訓**：fail-closed 函式的「內部呼叫鏈」每一段都要檢查例外覆蓋——第一段包了 try 不代表後續呼叫也受保護

- **PR #90 SCHEMA fail-closed（12-11 02:0x+08，HEAD 16fbd6210，CI 雙綠）**：Ivan 唯讀審查抓到三處 fail-open（①registry 不存在→空 {}＝零筆全過②解析失敗只 warn③actions 非陣列靜默）——修正：corporate_actions.py 抽 `schema_gate`（結構+逐筆）／`schema_gate_from_file`（不存在/讀取/解析/結構全鏈）純函式，qa_gate 改呼叫——**模組載入失敗/檔案不存在/解析失敗/根結構錯誤/驗證失敗一律 c.error()**，33 筆正常 c.ok。測試 +5 tempfile 夾具（不存在/JSON 損毀/actions 缺失/非陣列/正式 33 筆）＝**29/29**；qa_gate 78 檢查 exit=0 正式資料 PASS 無 WARN。**教訓**：QA Check 的 except 路徑禁用 c.warn（fail-open）——無法驗證＝不通過；「檔案不存在→空物件代入」是最常見的 fail-open 反模式

- **PR #90 Phase 1 複核修正（12-11 01:3x+08，HEAD a09b9413d，CI 雙綠）**：Ivan 指出「00662 仍 pending」矛盾——**唯讀複核定位：正式 registry/stocks 內嵌均已 done，矛盾源頭＝計畫文件三處案例描述停留 Phase 0 時點**（非提交遺漏）——文件補【Phase 1 已收斂】註記（保留歷史語境）。**四缺口實證修正**（測試先行）：①collapse_resumed 加 price 非 null 防禦（active+price=null 的 00625K/00643K 型真實存在——原只看 price_asof 會誤判）②collapse 內經 legal_transition 約束③validate_action 日期驗日曆（2026-02-30/2025-13 拒；date.fromisoformat）④validate_action 接入 qa_gate＝CORPORATE_ACTION_SCHEMA Check（error 級逐筆驗證）。**測試 24/24**（+3：null 行情/日曆拒絕/轉換合法）＋qa_gate 78 檢查（6 個 CORPORATE_ACTION_* 全 PASS）＋冪等實證（collapse 兩次提議 []）＋CI 雙綠（build 17s/qa 3m14s）。**教訓**：交付回報與計畫文件的「案例描述」時點要同步標注（Phase 0 調查 vs Phase 1 修正後），否則被當矛盾

- **PR #90 Phase 1 實作完成（12-11 00:5x+08，Ivan 授權，HEAD ba1068d8c，CI 雙綠等審查）**：7 檔（corporate_actions.py +145：validate_action/legal_transition/parity_diffs/collapse_resumed；sanitize day_trade_only 防禦——惡意誤填日期也不標 suspended/清價；register_planned 自動標記；qa_gate +2 Check（PARITY error 級/COLLAPSE warn 級，重用模組單一邏輯源）；registry 6108+day_trade_only、00662 pending→done（K 線復牌首日 11-17 開23.0 收23.1 vs 117.8/5=23.56 吻合＋evidence）；stocks.json 8 檔 listing_date 補齊+00662 內嵌同步）；**新測試 22/22 綠**（tests/test_corporate_actions_lifecycle.py：schema/當沖隔離/parity fixture 回歸/listing/收斂六情境/冪等）＋九項回歸全綠（db_quality 42/44 同 2 既有）＋qa_gate 77 檢查 exit=0＋build-check 模擬 PASS。**關鍵修正**：①validate 日期精度支援 YYYY-MM（00663L '2025-06' 既有資料）②**parity 現況=0 差異**（12-10 班 90ee3f65b 已同步——測試改 fixture 回歸語意＋現行一致斷言，勿依賴現行資料剛好不一致）③**下市 K 線調查：非刪除——build_kline 依官方母體重建、從未生成於 git**；歷史快照有保留（2867 至 08-19、6806 至 06-22；1589/3454 無快照待查）——Phase 2 前置＝保留政策+快照/官方 API 重建路徑。stocks.json compact 格式重寫須 separators=(',',':') 保持。PR #90 OPEN/Draft body 已更新（Phase 0 計畫+Phase 1 交付雙入口）

- **PR #105 已合併**（12-11 00:0x，main=72ec0ee33）＋**PR #90 Phase 0 補完（12-11 00:3x，Ivan 指令）**：公司行為計畫文件重盤（merge main→ad424482f 文件+40e9bd992 合併→push、build-check 17s 綠）。**關鍵發現**：①TWSE OpenAPI 官方生命週期端點群實測——TWTAWU（一般停牌，2314 與 stocks.json 吻合）、suspendListingCsvAndHtml（**終止上市 266 筆完整歷史**）、newlisting（797 筆僅股票）、TWTAUU（減資復牌參考價）、TWT85U（變更交易）；TPEx：tpex_spendi_today/history（372 筆）、tpex_cmode——**TWSE/TPEx OpenAPI 均免金鑰**，swagger.json 全掃法有效（143/225 端點）②registry↔stocks 內嵌 parity 31/33（0053/2431 不一致**方向會反轉**——根因=registry 更新後無強制回寫快照機制）③00662 pending 收斂案例（復牌 3 週仍 pending——watchdog resume_date_missed 有通知無收斂）④2432/2301 同代號重用活案例（下市名單 vs 現行母體）⑤母體差 3→1（009830 新上市 12-10）⑥8 檔 ETF listing_date 對應值全在 tw-etf-meta identification.listing_date（00635U=2015-04-15 等）⑦daily-update L156-158 管線順序已修（register→sanitize→repair→detect）⑧watchdog resume_date_missed/新上市豁免/qa_gate 跳空未登記警告已存在。**Phase 0 8/9**；Phase 1 修訂後範圍=parity QA+當沖語意分離+pending→done 收斂+listing_date 補齊。PR #90 OPEN/Draft/MERGEABLE 等審查

- **h-memory-optimizer 自我監控機制上線（12-10 23:4x+08，Ivan 指令）**：cron job **memory-watchdog（4414972425b0）**——schedule `0 */4 * * *`（Asia/Taipei）＋**monitor 門控** `memory_watchdog_check.py`（無 LLM；條件=MEMORY>2800 或 USER>962 且使用者靜置≥20min（state.db last_activity_at 排除 cron）→NEED_CLEANUP 喚醒 agent 執行整理；否則確定性 OK 輸出→跳過 agent 零成本；靜置不足=對話中不觸發——**「no_agent 時才動」自然實現**）。**重試設計**：NEED_CLEANUP attempt 遞增（最多 3 次）→FAIL_STUCK 固定輸出不再喚醒（需手動）；狀態檔 .memory_watchdog_state.json（<70% 歸零）。**安全**：整理前 .bak 備份、直接寫檔路徑（tool 匹配不穩）、永久不可刪清單、驗證失敗還原——SOP 已寫入 skill（cron 自動化模式章節）。**決策依據**：clarify 逾時→按三個推薦選項實作（方案 A monitor 門控＋Telegram 簡短通知僅整理時＋有限重試 3——皆可隨時調整）。手動 fire 驗證中（deleg_87af57d6）；首次排程 tick 12-11 04:00 baseline。實測：attempt 遞增→FAIL_STUCK→靜置不足不喚醒 三路徑全過

- **PR #105 最新 main 整合＋最終驗收（12-10 23:1x+08，Ivan 指令）**：main 已至 **e35714aa**（PR #104 管理中心 14:51Z 合併）；GitHub Update branch（merge **bbace99f9**）→ behind 0；diff vs main 僅原 5 檔（**PR #104 檔案不在 diff＝管理中心完整保留**）＋無衝突標記。**重新驗收全綠**：phase_a2 29/29（含 Schema 契約六項實測——正常 PASS/缺 sym FAIL/字串價格 FAIL/null 合法/etf-meta+fees NO_SCHEMA SKIPPED/PASS 無混入/UNVERIFIED 無殘留）+known_errors 278/278+fee_rules+tw_etf_b_schema+market_extras+phase_a1 全過；**test_mklab_db_quality 與 main 基準對照＝42/44 同樣 2 既有失敗（test_09 mtime/test_16 0053 分割）無新增無回歸**——且 main 基準本身 3 失敗（schemas 過時斷言）→整合後 2＝**淨改善 −1**；checksum 零變更（stocks d4b61918/etf-meta 164ce5d0/fees c7ce243d）；safe_publish/daily-update 零觸碰；整合後 CI 雙綠（build-check 19s+qa-gate 3m11s@bbace99f9）、MERGEABLE/CLEAN；PR #103 仍 Draft。**判定：可進入最終合併審查**——等 Ivan 合併授權
