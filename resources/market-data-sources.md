---
title: "市場資料來源總表"
description: "mklab-stock 使用的全部市場資料來源：台股（TWSE／MOPS／TPEx）、期權（TAIFEX）、集保股務（TDCC）、國際（yfinance）、ETF 持股（發行人 API／TickerInside）、美國財報（SEC EDGAR），含自動獲取方式與實測狀態"
summary: "市場資料來源總表：TWSE／MOPS／TPEx／TAIFEX／TDCC／yfinance／ETF 持股來源鏈／TickerInside／SEC EDGAR，附實測可用性與自動化現況"
type: resource
status: active
tags: [api, data, etf, finance]
created: 2026-11-03
updated: 2026-12-04
sources: ["https://openapi.twse.com.tw/v1/swagger.json", "https://mopsov.twse.com.tw/nas/t21/sii/t21sc03_115_9_0.html", "https://www.sec.gov/search-filings/edgar-application-programming-interfaces", "https://tickerinside.com/", "https://openapi.taifex.com.tw/swagger.json", "https://openapi-t.tdcc.com.tw/swagger-ui/index.html", "https://www.jkoam.com/", "https://www.hnfunds.com.tw/", "https://wwwc.twse.com.tw/zh/ETFortune/etfInfo/009808", "https://www.sitca.org.tw/ROC/SITCA_ETF/etf_statement2.aspx?txtR1=0&txtYM=202605"]
related: ["resources/twse-openapi-full.md", "resources/twse-openapi-endpoints.md"]
---

# 市場資料來源總表

mklab-stock（GitHub-Native 股市儀表板）使用的全部資料來源與自動獲取方式。「實測」欄位皆為真實請求結果並標註實測日期（首次全面實測 2026-11-03，其後新增來源見各節標註）。

## 一、總覽

| 資料類型 | 來源 | 性質 | 使用現況 |
|---|---|---|---|
| 台股每日收盤／PE／殖利率 | TWSE OpenAPI、TPEx OpenAPI | 官方、免 key | 自動（`daily` job） |
| 台股官方財報（損益、資產負債） | MOPS opendata（`t187ap06_L_*`、`t187ap07_L_*`） | 官方、免 key | 自動（`official-fundamentals` job，每月 20 日） |
| 台股公司基本資料／產業別 | TWSE `t187ap03_L` | 官方 | 自動（產業別 2 位碼，24 = 半導體業） |
| 股利／股東會 | TWSE `t187ap45_L` | 官方 | 自動 |
| ETF 基金資料 | TWSE `t187ap47_L` | 官方 | 自動 |
| ROE／ROA 補充（無官方財報者） | yfinance | 第三方 | 自動（`weekly-roe` job，週六） |
| 全球指數／ETF／總經、美股前 30 大 | yfinance | 第三方 | 自動（`indices`、`us-market`、`global-history`） |
| 四大指數替代 ETF 持股與權重 | 發行人 API ＋ TickerInside ＋ stockanalysis | 混合 | 自動（`index-holdings` job，每月 2 日） |
| 全市場 ETF 每日淨值／收盤／折溢價 | TWSE MIS 反向 API `mis.twse.com.tw/stock/data/all_etf.txt` | 官方、免 key | **已實測，導入中**（見第二節末） |
| 台股 ETF 發行人官方持股（國泰系） | 國泰 `cwapi.cathaysite.com.tw` Excel API | 官方、免 key | **已實測，已導入**（見第二節末） |
| 期貨／選擇權行情與籌碼（三大法人期權、P/C 比、大額交易人、保證金） | 期交所 OpenAPI `openapi.taifex.com.tw`（135 端點） | 官方、免 key | **規格已解析；資料端點待驗證**（見第二節末） |
| 集保股務與籌碼（股權分散表、董監分戶、ETF 月分析） | 集保 OpenAPI `openapi.tdcc.com.tw`（134 端點） | 官方、免 key | **已實測，未導入**（見第二節末） |
| ETF 發行商官方持股（14 家投信直出，含股數＋受益人數；133/361 檔官方持股） | 各投信官網 API／PCF（端點速查表見下方「主動式 ETF 13 家投信官方端點」＋可獲取性總表；全文見 skill `taiwan-etf-holdings/references/issuer-sources.md` 附錄 A） | 官方、免 key | **已實測並導入**（每日工作流＋歷史累積；`fetch_etf_holdings_active.py`） |
| 美國財報（營收／淨利／EPS／資產負債／現金流／10-K／10-Q） | SEC EDGAR XBRL API | 官方、免 key | **尚未接入**（見第六節） |

## 二、台股來源

- **TWSE OpenAPI**：`https://openapi.twse.com.tw/v1/opendata/<端點>`，143 個端點、2,015 個欄位，詳見 [[resources/twse-openapi-full|TWSE OpenAPI 端點完整清單]]。
- **MOPS opendata**：`https://mopsfin.twse.com.tw/opendata/<檔名>.csv`，財報按產業拆檔（`ci` 一般業、`basi`、`bd` 銀行、`fh` 金控、`ins` 保險、`mim`），UTF-8 含 BOM（用 `utf-8-sig` 讀）。
- **TPEx OpenAPI**：上櫃資料（含標準 ETF 收盤行情），發布時差與 TWSE 不同：TPEx 為 T-0、TWSE 為 T-1／T-2 → 不可標成同一日期（已改為每筆自帶 `price_asof`）。
- **MOPS nas 月營收 HTML**：`https://mopsov.twse.com.tw/nas/t21/{sii|otc}/t21sc03_{民國年}_{月}_0.html`
  （民國 115 年 9 月 → `t21sc03_115_9_0.html`）。**2026-11-14 實測：仍可存取且為當期資料**——
  sii／otc 皆 HTTP 200（456 KB／397 KB）、出表日期 `115/11/14`、資料年月民國 115 年 9 月。
  **編碼是 Big5（CP950）**（用 UTF-8 解析會整段亂碼），回傳是 HTML 表格（含產業分組與合計列），需自行解析。
  適用時機：**回溯歷史月份**、或需要**含上櫃公司**時。
- **月營收建議走 OpenAPI（比 HTML 好抓）**：`t187ap05_L`「上市公司每月營業收入彙總表」——
  JSON、免解析 HTML、**一檔請求即全市場 1,077 筆**，欄位含當月／上月／去年同月營收、月增率、年增率、累計營收。
  **目前尚未導入**（實測有資料、列為候選）。
- **尚未導入但可用的候選**：`t187ap14_L`（各產業 EPS，1,014 筆）、`t187ap17_L`（營益分析：官方毛利率／營益率，1,000 筆）、
  `MI_MARGN`（融資融券，1,309 筆）、`holidaySchedule`（開休市日，29 筆）、`TWTAWU`（暫停交易證券）等共 36 個。
  完整對照見 [[resources/twse-openapi-endpoints|TWSE OpenAPI 端點總覽]] 的「2026-11-14 全量複測」，
  以及 repo `data/raw/twse-openapi-usage-map.md`、網頁 `mklab-stock-sources.html` 第 12 節。
- **ETF 補充資料（規模／受益人數／發行人／標的指數）**：2026-11-15 起改為**官方自動化**（每週日 18:00）：
  - TWSE：`https://wwwc.twse.com.tw/zh/ETFortune/etfExcel?...`（篩選頁的 CSV 匯出端點）
    → HTTP 200、`text/csv;charset=ms950`、約 248 列
  - TPEx：`https://info.tpex.org.tw/api/etfFilter`（**篩選頁背後的資料 API**；
    頁面上的 `blob:` 下載是瀏覽器即時產生，無法直接抓）→ JSON、118 檔
  - 以 `skills/data/fetch_etf_meta.py` 抓取（TWSE 重用既有 `parse_etf_meta` 解析器），
    失敗時依序退回人工 CSV（`data/raw/twse_etf.csv`／`tpex_etf.csv`）與上次結果；
    `meta.provenance` 會標示每個市場是 `auto`／`manual`／`previous`
  - 同一 job 也會跑 `classify_etf.py`（ETF 分類）與 `compute_indicators.py`，
    讓新上市 ETF 不會停在 `security_type=unverified`
  - ⚠️ 兩個網站的使用條款記載禁止自動化擷取（原 `parse_etf_meta.py` 檔頭的判斷）；
    Ivan 2026-11-15 已知悉並決定採官方端點、低頻（每週）自動化，並保留人工備援。
    若要停止，移除 `daily-update.yml` 的 `etf-meta` job 即可。

### ETF 淨值／折溢價與成份股（2026-11-22 實測，解析 dj8111/taiwan-etf-holdings 後驗證）

- **TWSE MIS 反向 API（全市場 ETF 淨值／折溢價）**：`https://mis.twse.com.tw/stock/data/all_etf.txt`
  - 單一請求回全市場 ETF 最新一筆：代號 `a`、名稱 `b`、資料日期 `i`（YYYYMMDD）、每單位淨值 `f`、
    收盤市價 `e`、折溢價% `g`、前日淨值 `h`。免 key，需帶 `Referer: https://mis.twse.com.tw/stock/etf_nav.jsp`。
  - **實測 2026-11-22 ✅**：一個請求回 359 檔；0050 NAV=84.68、市價=84.45、折溢價=−0.27%、日期 20261120。
  - ⚠️ 內容是「最新一筆」而非歷史下載 → 歷史要靠每日盤後排程累積，以 `etf_code + record_date` 去重
    （非交易日重跑只會拿到同一 record_date，不會重複計入）。
  - 狀態：已實測，導入中（每日工作流新步驟 + `data/etf-nav*.json`；畫面加「折溢價」欄）。
- **國泰投信官方持股 Excel API**：`https://cwapi.cathaysite.com.tw/api/ETF/DownloadETFWeightExcel?FundCode={內部碼}&SearchDate={YYYY/MM/DD}`
  - 官方直出**完整持股**（代號／名稱／股數／權重）＋基金淨資產價值、在外流通單位數、**每單位淨值**。
  - 需內部 FundCode 對照表：`00878=CN` 已驗證；其餘國泰 ETF 的內部碼可從官網 Angular bundle 的
    `api/ETF/GetETFList` 端點（cwapi.cathaysite.com.tw）建立對照。
  - **實測 2026-11-22 ✅**：00878（CN）回 56 列 xlsx，含 2026/11/20 持股權重、每單位淨值 NT$27.98。
  - 狀態：已實測，待整合進 etf-holdings 來源鏈（富邦／元大官方之後加國泰官方）。
- **MoneyDJ 持股明細頁（Basic0007a）已失效**：2026-11-22 實測該頁為 JS 空殼
  （「持股／股票名稱／資料日期」關鍵字 0 命中），純 HTTP 解析拿不到，需瀏覽器渲染。
  同站 **Basic0004 費用頁仍是 SSR** 可解析（兩頁實作不同，勿以一頁狀態推論另一頁）。
- 參考實作：GitHub `dj8111/taiwan-etf-holdings`（record_date 歷史累積、換股 diff、跨 ETF 個股追蹤的設計值得學；
  其 SQLite 36MB 直接 commit 進 git 的做法不採納，與本 repo 單檔預算原則衝突）。

### 期貨／選擇權與集保股務（2026-11-22 實測）

- **集保結算所 OpenAPI（TDCC）**：`https://openapi.tdcc.com.tw/v1/opendata/<編號>`（正式）；`openapi-t.tdcc.com.tw` 為測試環境，**同路徑同資料皆開放**。
  - 規格：UI `https://openapi.tdcc.com.tw/swagger-ui/index.html`、JSON 規格 `/tdcc-opendata-api-docs`（66 KB OpenAPI 3.0.1）。
    **134 個端點**八大類：股務資訊（1-x）、權益證券統計（2-x）、TAIBIR（2-14~2-21）、固定收益（2-x）、境外基金（3-x）、境外結構型商品（4-x）、期信基金（5-x）、股東e票通（6-x）。
  - 亮點端點（籌碼／ETF 相關）：
    - `1-5` **集保戶股權分散表**：全市場逐檔、16 級持股分級（1 張以下→1000 張以上）之人數／股數／占集保庫存比例（T-1）——散戶/大戶輪動的經典籌碼來源。
    - `1-4` 發行人董監分戶保管（董監持股）；`1-1` 證券基本資料（含股務單位、市場別、證券狀態——**單表 49.5 MB**，ETL 需 stream 篩選）。
    - `2-41` 集中保管 ETF 月分析表：逐檔 ETF 集保戶數、本／前月底保管數、月增減（受益人結構月度趨勢，資料年月 202610）。
    - `2-22`~`2-29` 個別股票異動月分析／上市櫃保管有價證券週餘額表。
  - ⚠️ 陷阱（實測）：回應 JSON **欄位名是中文**，且首欄名帶 **U+FEFF BOM 前綴**（如 `"\ufeff證券代號"`），取欄位要 strip；`1-1` 單表 49 MB 大小差異大，勿假設每端點都很小。
  - 狀態：**已實測（1-5、2-41 皆 200 + 正常 JSON），未導入**。免 key。
- **期貨交易所 OpenAPI（TAIFEX）**：`https://openapi.taifex.com.tw`
  - 規格：UI 即根路徑（Swagger UI），JSON 規格 `https://openapi.taifex.com.tw/swagger.json`（160 KB，OAS 1.0.0）。
    **135 個端點**，亮點：`DailyMarketReportFut`／`Opt`（期貨／選擇權每日行情）、三大法人系列（依日期／週別 × 總表／期貨選擇權分計／各契約／買賣權分計）、`PutCallRatio`（臺指選擇權 P/C 比）、大額交易人未沖銷部位、保證金一覽表（含股票類／**ETF 類**）、`FinalSettlementPrice` 最後結算價、可抵繳標的（含股票含 ETF）。
  - ⚠️ **實測 2026-11-22：spec 取得成功，但資料端點（`/PutCallRatio`、`/DailyMarketReportFut` 及大小寫／尾斜線變體）一律回 Swagger UI 殼（200 + text/html 1777B）**——疑似限台灣 IP 或非服務時段（本 VPS 為境外資料中心 IP；集保同 IP 卻可通，故非普遍封鎖）。待台灣網路環境再驗；spec 本身可信、端點清單已解析。
  - 狀態：**規格已解析，資料存取待驗證**。

### 主動式 ETF（A 尾）13 家投信官方端點速查（2026-11-22 實測導入）

每日 `fetch_etf_holdings_active.py` 採集，37 檔中 34 檔官方直出完整持股＋股數＋受益人數（其餘 CMoney 備援標 stale）。
破解地圖全文（含通用驗證規則）見 skill `taiwan-etf-holdings/references/issuer-sources.md` 附錄 A；知識來源 nctuwanglin/active-etf。
「基準日 vs 公告日」欄位取錯會把不同持股日併成同日——每家的正確欄位如下：

| 投信 | 端點 | 基準日欄位（用這個） | 關鍵坑 |
|---|---|---|---|
| 統一 | `ezmoney.com.tw/ETF/Transaction/PCF`（session）→ `POST GetPCF` {fundCode, date:民國未來日} | `pcf[0].TranDate`（.NET 日期 +8 解） | DataFundList 是 html-escaped JSON |
| 群益 | `POST capitalfund.com.tw/CFWeb/api/etf/items` → `POST etf/buyback` | `pcf.date2`（date1=公告日） | Incapsula，JSON POST 可通 |
| 安聯 | `etf.allianzgi.com.tw/list-trade`→AntiForgery→`GetFundTradeInfo` | `CNavDt` | header 必為 X-XSRF-TOKEN（其他名回 400） |
| 中信 | `POST ctbcinvestments.com.tw/API/etf/ETFHoldingWeight`（token querystring） | `FundAssets[0].資料日期` | 回應雙層 JSON 字串要 parse 兩次 |
| 野村 | `POST nomurafunds.com.tw/API/ETFAPI/api/Fund/GetFundTradeInfo`（FundNo=ETF 代號） | `CNavDtStr`（CPcfdate=公告日） | 全站以 HTTP 200 回驗證圖（magic bytes 偵測） |
| 台新 | `GET tsit.com.tw/ETF/Home/ETFSeriesDetail/{代號}` | `NAV_DATE`（PUB_DATE=公告日） | 只掃「股數」表頭之後；「2330 TT」剝台股後綴 |
| 玉山 | `POST esunam.com/ETFAPI/GetETFFundSelectList` {TypeID:5542}→GetFundTradeInfo | `CNavDt`（CPcfdate=公告日） | 清單無代號以簡稱對照；受益人數 1900 日期=未揭露 |
| 復華 | `GET fhtrust.com.tw/api/fundList?ec001=3`→`api/assets?fundID=&qDate=` | `result[0].dDate` | 非交易日回空，逐日往回 8 天 |
| 凱基 | `GET kgifund.com.tw/Fund/RedemptionList`→`Fund/Detail?fundID=` | 頁面「持股比重 (日期)」 | 兩份相同表只取第一份；欄位要 strip（漏了掉近半持股） |
| 永豐 | `GET sitc.sinopac.com/SinopacEtfs/Etfs/SinglePcf/{代號}` | 頁面「資料日期：」 | 36 個空表格模板，只掃第一、二表頭之間 |
| 聯博 | `GET webapi.alliancebernstein.com/v2/funds/tw/zh-tw/investor/{ISIN}/basket`→`/holdings?date=` | basket `asOfDate` | ISIN=TW000+代號+Luhn；只取 equity 分段 |
| 第一金 | `POST fsitc.com.tw/WebAPI.aspx/Get_hd` {"pStrFundID","pStrDate":""} | `sdate` | {"d":"<JSON>"} 雙層 parse 兩次；無清單端點→掃 FundDetail（快取 `data/raw/firstsec-fundids.json`） |
| 摩根 | `GET am.jpmorgan.com/FundsMarketingHandler/excel?type=holding_pcf&cusip={ISIN}&…&date=` | sheet 標題日期 | locale/date 必填；**cusip 實收 ISIN**；⚠️ **跨交易所撞號**（12-11 Excel 取證）：SAN×2＝Santander NYSE vs Sanofi 巴黎、UNI×2＝Unipol vs Unicaja——**不同證券**，判重需 (ticker,name) 複合 key；GHA runner 未受 VPS 404 影響（12-11 實證 00422A 222 檔） |
| 貝萊德 | 產品頁 `blackrock.com/tw/products/{id}/blackrock-ishares-{slug}`＋CSV `.../fund/1480664180144.ajax?dataType=fund&fileName={code}_holdings&fileType=csv`（Referer=產品頁） | 產品頁「截至 YYYY年M月D日」 | **VPS 403 但 GHA runner 可達**（12-11 實證 009834 62 檔/009835 100 檔）；Asset Class「指數股票型」＝頁面投資標的數（FX/多幣別現金行排除）；⚠️ RIO×2＝Rio Tinto PLC（LSE/GBP）vs Ltd（ASX/AUD）雙重上市——name 組入 Location 消歧 |
| MoneyDJ | `GET moneydj.com/ETF/X/Basic/Basic0007.xdjhtm?etfid={code}.tw&topc=` | 頁面「資料日期：YYYY/MM/DD」 | 第三方**前十大**（n 保留 null）；⚠️ **GHA 環境 UTF-8 誤解碼**（charset 缺失→latin-1 mojibake，VPS 正常）——必須 `resp.encoding='utf-8'` 明確解碼 |
| 兆豐 | `POST megafunds.com.tw/MEGA/etf/trade_pcf.aspx`（hidden 整包帶回） | 查詢日期後第一個日期 | 對資料中心 IP 403（11-24/12-10/12-11 三次確認，保留 stale）；無日期時**不得以系統日期冒充基準日**（today() fallback 已移除） |

通用驗證（已實作於 fetcher＋test_known_errors）：權重合計 50~105、**重複代號以 (ticker,name) 複合 key 判**（跨交易所撞號＝不同證券，12-11 JPM/BlackRock 實證）、bot 圖片 magic bytes、.NET 日期 +8 時區、缺股數不假造。

### GHA 環境取證工具鏈（2026-12-11 新工作流）

`gh workflow run daily-update --ref <fix-branch> -f group=tw-etf -f mode=force`——**branch 上 job 不推送**（推送條件 `github.ref_name == 'main'` 擋住）＝零副作用的遠端環境取證；`mode=dry-run` 只記錄不執行。方法論：adapter 加分類統計／原始欄位 print（不得截斷）→ push → dispatch → GHA log 取證 → 依證據改判 → 再 dispatch 驗證。適用：VPS 不可達但 GHA 可達的來源（BlackRock Akamai 分流）、判別同代碼跨環境行為差異（MoneyDJ charset）。#395 四輪迭代（mojibake 診斷→現金分類→Asset Class 對帳→RIO Exchange 消歧）全程由此驅動，詳見 repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md` 2.7。

**持股資料補齊（第二階段）**：①VPS 可達來源＝VPS 直跑 `--only`；②VPS 403 來源（BlackRock）＝daily-update tw-etf job 的**條件式 artifact step**（`workflow_dispatch && ref_name != 'main'`——main/schedule 永不觸發）上傳 etf-holdings.json → `gh run download -R` 合併。⚠️ feature branch 獨立 workflow **無法 dispatch**（workflow 檔須在 default branch——GitHub 平台限制）。⚠️ `--safe-write` 重建 status 檔會**附帶刷新 trading_status**（stocks 恢復 active 但 status 是 suspended 時＝靜默改狀態）——只補 holdings 段時回退改手工 patch。⚠️ history 快照唯一鍵**須含 stock_name**（舊鍵讓 SAN×2/RIO×2 撞號列互相覆蓋、靜默丟行——已修為四元鍵）。

**四網站可爬性評估（第四階段，2026-12-11 實測，00996A 持股）**：

| 網站 | HTTP | 持股 | 日期 | 結論 |
| --- | --- | --- | --- | --- |
| CMoney `cmoney.tw/etf/tw/00996A` | 200 | JSON 前十大 52.02% | 2026/10/19（舊 2 月、日期語意不明） | **不進備援鏈**（無持股基準日＋僅樣本），僅記錄，不新增 adapter |
| MoneyDJ `Basic0007?etfid=00996A.TW` | 200 | ❌ 無 00996A（00419A 有） | — | 站方未收錄，不納入 |
| 鉅亨網 `cnyes.com/twstock/00996A/summary/overview` | 200 | ❌ 無持股表（四路徑＋NEXT_DATA＋api.cnyes.com 均無） | — | 此 URL 不可用，不納入 |
| nStock `nstock.tw/stock_info?stock_id=00996A&status=10` | 200 | ✅ Nuxt payload 51 檔含張數/比例/增減 | 2026-10-31（舊 6 週站方停滯） | **鏈尾備援**：`fetch_nstock` 已實裝（參數表還原 Nuxt 變數壓縮、查無 null）；`FALLBACK_SRCS=[MEGAFUNDS, POMOCK, NSTOCK]` ——popostock 繼續主備援（每日更新＋與官方股數交叉驗證），n=null |

**009834/009835 補資料評估（2026-12-11，Ivan 提供 nStock＋CMoney 網址）**：現有正式資料已是官方完整版（009834 62 檔、009835 100 檔，BLACKROCK asof=2026-12-10）。實測：①**nStock** 對此二檔回 HTTP 200 但 payload `"成分股":{}` 空殼（僅產業分佈更新日期 20261204）——國外成分證券型 ETF 無明細，不可取得、不新增 adapter；②**CMoney** 僅 constituent 前十大（009834 含 C_NTD 現金合計 69.46%、009835 合計 52.68%）且**整頁無日期字串**——逐筆權重與官方 12-10 完全一致（即時性可作交叉驗證參考），但無基準日不得冒充 asof、樣本不完整不得覆寫——**不進備援鏈**，僅存檔。結論同 §2.7.8 CMoney 00996A 語意。詳見 repo docs §2.7.9。

### 各投信 ETF 可獲取性總表（2026-11-23 實測，361 檔）

官方直出＝純官方 PCF；混合＝官方持股＋CMoney 補充（元大/富邦）；CMoney 前 10 大＝備援樣本。搭配：保管費 359/361（MoneyDJ 實抓 `integrate_etf_extras.py`）、官方持股總數僅標 73 檔（CMoney 樣本數不冒充總數）。

| 發行商 | 發行 | 官方直出 | 混合 | CMoney | 無資料 | 狀態 |
|---|---|---|---|---|---|---|
| 國泰 | 44 | 31 | — | 13 | — | ✅（付費版 B 尾 13 檔無 PCF 報表） |
| 富邦 | 51 | 11 | 13 | 27 | — | ✅ 破解 |
| 元大 | 50 | — | 37 | 13 | — | ✅ 破解（混合） |
| 群益 | 29 | 4 | — | 25 | — | ✅（A 尾） |
| 復華 | 22 | 4 | — | 18 | — | ✅（A 尾） |
| 台新 | 22 | 3 | — | 19 | — | ✅（A 尾） |
| 中信 | 35 | 3 | — | 32 | — | ✅（A 尾） |
| 統一 | 11 | 4 | — | 7 | — | ✅（A 尾） |
| 野村 | 11 | 3 | — | 8 | — | ✅（A 尾） |
| 安聯 | 4 | 4 | — | — | — | ✅ 100% |
| 第一金 | 6 | 2 | — | 4 | — | ✅（A 尾；無清單端點→ID 掃描） |
| 凱基 | 18 | 1 | — | 17 | — | ✅（A 尾） |
| 永豐 | 13 | 1 | — | 12 | — | ✅（A 尾） |
| 聯博 | 3 | 1 | — | 2 | — | ✅（A 尾） |
| 玉山 | 5 | 1 | — | 4 | — | ✅（A 尾） |
| 摩根 | 2 | 1 | — | 1 | — | ✅ **已修復＋破解**（PR #36 權重/日期修復；PR #107 2026-12-11：跨交易所撞號 SAN/UNI 複合判重，GHA 實證 00422A 222 檔 asof=12-10） |
| 兆豐 | 10 | — | — | 10 | — | 🧪 已實作，資料中心 IP 403（三次確認）；00996A 維持 stale（11-24 資料保留） → **POPOSTOCK**（第三方轉載官方揭露，每日更新、股數與 MEGA 官方資料交叉驗證一致，主備援） → **NSTOCK**（Nuxt payload 51 檔完整、2026-10-31 站方停滯，鏈尾備援；src=fetch_nstock 已實裝於 `fix/etf-holdings-sources-395`） |
| 聯邦 | 2 | **2** | — | — | — | ✅ **已整合**（USITC PCF，2026-11-24 上線，含期貨分離） |
| 大華銀 | 6 | **6** | — | — | — | ✅ **已整合**（UOBAM PCF，2026-11-23 上線，自訂 CA bundle 全憑證驗證） |
| 富蘭克林華美 | 6 | 2（月報 top10） | — | 4 | — | ✅ **月報層已整合**（FTFT_MONTHLY：00905/00961 官方前十大；海外/債券型月報無代號保留 CMoney） |
| 貝萊德 | 4 | — | 2 | 2 | — | ✅ **已破解**（PR #107 2026-12-11：**VPS 403 但 GHA runner 可達**——009834 62 檔/009835 100 檔實證；Asset Class「指數股票型」＝頁面投資標的數，RIO 雙重上市消歧） |
| 華南永昌 | 3 | — | — | 3 | — | 🔴 SysLogin 授權門檻（不逆向，維持 CMoney） |
| 街口 | 2 | — | — | 2 | — | 🔴 端點已破（GetFundFileLink）但月報＝簡式無持倉 → 維持 CMoney |
| **合計** | **361** | **83** | **50** | **226** | **2** | **133 檔官方持股（37%）** |

### 非主動式 6 家投信爬蟲方法與結果（2026-11-23/24 實測；全文見 skill 附錄 B）

| 投信 | 端點／方法 | 陷阱與狀態 |
|---|---|---|
| 聯邦 ✅ | POST `usitc.com.tw/CustCenter/BuyBackList` form `{FundNo=ETF代號, sDate=YYYYMMDD}`（往回試 4 日，免登入） | 4 張表：申贖公告（淨值/受益單位）→期貨表→成分股（代號/名稱/股數/權重）。期貨**不混入持股**（語意分離）；海外代號「CHYM US」剝國別後綴（同台新）。腳本 `fetch_etf_holdings_usitc.py`、src=USITC、測試 13 項 |
| 大華銀 🟡 | GET `uobam.com.tw/api/WebSite/pcfexcel/{基金ID}/{YYYYMMDD}`→XLSX。React 頁面下拉需 **native setter** 觸發（直接改 .value 不觸發 state）。基金ID：00918=88329556、009815=00648622、009829=00719554、00959B=00515073、00983B=00580860、00984B=00580854 | ⚠️ server 只送 leaf 缺中繼（verify error num=20/21），issuer=Chunghwa Telecom GCC R46 OV TLS CA 2025——**禁止 verify=False 進正式流程**，需自訂 CA bundle（AIA 檔伺服器 520 拒資料中心 IP、crt.sh 限流）。涵蓋率實測 98.0~99.8%（債券型 73/40/66 筆）。`fetch_etf_holdings_uobam.py` 就緒，缺 bundle 即明確退出 |
| 富蘭克林華美 🟡 | GET `ftft.com.tw/official/api/newetf/Fund/GetFundId?FtftId={商品頁id}`→fundId（00899=1、00905=2、00961=3、00982B=5、00986B=7、009831=8）；Fund0=基本資料（含費用三欄）、Fund1=申贖、Fund4/5=指數、Fund6=檔案（說明書＋**基金月報 PDF**） | Nuxt 3 全客戶端渲染（SSR payload 空）。「匯出Excel」下載鏈路已通（實得成分股調整表 XLSX）；**月報＝官方前十大**（Upload/BasicInformation/68130-68162.pdf）可作降級層取代 CMoney top10。Fund3/List（持股權重）需 .NET PageManager 參數，body 未定位（fetch 閉包快取攔不到）→ 整合時 headless 攔 |
| 華南永昌 🔴→🟡 | API base `/WEB_API/HN_OW_PROD`（Nuxt config 直出），需先 `Auth/SysLogin` 換 token | client id 未公開（"Wrong client id!"）——**不逆向**（誠信紅線）；瀏覽器渲染頁含完整持股＋期貨＋現金，但 requests 直連 401。新線索 newweb-pro.hnitc.com.tw **DNS 不可達**未證實。**12-04 進展（Ivan 提供 hnfunds.com.tw 官網）**：009808 商品頁 `/etf/overview/009808` headless 渲染成功（515 行、每日淨值 26.91@12-03），頁面內文官方聲明「基金每日公告投資組合與即時淨值」＝資料存在；`ETF/FundDtl/009808`、`ETF/DivHis/009808/{page}/{n}` 為 GET 型但需 token（裸 GET 401——不仿造）；資產配置 tab（`div.basicTab`）點擊後仍顯示基本資料，持股明細 DOM 位置待深挖。**瀏覽器渲染路線不需 token 的部分可行，維持 CMoney 至 DOM 路線落地**。詳見 repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md` 2.2 |
| 貝萊德 ✅ | VPS `blackrock.com/tw` 403 Akamai，但 **GHA runner 200 可達**（12-11 三次確認） | 「資料中心 IP 全封」結論僅對 VPS 成立——GHA 每日工作流已實作並實證（009834 62 檔/009835 100 檔，asof=12-09）；Asset Class 口徑與 RIO 雙重上市消歧見上方方法表。詳見 repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md` 2.7.2 |
| 街口 🟡 | 官網 **jkoam.com**（Ivan 2026-11-23 提供；sfund.com.tw 已 NXDOMAIN 作廢）。Angular SPA，同源 `/webapi/api/Fund/*`（GetFundDetailPage 等）；00992B→`etf-info/62`、00715L→`etf-info/39` | 檔案端點 GetFundFileLink 回 500（body 結構待解）。00715L 為**期貨槓反 ETF**：完整性標準＝期貨契約/名目曝險/保證金/現金，非股票持股數。**12-04 進展**：**00693U→`etf-info/34`**（tab 1-6 headless 渲染成功），資料內容 DOM 實錘（@2026-12-03）：基金資產配置（淨資產 1,010,685,733、期貨名目 100.20%、保證金/存款 TWD/USD 明細）＋**期貨部位 `S_202701｜202701 黃豆期貨｜487.00 口｜100.2%`**＋申購買回清單（**tab=6 含日期選擇器＝歷史可查**）＋每日淨值 22.88。API 全 POST 型（GetFundConstituent/GetFundTradeInfo/GetFundNAVvsPrice，GET 405——未經允許不執行）。00763U 商品頁 id 待定位（ETF 總覽需 SPA 內部導航）。**瀏覽器渲染＋DOM 解析路線可行（不需家用 IP）**。詳見 repo `docs/TAIWAN_OFFICIAL_DATA_SOURCES.md` 2.1 |

**資料誠信紅線（2026-11-23 Ivan 指示，永久）**：① 禁止 verify=False 進正式流程——憑證鏈不完整時補中繼組自訂 CA bundle（大華銀已照此落地：secure.globalsign.net 鏡像取 R46 中繼，bundle 存 repo skills/data/certs/uobam-bundle.pem） ② 不繞過 WAF 403／授權 401（不逆向 client id）——維持 CMoney 或直接向投信索取 ③ PCF＝申贖組合非完整持股，一律標 PCF＋涵蓋率 ④ 正式數字需獨立核對（投信公告或 TWSE 申贖檔）才標 official（TWSE ETFPCF 端點參數待探，列待辦）⑤ 域名/端點無法確認時請用戶提供，不以猜測替代

### 台股分類指數官方收盤：MI_INDEX type=IND（2026-12-12 實測，免 key）

TWSE `BFIAMU`（分類指數日成交量值）欄位僅 [分類指數名稱, 成交股數, 成交金額, 成交筆數, **漲跌指數**]——**無收盤欄**（2026-11-27 的 1,685,421 回補量級錯誤即誤填漲跌/量值欄，當週即被覆寫失效）。真收盤走 MI_INDEX 指數表：

| 項目 | 內容 |
|---|---|
| 主要端點 | `https://www.twse.com.tw/exchangeReport/MI_INDEX?response=json&date=YYYYMMDD&type=IND` |
| 備援端點 | `https://www.twse.com.tw/rwd/zh/afterTrading/MI_INDEX?date=YYYYMMDD&type=IND&response=json`（12-09/10/11 三日與主要端點回傳 byte-identical） |
| 官方頁 | `https://www.twse.com.tw/exchangeReport/MI_INDEX?response=html&type=IND&date=YYYYMMDD` |
| 頂層結構 | keys=`[tables, type, params, stat, notes, date]`；目標在 `tables[0]`「價格指數(臺灣證券交易所)」；`stat='OK'` |
| 欄位 | `[指數, 收盤指數, 漲跌(+/-), 漲跌點數, 漲跌百分比(%), 特殊處理註記]`——收盤指數與漲跌點數為**不同欄** |
| 解析 | 收盤指數去逗號即真收盤；漲跌點數為絕對值，符號在 `漲跌(+/-)`（JSON 內含 `<p style='color:green'>-</p>` 須剝 HTML）或 `漲跌百分比(%)` 正負；`prev_close = 收盤 − 帶號點數` |
| 對應關係 | `^TWIIE` ↔ **電子工業類指數**、`^TWIIF` ↔ **金融保險類指數**（MKLAB 顯示名「電子指數/金融指數」為舊雅虎名，官方正式名以上述為準） |
| 身分核對（不靠名稱相似） | MI_INDEX 漲跌點數與 BFIAMU 漲跌指數絕對值逐日精確一致（2026-12-11：電子 138.08、金融 87.51）；收盤序列串接 `close[t]−close[t-1]==漲跌點數[t]` 10/10 通過（12-04→12-11 六日）；量級比加權指數 0.0616/0.0811（三日皆在 0.01–1.0 帶先前誤填的 1,685,421 為 91 倍） |
| 三日實證 | 12-11 電子 2,268.16 / 金融 2,987.35；12-10 2,406.24 / 3,074.86；12-09 2,396.48 / 3,045.90——與官方 HTML 頁逐值完全一致；深歷史 20261116、20261113、20261016 皆可取（chg_20d 歷史回補可行；`data/indices-history` 現僅 7 檔且兩指數恆 null） |
| 陷阱（fail-closed 要點） | ①`tables[3]` 是**報酬指數**：電子工業類報酬指數 4,700.27 ≠ 價格指數 2,268.16——須精確名稱比對，禁子字串 ②非交易日 `stat='OK'` 但 `tables[0].data` 為空（datalen=0）→ 判缺失不得只看 stat ③未來日期 `stat='查詢日期大於今日，請重新查詢!'`、`tables=[]` ④BFIAMU `day` 參數被忽略恆回最新交易日（僅當日核對可用） |

接線注意（`skills/data/fetch_data.py` `run_indices()`）：現行純 yfinance 分支，`fetch_one` 回 None → `build()` 寫 null（1603–1610 行，誠實缺漏，**禁止改成保留舊值**）。官方分支須 config 驅動（來源類型＋官方名欄位）；單日查詢給不出 chg_20d——上線前須定案歷史來源（逐日抓 21 天帶 sleep 限流，或 indices-history 快照累積＋種子）並在測試斷言 chg_20d 非 None 路徑；寫入前做量級健全檢查。Yahoo `^TWIIE/^TWIIF` 已 404 下架；`^TWII` yfinance 值與官方發行量加權股價指數 12-09/10/11 精確一致（36,814.39 等），大盤維持現路即可。

## 三、四大指數替代 ETF 持股（`index-holdings` job）

每月更新一次（`freq=monthly`，抓到後 25 天內自動跳過），來源依序嘗試，產出於 `data/index-holdings/*.json`：

| ETF | 主要來源 | 備援（依序） | 2026-11-03 實測產出 |
|---|---|---|---|
| VOO（S&P 500） | Vanguard 官方 JSON `investor.vanguard.com/irr/funds/profile/VOO-AdditionalFundData` | 手動檔 → TickerInside | 501 檔、98.71%、基準日 2026-09-30 |
| DIA（道瓊） | SSGA 官方 XLSX（檔名必須含 `-en-`） | TickerInside → stockanalysis | 30 檔、99.95% |
| QQQ（那斯達克100） | Invesco 公開 API `dng-api.invesco.com/cache/v1/accounts/en_US/shareclasses/46090E103/holdings/fund?idType=cusip&productType=ETF` | TickerInside → stockanalysis | 101 檔、99.84%、基準日當日 |
| SOXX（費半） | 官方 iShares 下載檔（人工放入 `data/raw/official/SOXX_holdings.xls`，45 天期限） | TickerInside → stockanalysis → iShares URL（僅參考） | 30 檔、99.83%、基準日 2026-11-02 |

### 各發行人的實測狀態

- **Vanguard**：`{TICKER}-AdditionalFundData` 回傳 JSON（約 420KB），持股在 `holdingDetails.equityHoldings`，基準日 `holdingDetails.asOfDate`（每月公布）。同格式可用於 VTI／VUG／VTV／BND（尚未納入自動流程）。
- **SSGA（DIA）**：官方 XLSX 可用（`holdings-daily-us-en-dia.xlsx`，每日公布）；無 `-en-` 的舊網址為 404。
- **Invesco（QQQ）**：官方持股**頁面**對非瀏覽器一律 406、且表格由 JS 載入；同名 `action=download` 雖回 200 但 Content-Type 是 `text/html`（415KB 網頁），**不是 CSV、不能用 `pandas.read_csv()`**。真正可用的是網站背後的公開 API `dng-api.invesco.com`（免 key、免瀏覽器）。
- **iShares／BlackRock（SOXX）**：`latest-holdings.csv`、舊式 `.ajax?fileType=csv`、產品頁、BlackRock 鏡像**全部 403 Access Denied**（Akamai）。實測判斷依據是**來源 IP 屬資料中心**，不是 UA／標頭 —— 帶完整瀏覽器標頭無效，連本機的真實瀏覽器（headless Chrome）也被擋（回應含 `Reference #18.4752cd17…`）；本機 IP 為 `172.104.105.71`（Linode）。**檔案本身沒問題**（含代號、名稱、產業、市值、權重、股數），缺的是能通過 Akamai 的存取方式；GitHub Actions runner 同為資料中心 IP，因此 CI 無法繞過。
  - **替代方案（已實作）**：人工下載後放到 `data/raw/official/SOXX_holdings.xls` → 優先被使用，設 `max_age_days=45`（超過 45 天未更新自動跳過、改用自動來源；檔案不存在也只是跳過）。**2026-11-03 已由 Ivan 提供並放入 repo**。
  - **官方檔案的格式陷阱（實測）**：檔名是 `.xls`，內容其實是 **Excel 2003 XML（SpreadsheetML）** —— `pandas.read_html()` 讀不到（不是 HTML 表格）、`pandas.read_excel()` 回 `Excel file format cannot be determined`；且檔內含**未轉義的 `&`**（官方連結屬性如 `?type=ishares&style=All`），標準 XML 解析器直接 `ParseError`（Excel 自己容忍）。解法：`parse_spreadsheetml()` 用 `xml.etree` 解析並先修掉非實體的 `&`，支援 `ss:Index` 跳欄。
  - **只取股票部位**：官方檔除 30 檔股票外還有 `USD CASH`、`XTSLA`（貨幣市場基金）、`WFFUT`（現金擔保品）、`IXTZ6`（期貨）共 4 列（權重 0.17%），由 `filter_equity_only()` 依 `Asset Class` 欄濾除；`Fund Holdings as of`（Nov 02, 2026）寫入產出的 `holdings_asof`。
  - **自動備援**：TickerInside（完整 30 檔、`source_layer=issuer`、基準日 2026-11-02）在人工檔過期或不存在時接手。

## 四、共同備援：TickerInside

- **網址模板**：`https://tickerinside.com/api/v1/fund/{ticker}.json`（另有 `.csv`：`fund,holdings_as_of,source_layer,ticker,weight_pct`）。
- **格式**：`holdings` 是「代號: 權重%」的**扁平字典**（如 `{"AMD": 9.2357}`），另有 `holdings_asof`、`source_layer`、`cite_as`。
- **覆蓋**：支援大量美國 ETF；四檔指數替代 ETF 皆可用。
- **新鮮度差異大（重點）**：`source_layer=issuer`（發行人當期資料，如 SOXX／DIA）與 `source_layer=sec_nport`（SEC N-PORT 季報，如 VOO 資料日 2026-06-30、QQQ 同）**並存** → 使用時必須讀 `holdings_as_of`，**不要假設每日更新**。
- **使用條款**：要求標註來源（`cite_as` 為建議字串）；mklab-stock 會把它寫進產出檔的 `attribution` 欄位。

## 五、SEC EDGAR（美國財報，尚未接入）

官方文件：<https://www.sec.gov/search-filings/edgar-application-programming-interfaces>

可提供：公司營收（Revenues）、淨利（NetIncomeLoss）、EPS（Basic／Diluted）、資產負債表、現金流量表、季報 10-Q、年報 10-K。

| 端點 | 用途 |
|---|---|
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | 一次取回公司所有 XBRL 科目與各期間數字 |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/{tag}.json` | 單一科目歷史序列（如 `us-gaap/Revenues`） |
| `https://data.sec.gov/api/xbrl/frames/us-gaap/{tag}/USD/CY2024.json` | 跨公司同期比較 |
| `https://data.sec.gov/submissions/CIK##########.json` | 申報清單（10-K／10-Q 日期與文件連結） |
| `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={cik}&type=10-K` | 人工查詢頁 |

- **CIK**：10 碼零填充（Apple = `0000320193`；Invesco QQQ Trust = `0001067839`）。

### 存取規範（SEC 官方要求）

| 項目 | 規定 |
|---|---|
| API key | **不需要申請** |
| User-Agent | 必須合規且能識別請求程式與聯絡方式：**程式名稱＋版本＋可聯絡的 Email**。SEC 會在服務使用異常時依此聯絡資料使用者，因此**不接受隨意編造的聯絡信箱** |
| UA 範例 | `MKLAB Stock evan.hsia@gmail.com` |
| 速率 | SEC 規定**每秒不得超過 10 次**；mklab-stock 更保守，**建議控制在每秒 2～3 次** |

```python
headers = {
    "User-Agent": "MKLAB Stock evan.hsia@gmail.com",
    "Accept-Encoding": "gzip, deflate",
    "Host": "data.sec.gov",
}
```

- **實測（2026-11-03）**：自訂 UA（未含 email）**一律 403 Forbidden** —— 與 SEC 規定一致；帶瀏覽器 UA 可通過，但正式接入必須使用合規 UA（`MKLAB Stock evan.hsia@gmail.com`）。
- **狀態**：聯絡 email、端點、格式、CIK、速率規範皆已具備，程式面尚未接入。要啟用需先決定要抓哪些美股標的與存放位置（例如 `data/us/us-fundamentals.json`）與對應 job。

## 六、登記備用（尚未納入自動流程）

- Vanguard：VTI／VUG／VTV／BND（`{TICKER}-AdditionalFundData`，同 VOO 解析器，要用時加一筆設定即可）。
- stockanalysis.com：`https://stockanalysis.com/etf/{ticker}/holdings/`，伺服器端渲染、免 key，但免費層只有前 25 大持股（權重可能僅 71%）。

## 七、維護方式（實際生效的設定在哪裡）

| 檔案 | 內容 |
|---|---|
| `data/index-proxy.json` | 四檔 ETF 的**來源順序**與**逐來源驗證門檻**（`expected_min`／`expected_max`／`min_weight_total`）—— 討論來源時以這裡為準 |
| `data/etf-source-urls.json` | 來源清單、格式、角色、實測狀態（含不可用原因）與 SEC EDGAR 端點 |
| `skills/data/fetch_index_holdings.py` | 解析器：`parse_vanguard`／`parse_invesco`／`parse_tickerinside`（JSON）、`parse_table`（HTML／CSV／XLSX） |
| `data/raw/twse-openapi-full.md` | TWSE OpenAPI 完整清單原文（repo 版） |

設計重點：同一檔 ETF 的不同來源完整度差很多（QQQ 官方 API 101 檔 vs 免費層前 25 大），因此**門檻逐來源覆寫**，避免部分資料靜默通過驗證；產出檔一律記錄 `source`、`holdings_asof`、`attribution`。

## 附錄：來源驗證原則（通用，實測得來）

1. **HTTP 200 不等於成功**：下載後必須同時檢查 `status_code`、`Content-Type` 與 body 開頭（前 100 字元），內容符合預期格式才進解析流程。
   - 實例：Invesco `action=download` 宣稱持股 CSV，HTTP 200 但 Content-Type 是 `text/html`（415KB 網頁），`pandas.read_csv()` 當然解析不了。
   - 已實作：`check_content_type()` 在來源宣告為 CSV 卻回 HTML／JSON 時直接報錯並附開頭內容；所有解析失敗訊息都帶開頭 100 字元。
2. **副檔名不可信**：iShares 的 `.xls` 實際是 Excel 2003 XML（SpreadsheetML），且含未轉義的 `&` —— 必須看內容判斷格式（`parse_spreadsheetml()`）。
3. **403 要先分辨是「標頭問題」還是「IP 問題」**：多組標頭 + 真實瀏覽器都失敗、且主機是資料中心 IP → 屬 IP 型封鎖，換 UA／cookie 都沒用。
4. **人工檔案要有期限**：人工放入的官方檔案（`manual_upload:`）一律設 `max_age_days`，過期自動跳過並讓自動來源接手，避免舊檔長期擋住自動來源。
5. **來源自帶的基準日一定要記錄**：不同來源新鮮度差很多（`issuer` 當期 vs SEC N-PORT 季報差數月），產出檔一律寫入 `holdings_asof`。
6. **部分資料要驗證完整度，而不只是「有沒有資料」**：同一檔基金的不同來源完整度可能天差地遠（QQQ 官方 101 檔 vs 免費層前 25 大），因此**門檻逐來源覆寫**，避免部分資料靜默通過。

## 相關頁面

- [[resources/twse-openapi-full|TWSE OpenAPI 端點完整清單（143 端點／2,015 欄位）]]
- [[resources/twse-openapi-endpoints|TWSE OpenAPI 端點總覽]]
- [[resources/corporate-actions|公司行為登記表]] — 分割／反分割／減資的官方查證管道（TWTBAU1 停牌區間、MOPS 公告鏡像）
- [[resources/resources-index|資源鏈結索引]]
