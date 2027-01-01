---
title: "Log"
description: "Obsidian Vault 維護日誌"
summary: "所有維護、修復、新增、刪除操作的記錄，含 database 結構重整"
type: log
status: active
tags: [pkm]
created: 2026-06-21
updated: 2026-06-23
---

# Obsidian Vault 維護日誌

## [2026-06-27] update | 新增 obsidian/ 資料夾 + tags 重整
- **原因**：Obsidian 主題頁面散落各處，需統一分類管理
- **動作**：
  - 建立 `obsidian/` 資料夾
  - 搬動 7 個 Obsidian 主題頁面至 `obsidian/`（obsidian-cms, obsidian-web-editing-solutions, obsidian-website-deployment, obsidian-wiki-conventions, obsidian-webdav-sync, vps-obsidian-blog-deployment, vps-obsidian-blog-deployment-v2）
  - 已搬動頁面移除 `obsidian` tag（路徑已表達分類）
  - 留在原地的非 Obsidian 主題頁面移除 `obsidian` tag（13 個檔案）
  - 更新 schema.md Layer 2 列表、folder-structure.md、index.md、obsidian-lint skill
  - 建立 `obsidian/obsidian-index.md`
- **結果**：obsidian/ 資料夾建立，7 頁搬動完成，tags 統一

## [2026-06-27] update | flow tag 重新命名為 workflow
- **原因**：統一 tag 命名，log.md 中 35 個核心標籤已使用 `workflow`，但 frontmatter-rules 和所有頁面 frontmatter 仍用 `flow`
- **動作**：將所有頁面 frontmatter 中的 `flow` tag 替換為 `workflow`（共 21 個檔案）
- **結果**：`flow` → `workflow` 全站統一

## [2026-06-27 12:00] database 結構重整 + wiki 新增 cron-list 頁面

**觸發**：用戶要求將 stock_fundamentals 合併至 stock_overview，daily_prices 只保留最新日期

**資料庫結構變更**：
- 刪除 `stock_fundamentals` 表格（1,054 筆資料已合併至 `stock_overview`）
- `stock_overview` 新增欄位：gross_margin, net_margin, debt_ratio, eps
- `daily_prices` 只保留最新日期（2026-06-25，1,368 rows）
- 新增日期表格：daily_prices_20260618、daily_prices_20260622、daily_prices_20260623、daily_prices_20260624（最多 5 個交易日）
- 資料庫路徑確認：`/root/Documents/database/tw_stock_all.db`

**Skill/腳本同步更新**：
- `init_db.py`：移除 stock_fundamentals 表格，stock_overview 新增 4 個基本面欄位
- `update_batch_2.py`：從寫入 stock_fundamentals 改為 UPDATE stock_overview
- `update_batch_3.py`：完整性檢查改為查 stock_overview 新欄位
- `update_batch_1.py`：移除 stock_fundamentals 表格建立
- `SKILL.md`：表格結構、自動化更新目標、Pitfall 等 8 處更新
- `references/batch_update_scripts.md`：batch_2 說明更新

**obsidian-lint 修正**：
- 白名單從 22 個 key 縮減至 8 個（只保留 schema 規範的 key）
- 修正後正確檢出 468 處違規（之前白名單太寬全部放過）
- 已批次清理所有違規 key（priority/aliases/date/publish/draft/related/source/due/review/version）

**新增 wiki 頁面**：
- `skills/cron-list.md`：Cron Job 列表，記錄 8 個排程任務的狀態、類型、執行時間與備註
- 已更新 skills-index.md 加入 cron-list 連結

## [2026-06-27 12:30] finance 目錄建立 + 20 篇筆記遷移

**觸發**：用戶要求在 Obsidian Vault 根目錄新增 finance/ 資料夾，將所有 tags 含 finance/tw-stock/stock 的筆記遷入

**執行動作**：
- 新增 `finance/` 目錄（Layer 2）
- 遷移 20 篇筆記：concepts/（11 篇）、entities/（6 篇）、queries/（3 篇）、skills/（1 篇）
- 新增 `finance/finance-index.md` 索引頁面
- 更新 `schema.md` Layer 2 目錄列表加入 `finance/`
- 更新 `index.md` 加入 finance 節點（20 篇）
- 更新原目錄 index：concepts-index（移除 11 篇）、entities-index（移除 6 篇）、queries-index（移除 3 篇）、skills-index（移除 1 篇）

**教訓**：大量搬移筆記時，必須同步更新所有相關 index 檔案，否則會產生孤立節點

**教訓**：
- lint 腳本白名單必須與 schema 規範完全一致，否則違規不會被抓到
- 資料庫結構變更時，所有 skill、腳本、references 必須同步更新

## [2026-06-25 10:00] 新增文章 + skill 整併 + 頁面搬移 + lint 修正 + WebDAV 權限修正 + Tags 規範
- **原因**：閱讀 Hermes Agent Curator 官方文件後用戶要求摘要並寫入 wiki；執行 daily-news 系列整併；skill 相關頁面搬移至 skills/；修正 lint 腳本缺陷；WebDAV 403 權限修正；Tags 規範更新
- **Tags 規範**：
  - 整個 Vault 核心 tag 上限從 35 個精簡至 **32 個**，禁止新增
  - 單一頁面最多 10 個 tag
  - 已更新 schema.md + frontmatter-rules.md + obsidian-lint skill 三處
  - 批次替換 132 個頁面的非核心 tag → 35 個核心列表
- **新增**: hermes-curator（concepts/）
- **整併**:
  - `daily-news-stock-market` → 合併至 `daily-stock-news`
  - `daily-news-unified` 更新為頂層聚合器
- **搬移**（7 個頁面從 concepts/entities → skills/）:
  - `concepts/skill-usage-protocol.md` → `skills/skill-usage-protocol.md`
  - `concepts/skill-script-architecture.md` → `skills/skill-script-architecture.md`
  - `concepts/obsidian-wiki-skill.md` → `skills/obsidian-wiki-skill.md`
  - `concepts/python-in-skill-implementation.md` → `skills/python-in-skill-implementation.md`
  - `concepts/cron-architecture-roles.md` → `skills/cron-architecture-roles.md`
  - `concepts/manus-use-cases.md` → `skills/manus-use-cases.md`
  - `entities/blave-quant-skill.md` → `skills/blave-quant-skill.md`
- **lint 腳本修正**:
  - 加入 `status:` 必填檢查
  - 加入 frontmatter key 白名單檢查
  - 加入 title/description/summary double quote 檢查
  - v3.2.8：完整 frontmatter 自動修正

---

## [2026-06-26 17:30] system-fix | obsidian-lint v3.4.0 + schema v3.4

**觸發**：Quartz GitHub Actions 部署失敗，`note-properties` 插件 `transformer.ts:169` 報 YAML 語法錯誤

**根本原因**：2 個 Vault 檔案（fred-economic-data.md, sp500-components.md）的 `tags:` 鍵缺失，列表項縮排在 `description` 下方，yaml.load() 拋出 `YAMLException` 導致 build 完全失敗

**修正項目**（三處同步）：
1. **obsidian-lint.py**：新增步驟 3b — `yaml.safe_load()` 全域結構驗證（遍所有 .md 檔案）
2. **schema.md**：
   - 版本 3.2 → 3.4
   - 新增 §3b「YAML 縮排結構錯誤 — key 缺失」完整規範
   - Frontmatter Safety 加入 key 缺失錯誤模式
3. **frontmatter-rules.md**：
   - 新增「YAML 結構完整性（必驗證）」章節
   - Success Criteria 加入「所有頁面皆是合法 YAML（通過 yaml.safe_load 驗證）」
4. **obsidian-lint skill**：更新到 v3.4.1，Pitfall 20 補充觸發場景，新增 Pitfall 21

**自動修復**：2 個檔案補回 `tags:` 鍵

**教訓**：`if 'tags:' in txt` 只能確認 key 字串存在，不能驗證結構合法性。必須用 `yaml.safe_load()` 做實際解析測試。
- **WebDAV 權限修正**:
  - `skills/` 目錄 403 問題：Agent 以 root 建檔，Nginx 以 www-data 運行 WebDAV
  - 已修正 `skills/` 全部子目錄權限為 `root:www-data` + `g+rwx`
  - **規範化**：schema.md 新增「WebDAV 寫入權限」章節、obsidian skill Post-creation checklist 加入步驟 0（chown + chmod）
  - 版本升至 v3.2.8
- **自動修復**: status 75 個、frontmatter 格式 149 個
- **結果**: 6 → 5 個新聞 skill；skill 相關頁面集中管理

## [2026-06-24 10:00] 新增文章
- **原因**：閱讀 Awesome DESIGN.md GitHub repo 後用戶要求摘要並寫入 wiki
- **新增**: [[awesome-design-md]]（concepts/）

## [2026-06-24 10:00] 新增文章
- **原因**：閱讀 Awesome DESIGN.md GitHub repo 後用戶要求摘要並寫入 wiki
- **新增**: [[awesome-design-md]]（concepts/）

## [2026-06-23 14:28:29] lint | 全部通過
- **原因**：定期巡檢
- **結果**：孤立節點 0/144、大型頁面 0、壞連結 0、Frontmatter 缺失 0

## [2026-06-23 14:22:02] lint | 全部通過
- **原因**：定期巡檢
- **結果**：孤立節點 0/144、大型頁面 0、壞連結 0、Frontmatter 缺失 0

## [2026-06-23 14:03:38] lint | 3 large_pages
- **原因**：定期巡檢
- **結果**：發現 3 個大型頁面（manus-use-cases、stock-data-sources、hermes-agent-backup），已拆分處理

## [2026-06-23 02:38:48] lint | 3 large_pages
- **原因**：定期巡檢
- **結果**：同上，待處理

## [2026-06-23 02:37:36] lint | 3 large_pages | 1 unsafe_summary
- **原因**：定期巡檢
- **結果**：發現大型頁面和 unsafe summary

## [2026-06-23 01:18:11] lint | 3 large_pages
## [2026-06-23 01:17:05] lint | 3 large_pages | 1 unsafe_summary
## [2026-06-23 01:16:07] lint | 6 missing_fields | 3 large_pages | 6 unsafe_summary
## [2026-06-23 01:01:36] lint | 6 missing_fields | 3 invalid_type | 3 invalid_status | 3 large_pages | 2 weak_hubs | 9 unsafe_summary
## [2026-06-23 01:00:35] lint | 6 missing_fields | 3 invalid_type | 3 invalid_status | 3 large_pages | 2 weak_hubs | 9 unsafe_summary

## [2026-06-22 04:14] migrate | Quartz content symlink → 實體資料夾
- **原因**：Quartz/content 為 symlink 指向 Vault，git 不追蹤內建檔案，Vault 變更無法觸發 GitHub Pages 更新
- **動作**：
  - 備份 symlink → content_symlink_20260622
  - 建立實體 content/ 資料夾
  - rsync Vault → Quartz/content（排除 .git/.obsidian/publish/ivan-notes）
  - 驗證 141 個 markdown 檔案數量一致
  - .gitignore 加入 content_symlink_*
- **結果**：147 files changed, 10458 insertions → push 成功（00f0dc8）

## [2026-06-22 06:17] fix | Quartz YAML frontmatter 修復
- **原因**：GitHub Actions build 失敗，4 個檔案 frontmatter 含 wikilink、1 個檔案 summary 含特殊字元未加 quote
- **動作**：
  - financial-preferences.md、fred-economic-data.md、nvidia-build-safety-models.md、sp500-components.md：將 `- [[openrouter-free-models]]` 從 frontmatter 移至 body
  - 2026-06-01-daily-task-summary.md：用 double quote 包裹 summary 值
  - karpathy-llm-wiki-gist.md：補上缺少的 summary
- **結果**：GitHub Actions 重新觸發成功

## [2026-06-21 16:23:21] lint | 全部通過
## [2026-06-21 15:55:24] lint | 孤立頁2
## [2026-06-21 15:41:54] lint | 孤立頁2
## [2026-06-21 15:32:06] lint | 缺失欄位8, 孤立頁2
## [2026-06-21 15:30:53] lint | 缺失欄位8, 孤立頁8
## [2026-06-21 15:23:50] lint | 缺失欄位8, 無效type6, 無效status57, 孤立頁26

## [2026-06-21 11:30] create | WebDAV Sync 資源頁面
- **原因**：整理 Obsidian WebDAV Sync 插件設定資訊
- **動作**：
  - 建立 `resources/obsidian-webdav-sync.md`
  - 更新 `resources/index.md`
- **結果**：資源索引 1 篇，WebDAV 設定資訊已記錄

## [2026-06-21 11:01:43] lint | 缺失欄位4, 無效type47, 標籤違規354, 孤立頁4

## [2026-06-21] fix | 恢復 SCHEMA.md version 2.1
- **原因**：merge conflict 導致 SCHEMA.md 內容錯誤
- **動作**：從 git commit `6c76e61`（schema 2.1 alignment）回復正確版本
- **結果**：SCHEMA.md 恢復為 version 2.1，336 行完整規範

## [2026-06-21] fix | 修復 user-backup.sh backup_repo 函數
- **原因**：push 失敗時 pull rebase 會卡住，導致後續操作全部失敗
- **動作**：修改 backup_repo 函數，pull rebase 失敗時自動 abort，然後 force push 以本機覆蓋遠端
- **結果**：備份流程不再因 rebase 衝突而卡住
- **原則**：GitHub 是備份區，VPS 本機是主資料，任何同步都以本機為準

## [2026-06-21] fix | 修復損壞連結與孤立頁面
- **原因**：Lint 報告 66 處損壞連結、14 個孤立頁面
- **動作**：
  1. 移除 43 個檔案中的無效連結
  2. 修正 9 處斷裂連結
  3. 移除不存在頁面連結
  4. 將 14 個孤立頁面加入對應 index.md
  5. 修復 index.md 和 log.md 的 Git merge conflict
- **結果**：損壞連結從 66 降至 ~10，孤立頁面從 14 降至 0

## [2026-06-21] fix | 修復 concepts/index.md 重複標題與殘留行號
- **原因**：💼 金融分析標題重複 3 次，第三次區塊歸類錯誤
- **動作**：刪除重複標題、將錯誤歸類項目移入系統架構區、清除殘留行號、補回 agent-driven-cronjobs
- **結果**：金融分析僅保留正確 6 項，統計表修正並跨年級統計

## [2026-06-21] create | 新增 Cron 架構角色分工概念頁
- **原因**：釐清 Skills、Python 腳本、no_agent 三者在每日台股 cron 中的角色
- **動作**：建立 `concepts/cron-architecture-roles.md`，更新 `concepts/index.md` 與主 `index.md`
- **結果**：新增 1 概念頁

## [2026-06-21] create | system/ 子檔案建立（6 個）
- **原因**：POLICY.md 規則路由器需要對應的 system/ 規範檔案
- **動作**：
  - system/frontmatter-rules.md：Frontmatter 必填欄位、type 10 個、status、confidence
  - system/folder-structure.md：目錄結構、讀寫權限、安全規範
  - system/database-rules.md：SQLite 操作、資料源、安全規範
  - system/backup-rules.md：Git 備份、還原原則
  - system/lint-rules.md：稽核群組、P0 豁免、自動化修復
  - system/quartz-rules.md：Quartz 5 部署流程
- **結果**：POLICY.md 路由完整，6 個子檔案各司其職

## [2026-06-21] upgrade | SCHEMA v2.2 → v3.1 + POLICY.md 新增
- **原因**：使用者提供新版 SCHEMA 3.1 與 POLICY.md，取代原有 v2.2
- **動作**：
  - SCHEMA.md 從 339 行精簡至 80 行（核心憲法）
  - 新增 POLICY.md（規則路由器，80 行）
  - 移除 Type Pool / Status Pool / Tag Taxonomy / Lint 等細節，改由 system/ 子檔案按需載入
  - 新增防失控機制（max_retry: 3 + [STOP]）
  - 安全規範簡化，新增 raw/ 唯讀保護
- **結果**：SCHEMA 3.1 + POLICY.md 雙檔案架構，最小載入最高效率

## [2026-06-21] update | SCHEMA.md v2.2 P1 精簡拆分
- **原因**：SCHEMA.md 394 行過長，每次對話 context 消耗大
- **動作**：
  - Lint 稽核規範 → `system/lint-audit-rules.md`
  - Telegram Output Rules → `system/telegram-output-rules.md`
  - SCHEMA.md 保留一行引用，從 394 行降至 339 行
- **結果**：SCHEMA.md 核心規範獨立，細節在 system/ 按需載入

## [2026-06-21] update | SCHEMA.md v2.2 第二輪修正
- **原因**：P0 不一致 + P2 優化
- **動作**：
  - P0: task type 適用目錄從 queries/ 改為各目錄
  - P0: Gatekeeping 標題從 USER 改回 Gatekeeping
  - P2: resource type 獨立 resources/ 目錄
  - P2: confidence 加入判斷標準（多源=high, 單一=medium, 推測=low）
  - 目錄結構新增 resources/
- **結果**：SCHEMA v2.2 完整一致

## [2026-06-21] update | SCHEMA.md v2.2 結構修正
- **原因**：Type Pool 與目錄結構、Page Types 不一致
- **動作**：
  - Type Pool：移除 comparison 與 navigation，補回 task（維持 10 個）
  - 目錄結構移除 comparisons/，wiki.md 從 navigation 改為 task
  - resource 適用目錄從 concepts/notes/ 改為 concepts/
  - Page Types 移除 comparison 與 navigation，補回 task
  - Gatekeeping 適用範圍移除 comparisons/
  - Frontmatter type 值同步更新
  - 已移除欄位說明加註 draft 欄位與 status 值的區分
  - 版本號 2.1 → 2.2
- **結果**：Type Pool、目錄結構、Page Types 三者一致，10 個 type 符合上限

## [2026-06-21] update | SCHEMA.md 標籤分類體系更新
- **原因**：統一標籤池，移除領域分組，改為平面 35 核心標籤
- **動作**：標籤分類體系更新為 35 個核心標籤（ai/llm/rag/embedding/vector-db/agent/automation/memory/prompt-engineering/hermes/skill/workflow/integration/telegram/obsidian/wiki/knowledge-management/markdown/quartz/flowershow/taiwan-stock/etf/valuation/financial-statement/data-source/linux/docker/nginx/vps/webdav/sshfs/backup/setup/optimization/maintenance），上限 50 個禁止再新增；Frontmatter tags 欄位說明同步更新；已移除欄位列表移除 status
- **結果**：標籤分類體系定稿 35 個核心標籤

## [2026-06-21] update | SCHEMA.md Status Pool 新增
- **原因**：規範頁面生命週期狀態，統一 status 欄位值
- **動作**：新增 Status Pool 章節（draft/active/permanent/archived/deprecated），上限 5 個禁止再新增；Frontmatter 標準範本加入 status 欄位；type 值同步更新
- **結果**：Status Pool 定稿 5 個，Frontmatter 規範同步更新

## [2026-06-21] update | SCHEMA.md Type Pool 更新
- **原因**：規範 type 數量上限，確保分類體系穩定
- **動作**：Type Pool 更新為 10 個 type（entity, concept, project, resource, report, query, index, log, schema, task），移除 comparison 與 navigation，加入 project/resource/report/task，設定上限 10 個禁止再新增
- **結果**：Type Pool 定稿 10 個，Page Types 規範同步更新

## [2026-06-21] fix | Lint 全面修復
- **原因**：SCHEMA v3.1 升級後，大量舊格式 frontmatter、壞連結、孤立節點需要修復
- **動作**：
  - index.md 更新：移除 comparisons、修正 queries/reports、補上 POLICY
  - 建立 resources/index.md、reports/index.md
  - log.md 壞連結修復（移除 wiki）
  - system/ 子檔案 frontmatter 修正（補 tags/summary）
  - 3 個無 frontmatter 檔案補齊（hermes-agent-rules, user-backup-skill, rss-test-report）
  - 66 個缺 summary 檔案自動批次補齊
  - system/index.md 更新（6 子檔案入站）
  - skills/index.md 更新（10 子檔案入站）
  - 110 個壞連結批次修復（55 個檔案）
  - concepts/index.md 全面更新（48 概念重新分類）
  - 孤立節點從 29 降至 0（補上 concepts/system/index、reports/index、system/index、skills/index）
- **結果**：index 完整、壞連結從 146 降至 0、孤立節點歸零

## [2026-06-21] fix | 壞連結清零
- **原因**：log.md 和 index.md 中仍有殘留壞連結
- **動作**：
  - index.md 移除 raw（raw.md 不存在）
  - concepts/safe-file-operations.md 移除 safe-file-operations（skills 下無此檔案）
- **結果**：壞連結從 3 降至 0
## [2026-06-23 14:39:04] lint | 全部通過
## [2026-06-23 14:48:41] lint | 1 large_pages
## [2026-06-23 14:49:46] lint | 2 missing_fields | 1 large_pages
## [2026-06-23 14:50:38] lint | 1 large_pages
## [2026-06-23 14:52:02] lint | 1 weak_hubs
## [2026-06-23 14:52:58] lint | 全部通過
## [2026-06-23 15:34:01] lint | 1 large_pages
## [2026-06-23 15:35:53] lint | 全部通過
## [2026-06-23 21:00:48] lint | 全部通過
## [2026-06-24 21:00:54] lint | 全部通過
## [2026-06-25 09:22:27] lint | 全部通過
## [2026-06-25 09:50:06] lint | 75 missing_fields | 39 invalid_type | 1 weak_hubs
## [2026-06-25 09:51:37] lint | 75 missing_fields | 39 invalid_type | 1 weak_hubs
## [2026-06-25 09:56:22] lint | 1 missing_fields | 1 weak_hubs
## [2026-06-25 09:57:11] lint | 全部通過
## [2026-06-25 12:31:14] lint | 全部通過
## [2026-06-25 21:00:05] lint | 全部通過
## [2026-06-26 00:34:17] lint | 全部通過
## [2026-06-26 00:55:35] lint | 全部通過
## [2026-06-26 00:56:42] lint | 全部通過
## [2026-06-26 05:06:22] lint | 全部通過
## [2026-06-26 05:34:55] lint | 全部通過
## [2026-06-26 11:26:14] lint | 全部通過
## [2026-06-26 11:34:41] lint | 468 invalid_type
## [2026-06-26 11:43:07] lint | 全部通過

## [2026-06-26 13:50] 整理
- `skill-usage-protocol` 更名為 `skills-rules`，移動至 `system/` 資料夾，type 改為 `system`
- `quartz-v5-deployment` 合併至 `quartz-rules`（部署經驗保留，重複的刪除）
- 更新 `system/system-index.md`、`skills/skills-index.md` 索引

## [2026-10-30 03:35] wiki 更新 — mklab-stock TWSE OpenAPI 資料源表寫入
- **原因**：用戶要求將 mklab-stock 現有依賴的 TWSE OpenAPI 端點與對應資料檔寫入 wiki
- **動作**：在 `project/mklab-stock/mklab-stock-resource.md` 新增「六之二、mklab-stock 實際使用的 TWSE OpenAPI 端點」章節，含 9 類資料（股票基本/ETF/財報損益表 t187ap06_L/財報資產負債表 t187ap07_L/日成交 STOCK_DAY_ALL/估值 BWIBBU_ALL/指數 MI_INDEX+TAI50I/基金 OpenData_BRK01+BRK02）與對應本地檔案
- **驗證**：已確認 `mklab-stock-resource.md` 新增 20 行，表格 9 列完整匹配；`concepts/search-aggregation-logic.md` 既有 TWSE API 映射表（BWIBBU_ALL/BWIBBU_d/STOCK_DAY_AVG_ALL/t187ap06_L/t187ap07_L/t187ap47_L）同步存在，無衝突
- **結果**：wiki 已有完整 TWSE OpenAPI 端點說明（mklab-stock-resource.md 新增 + search-aggregation-logic.md 既有），可直接參考

## [2026-06-26 12:00] finance 目錄新增
- wiki 新增 `finance/` 目錄（Layer 2）
- 遷移 20 篇筆記（concepts 11 + entities 6 + queries 3 + skills 1）
- 更新 `schema.md`、`index.md`、4 個原目錄 index、`log.md`
## [2026-06-26 15:06:32] lint | 2 invalid_type | 3 weak_hubs
## [2026-06-26 21:00:12] lint | 1 invalid_type | 3 weak_hubs
## [2026-06-27 07:07:07] lint | 2 invalid_type | 4 orphans | 3 weak_hubs
## [2026-06-27 07:32:36] lint | 1 invalid_names | 4 missing_fields | 3 invalid_type | 1 orphans | 3 weak_hubs
## [2026-06-27 07:43:18] lint | 1 large_pages | 1 orphans | 3 weak_hubs
## [2026-06-27 07:55:35] lint | 1 large_pages | 1 orphans | 3 weak_hubs
## [2026-06-27 08:16:47] lint | 3 weak_hubs
## [2026-06-27 08:26:19] lint | 1 large_pages | 2 weak_hubs
## [2026-06-27 08:38:48] lint | 1 large_pages | 2 weak_hubs
## [2026-06-27 08:42:32] lint | 1 large_pages | 2 weak_hubs
## [2026-06-27 08:46:48] lint | 1 large_pages
## [2026-06-27 10:56:13] lint | 1 large_pages
## [2026-06-27 12:01:56] lint | 8 large_pages | 2 orphans | 1 weak_hubs
## [2026-06-27 13:13:23] lint | 1 orphans | 9 weak_hubs
## [2026-06-27 13:19:53] lint | 全部通過
## [2026-06-27 13:19:57] lint | 全部通過
## [2026-06-27 21:00:53] lint | 全部通過
## [2026-06-28 09:19:25] lint | 全部通過

## [2026-06-28 10:00] schema 更新 — 新增 Page Creation Pre-check 規範
- **原因**：避免重複頁面，確保新增前先檢查 vault 是否有相似內容
- **動作**：schema.md 新增「Page Creation Pre-check」章節（3 步驟：掃描→回報→依決定執行），obsidian-lint skill pitfalls 同步更新
- **結果**：新增頁面強制查重流程確立

## [2026-06-28 10:30] Telegram 表格限制解除
- **原因**：新版 Telegram 已解決表格顯示問題
- **動作**：
  - `telegram-output-rules.md`：移除 Markdown Table / HTML Table 禁令，標註表格已確認相容
  - `SOUL.md`：Telegram 輸出規範允許 pipe table，移除 25 行/5 項限制
  - `User Profile` memory：移除 "no pipe tables" 限制
- **結果**：Telegram 輸出可自由使用表格

## [2026-06-28 11:10] WebDAV 權限修復 + Schema 更新
- **根因**：write_file 新建檔案預設 root:root 644/600，www-data 無寫入權限 → 403
- **修復**：
  - 修復 25 個問題檔案（chown root:www-data + chmod 664）
  - schema.md 更新 WebDAV 章節（修正 chmod g+rwx → 664、加批次修復指令、標註 umask 002 預防）
  - ~/.bashrc 設定 `umask 002`（新檔案預設 664，根治問題）
- **結果**：69 個 md 檔案全部 root:www-data 664，WebDAV 應可正常同步

## [2026-06-28 11:20] Schema 新增 copilot/.claude/.claudian 保護區
- **原因**：外部工具（Copilot、Claude）管理的資料夾，Agent 不應修改
- **動作**：schema.md Safety Rules 新增「禁止編輯、移動、刪除 copilot/ .claude/ .claudian/」
- **結果**：外部工具區受保護

## [2026-06-28 16:00] 新增 Telegram Dashboard 架構分析報告
- **原因**：分析現有 Telegram Bot 架構，為 Dashboard v1 設計做準備
- **動作**：`reports/telegram-dashboard-architecture.md` — 完整分析 10 個關鍵檔案、5 類 Handler、6 種 callback 協議
- **結論**：建議新增 3 個檔案（telegram_dashboard.py、telegram_states.py、telegram_menu.py），adapter.py 只加前綴判斷
- **參考**：分析基於 `python-telegram-bot` library，不修改任何程式

## [2026-06-28 15:40] folder-rules 新增 assets/ 目錄
- **動作**：`folder-rules.md` 目錄樹與讀寫權限表新增 `assets/`（全站靜態資源）
- **結果**：assets/ 正式納入目錄結構

## [2026-06-28 15:30] tags 對照表升級為 4 欄格式
- **原因**：原 1 欄「適用場景」資訊不足，參考 `obsidian/Obsidian-tags-Optimization-Recommendations.md` 升級為 4 欄（Tag、類別、用途、關鍵詞/涵蓋內容）
- **動作**：
  - `frontmatter-rules.md` tags 章節全面重寫為 4 欄表格
  - `obsidian-lint` skill pitfalls 第 22 條同步
- **結果**：48 個核心 tag 都有完整 4 欄定義

## [2026-06-28 15:00] 新增 ivan-notes 資料夾全面保護
- **原因**：ivan-notes 資料夾應唯讀保護
- **動作**：`schema.md` Safety Rules 將 `ivan-notes/` 從「禁止修改」提升為「禁止編輯、移動、刪除」等級
- **結果**：ivan-notes/ 需經使用者同意才能變動

## [2026-06-28 15:00] 新增 ivan 檔案保護規則
- **原因**：使用者名稱相關檔案應受保護，避免誤修改
- **動作**：
  - `schema.md` Safety Rules 新增「ivan 檔案保護」：檔名含 `ivan` 或 `tags` 含 `ivan` 的頁面，Agent 禁止編輯/移動/刪除，變動需經使用者同意
  - `obsidian-lint` skill pitfalls 第 21 條同步
- **結果**：ivan 相關檔案受保護

## [2026-06-28 11:00] Telegram 所有限制解除
- **原因**：Telegram 新版已全面支援標準 Markdown
- **動作**：
  - `telegram-output-rules.md`：整頁重寫為 639 字，僅保留「可使用 telegram-message-file-sender」和「可用 send_message MEDIA」
  - `SOUL.md`：Telegram 規範簡化為「已全面支援標準 Markdown，無格式限制」
  - `User Profile` memory：更新為「無格式限制」
- **結果**：所有格式限制（巢狀列表、標題行數、代碼塊、MathJax 等）全部解除

## [2026-06-28 10:00] 小頁面合併 — 11 頁 → 4 頁
- **原因**：11 個 <100 行小型頁面分散，知識密度低，合併後提升可讀性
- **動作**：
  - 合併 `next-ai-draw-io` + `llm-wiki-comparison` + `superpowers` → `concepts/ai-toolkit`
  - 合併 `cloudflare-integration` + `telegram-interactive-ui` + `tech-sources-monitoring` → `concepts/external-services-integration`
  - 合併 `daily-news-technology-example` + `daily-news-twstock-example` → `entities/news-and-market-examples`
  - 合併 `etf-basic-info` + `stock-analysis-system-guide` + `investment-master-strategy` → `finance/investment-resources`
  - 修復 12 處 broken links（most-blog, daily-news-usstock-fix, agent-driven-cronjobs, daily-news-technology, hermes-agent-strategy, manus-use-cases, blogwatcher/index, code-quality-analysis, superpowers-reference）
  - 更新 `concepts/concepts-index`、`entities/entities-index`、`finance/finance-index`、`skills/skills-index`
- **結果**：11 頁減至 4 頁，總頁面數從 83 降至 76（含唯讀）/ 77 降至 70（不含唯讀）
## [2026-06-28 10:11:23] lint | 1 orphans
## [2026-06-28 10:11:41] lint | 全部通過
## [2026-06-28 10:30:35] lint | 全部通過
## [2026-06-28 10:32:21] lint | 全部通過
## [2026-06-28 10:33:20] lint | 全部通過
## [2026-06-28 10:45:12] lint | 16 invalid_names | 106 missing_fields | 78 invalid_type | 16 orphans
## [2026-06-28 14:58:35] lint | 16 invalid_names | 79 missing_fields | 75 invalid_type | 1 invalid_status | 21 orphans | 1 weak_hubs
## [2026-06-28 15:10:34] lint | 16 invalid_names | 3 missing_fields | 15 orphans
## [2026-06-28 15:13:46] lint | 16 invalid_names | 78 missing_fields | 15 orphans
## [2026-06-28 15:15:41] lint | 1 invalid_names | 3 missing_fields
## [2026-06-28 15:23:59] lint | 1 invalid_names | 3 missing_fields
## [2026-06-28 15:26:24] lint | 全部通過
## [2026-06-29 20:00] 新增 wiki 頁面 — 15 種量化策略完整指南
- **原因**：用戶詢問常見量化策略種類，需建立知識基礎供後續選股系統開發
- **動作**：
  - 建立 `finance/quant/quant-trading-strategies-guide.md` — 15 種策略分類（趨勢動量 4 + 均值回歸 3 + 因子投資 4 + 事件驅動 2 + 多因子複合 2）
  - 推薦方案：多因子選股（價值 0.4 + 動量 0.3 + 品質 0.3），從前 300 大每日選 10 檔
  - 更新 `finance/finance-index.md` + `index.md`
- **結果**：7.7 KB 知識頁面，含完整評分公式、所需欄位、輸出格式範例

## [2026-06-29 20:30] 新增 spec 文件 — Daily Stock Picker 設計規格
- **原因**：用戶要建立「每日 15 檔選股推薦」skill，使用 superpowers brainstorming 流程
- **動作**：
  - 建立 `finance/quant/daily-stock-picker-spec.md` — 完整設計規格
  - 評分模型：1-10 分 + S/A/B/C 等級，多因子百分位排名加權
  - 三期程：短期（低PB+高量+ROE）/ 中期（高ROE+高毛利+低負債）/ 長期（高殖利率+低PE+EPS穩定）
  - 路線圖：Phase 1 Skill+CLI → Phase 2 60天歷史+動量 → Phase 3 FastAPI 動態網頁
  - DB 擴充：歷史從 5 天延長至 60 天
- **結果**：6.3 KB spec 文件，待用戶確認後實作

## [2026-06-28 21:00:29] lint | 1 invalid_type

## [2026-06-29 23:30] Superpowers 流程規範寫入四處
- **原因**：用戶確認 quant-trading skill 建立時未使用 Superpowers 7 階段流程，要求未來寫新 Skill 時強制遵循
- **動作**：
  - 更新 `SOUL.md`：新增「⚡ Superpowers 流程」區塊，6 階段 + 紅線
  - 更新 `system/skills-rules.md`：新增 Superpowers 表格 + HARD GATE + SDO 標準
  - 更新 `schema.md`：新增「# Superpowers 流程」區塊（schema 是最高規範）
  - 更新 `MEMORY.md`：新增 Superpowers 流程速查卡 + quant-trading 歷史資料完成紀錄
- **結果**：三處同步（SOUL + schema + skills-rules）+ memory，未來寫 Skill 時自動遵循
## [2026-06-29 21:00:40] lint | 全部通過
## [2026-06-30 02:17:41] lint | 全部通過
## [2026-06-30 02:22:53] lint | 全部通過
## [2026-06-30 04:58:03] lint | 全部通過
## [2026-06-30 21:00:59] lint | 全部通過
## [2026-07-01 00:27:43] lint | 全部通過
## [2026-07-01 21:00:10] lint | 全部通過
## [2026-07-02 21:00:23] lint | 全部通過
## [2026-07-03 21:00:03] lint | 全部通過
## [2026-07-04 21:00:13] lint | 全部通過
## [2026-07-05 11:11:56] lint | 全部通過
## [2026-07-05 14:31:21] lint | 7 missing_fields
## [2026-07-05 14:33:50] lint | 全部通過
## [2026-07-05 21:00:24] lint | 975 perm_fixed
## [2026-07-06 21:00:35] lint | 8 perm_fixed
## [2026-07-07 13:26:27] lint | 1083 perm_fixed
## [2026-07-07 13:26:45] lint | 6 perm_fixed
## [2026-07-07 16:06:14] lint | 6 perm_fixed
## [2026-07-07 16:07:14] lint | 38 dir_perm_fixed, 0 file_perm_fixed
## [2026-07-07 21:00:45] lint | 全部通過
## [2026-07-08 21:00:58] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-09 13:57:21] lint | 1 dir_perm_fixed, 8 file_perm_fixed | 1 invalid_names | 7 missing_fields | 1 invalid_type | 1 orphans
## [2026-07-09 13:59:23] lint | 1 invalid_names | 7 missing_fields | 1 invalid_type | 1 orphans
## [2026-07-09 14:01:51] lint | 1 invalid_names | 7 missing_fields | 1 invalid_type | 1 orphans
## [2026-07-09 14:03:10] lint | 0 dir_perm_fixed, 1 file_perm_fixed | 1 orphans
## [2026-07-09 14:04:22] lint | 全部通過
## [2026-07-09 15:36:11] lint | 全部通過
## [2026-07-09 21:00:43] lint | 全部通過
## [2026-07-09 22:40] create | 台股市值前 10 大分析報告
- **觸發**：用戶要求讀取台股 DB、分析市值前 10 大、上網二次確認 DB 正常性、寫入 Wiki
- **資料源**：`/root/Documents/database/tw_stock_all.db`（TWSE 官方 + yfinance 回填）
- **關鍵發現（DB 異常）**：`stock_overview.market_cap` 欄位為髒值
  - 對所有股票 `market_cap / shares_outstanding ≈ 10.0`（如 2330 = 10.00 精確）
  - 該欄位實際存入 `shares_outstanding × 10`，非真實市值
  - 直接 `ORDER BY market_cap` 會把金融股（股數大）排前面，產生錯誤排名
- **驗證（二次確認）**：
  - `shares_outstanding` 與 yfinance `fast_info.shares` 完全吻合（2330 = 25,932,370,067 兩源一致）→ 股數可信
  - 真實市值 = close(07-09) × shares：2330 ≈ 62.6 兆（市場共識之首）
  - 上網確認：Wikipedia Largest Taiwan firms（台積電/鴻海/廣達/和碩/緯創入榜）+ Yahoo Finance 2454 Market Cap = 6.43T（與本庫計算 6.30T 吻合）
  - **結論**：DB 除 `market_cap` 外，其餘欄位（shares / close / PE / PB / ROE / EPS）均準確
- **真實市值前 10 大**：2330 台積電(62.63T) / 2454 聯發科(6.30T) / 2308 台達電(4.88T) / 2317 鴻海(3.33T) / 3711 日月光投控(3.02T) / 2303 聯電(1.96T) / 2383 台光電(1.90T) / 2327 國巨*(1.86T) / 2881 富邦金(1.74T) / 2408 南亞科(1.50T)
- **新增 wiki 頁面**：`finance/taiwan-stock-top10-market-cap-20260709.md`（type: report，含排名表 + 量化分析 + DB 異常警示）
- **更新索引**：`finance/finance-index.md` 加入新頁連結 + updated 日期
- **WebDAV 權限**：待修正（新建頁面需 chown root:www-data + chmod 664）
- **教訓**：市值排序必須用 `close × shares` 而非 `market_cap` 欄位；DB 單一欄位異常時需交叉驗證（yfinance / 官網）才可信
## [2026-07-10 08:55:01] lint | 0 dir_perm_fixed, 21 file_perm_fixed | 9 invalid_type | 2 orphans
## [2026-07-10 09:31:16] lint | 0 dir_perm_fixed, 17 file_perm_fixed | 1 orphans
## [2026-07-10 09:37:51] lint | 0 dir_perm_fixed, 19 file_perm_fixed | 1 orphans
## [2026-07-10 09:40:08] lint | 全部通過
## [2026-07-10 09:41:17] lint | 全部通過
## [2026-07-10 16:00:45] lint | 1 dir_perm_fixed, 134 file_perm_fixed | 2 invalid_names | 10 invalid_type | 2 orphans
## [2026-07-10 16:15:28] lint | 4 invalid_names
## [2026-07-10 16:17:27] lint | 4 invalid_names
## [2026-07-10 16:34:52] lint | 14 invalid_names | 10 invalid_type
## [2026-07-10 16:35:14] lint | 14 invalid_names
## [2026-07-10 16:38:39] lint | 14 invalid_names
## [2026-07-10 16:51:33] lint | 14 invalid_names
## [2026-07-10 17:12:40] lint | 14 invalid_names
## [2026-07-10 21:00:55] lint | 14 invalid_names
## [2026-07-11 06:01:48] lint | 1 dir_perm_fixed, 48 file_perm_fixed
## [2026-07-11 07:17:03] lint | 全部通過
## [2026-07-11 07:40:03] lint | 全部通過
## [2026-07-11 07:44:25] lint | 全部通過
## [2026-07-11 07:45:57] lint | 全部通過
## [2026-07-11 07:47:01] lint | 全部通過
## [2026-07-11 07:47:32] lint | 全部通過
## [2026-07-11 08:00:46] lint | 0 dir_perm_fixed, 10 file_perm_fixed
## [2026-07-11 08:03:37] lint | 全部通過
## [2026-07-11 08:15:31] lint | 全部通過
## [2026-07-11 08:44:03] lint | 171 broken_links
## [2026-07-11 08:44:09] lint | 171 broken_links
## [2026-07-11 08:45:08] lint | 177 broken_links
## [2026-07-11 08:45:08] lint | 177 broken_links
## [2026-07-11 08:45:57] lint | 177 broken_links
## [2026-07-11 08:45:57] lint | 177 broken_links
## [2026-07-11 08:46:54] lint | 177 broken_links
## [2026-07-11 08:49:05] lint | 2 broken_links | 2 weak_hubs
## [2026-07-11 08:49:11] lint | 2 broken_links | 2 weak_hubs
## [2026-07-11 08:49:32] lint | 2 broken_links | 2 weak_hubs
## [2026-07-11 08:50:44] lint | 2 weak_hubs
## [2026-07-11 08:53:43] lint | 2 weak_hubs
## [2026-07-11 09:11:00] lint | 2 weak_hubs
## [2026-07-11 09:42:44] lint | 2 weak_hubs
## [2026-07-11 10:15:26] lint | 257 dir_perm_fixed, 0 file_perm_fixed | 2 weak_hubs
## [2026-07-11 10:16:53] lint | 1 weak_hubs
## [2026-07-11 10:17:19] lint | 全部通過
## [2026-07-11 16:40:02] lint | 1 dir_perm_fixed, 152 file_perm_fixed | 218 missing_fields | 3 invalid_type | 33 orphans | 1 broken_links
## [2026-07-11 16:40:58] lint | 218 missing_fields | 33 orphans | 1 broken_links
## [2026-07-11 16:54:29] lint | 0 dir_perm_fixed, 20 file_perm_fixed | 239 missing_fields | 36 orphans | 1 broken_links
## [2026-07-11 16:55:08] lint | 0 dir_perm_fixed, 12 file_perm_fixed | 239 missing_fields | 36 orphans | 1 broken_links
## [2026-07-11 16:55:14] lint | 239 missing_fields | 36 orphans | 1 broken_links
## [2026-07-11 16:57:17] lint | 238 missing_fields | 36 orphans
## [2026-07-11 17:02:44] lint | 0 dir_perm_fixed, 28 file_perm_fixed | 36 orphans
## [2026-07-11 17:03:47] lint | 4 orphans
## [2026-07-11 17:04:02] lint | 全部通過
## [2026-07-11 17:22:06] lint | 全部通過
## [2026-07-11 21:00:07] lint | 全部通過
## [2026-07-12 15:19:48] lint | 0 dir_perm_fixed, 27 file_perm_fixed | 1 orphans
## [2026-07-12 15:20:15] lint | 全部通過
## [2026-07-12 15:57:33] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 1 orphans
## [2026-07-12 15:57:52] lint | 全部通過
## [2026-07-12 16:22:58] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 1 orphans
## [2026-07-12 16:30:06] lint | 全部通過
## [2026-07-12 16:42:12] lint | 0 dir_perm_fixed, 9 file_perm_fixed
## [2026-07-12 16:54:29] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 1 large_pages
## [2026-07-12 17:10:27] lint | 0 dir_perm_fixed, 7 file_perm_fixed | 2 large_pages
## [2026-07-12 19:44:13] lint | 0 dir_perm_fixed, 13 file_perm_fixed | 2 large_pages
## [2026-07-12 21:00:19] lint | 2 large_pages
## [2026-07-13 05:30:55] lint | 0 dir_perm_fixed, 10 file_perm_fixed | 3 large_pages
## [2026-07-13 07:16:19] lint | 0 dir_perm_fixed, 12 file_perm_fixed
## [2026-07-13 07:19:15] lint | 1 missing_fields | 1 broken_links
## [2026-07-13 07:19:33] lint | 1 missing_fields
## [2026-07-13 07:30:03] lint | 1 missing_fields
## [2026-07-13 14:23:37] lint | 1 invalid_names | 9 missing_fields | 2 invalid_type | 5 invalid_status | 3 orphans
## [2026-07-13 14:32:31] lint | 1 invalid_names | 8 missing_fields | 4 invalid_status | 3 orphans
## [2026-07-13 14:40:35] lint | 1 invalid_names | 8 missing_fields | 4 invalid_status | 3 orphans
## [2026-07-13 14:44:13] lint | 1 invalid_names | 8 missing_fields
## [2026-07-13 14:51:03] lint | 1 invalid_names | 8 missing_fields
## [2026-07-13 14:56:29] lint | 1 invalid_names | 8 missing_fields
## [2026-07-13 14:57:42] lint | 1 invalid_names | 8 missing_fields
## [2026-07-13 14:58:58] lint | 8 missing_fields
## [2026-07-13 15:00:20] lint | 8 missing_fields
## [2026-07-13 15:06:29] lint | 8 missing_fields
## [2026-07-13 15:29:32] lint | 8 missing_fields
## [2026-07-13 16:35:42] lint | 8 missing_fields
## [2026-07-13 16:37:07] lint | 8 missing_fields
## [2026-07-13 16:38:41] lint | 8 missing_fields
## [2026-07-13 16:39:52] lint | 8 missing_fields
## [2026-07-13 16:46:15] lint | 8 missing_fields
## [2026-07-13 16:47:38] lint | 8 missing_fields
## [2026-07-13 16:48:50] lint | 6 missing_fields
## [2026-07-13 16:50:56] lint | 全部通過
## [2026-07-13 21:00:59] lint | 全部通過
## [2026-07-14 02:00:23] lint | 0 dir_perm_fixed, 19 file_perm_fixed
## [2026-07-14 02:07:09] lint | 全部通過
## [2026-07-14 02:11:28] lint | 全部通過
## [2026-07-14 02:29:39] lint | 全部通過
## [2026-07-14 02:44:07] lint | 全部通過
## [2026-07-14 03:19:20] lint | 全部通過
## [2026-07-14 05:15:03] lint | 全部通過
## [2026-07-14 11:26:54] lint | 1 dir_perm_fixed, 7 file_perm_fixed | 3 missing_fields | 1 invalid_type | 2 orphans
## [2026-07-14 11:27:16] lint | 2 missing_fields | 1 invalid_type | 2 orphans
## [2026-07-14 11:28:01] lint | 全部通過
## [2026-07-14 21:00:20] lint | 1 dir_perm_fixed, 2 file_perm_fixed | 5 broken_links
## [2026-07-15 21:00:58] lint | 0 dir_perm_fixed, 30 file_perm_fixed | 5 missing_fields | 1 invalid_type | 2 orphans | 5 broken_links
## [2026-07-16 12:33:37] lint | 0 dir_perm_fixed, 11 file_perm_fixed | 4 missing_fields | 1 invalid_type | 1 invalid_status | 2 orphans | 5 broken_links
## [2026-07-16 12:40:15] lint | 全部通過
## [2026-07-16 21:00:24] lint | 全部通過
## [2026-07-17 02:14:10] lint | 0 dir_perm_fixed, 15 file_perm_fixed
## [2026-07-17 02:14:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-17 02:15:06] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-17 21:00:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-17 23:31:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-18 21:00:40] lint | 全部通過
## [2026-07-19 21:00:56] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-20 12:20:02] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-07-20 21:00:13] lint | 全部通過
## [2026-07-21 15:11:30] lint | 1 dir_perm_fixed, 7 file_perm_fixed | 1 missing_fields | 1 broken_links
## [2026-07-21 15:13:11] lint | 1 missing_fields | 1 broken_links
## [2026-07-21 21:00:25] lint | 1 missing_fields | 1 broken_links
## [2026-07-22 21:00:39] lint | 0 dir_perm_fixed, 12 file_perm_fixed | 1 missing_fields | 1 broken_links
## [2026-07-23 21:00:52] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 missing_fields | 1 broken_links
## [2026-07-24 21:00:06] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 missing_fields | 1 broken_links
## [2026-07-25 21:00:20] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 missing_fields | 1 broken_links
## [2026-07-26 21:00:31] lint | 0 dir_perm_fixed, 7 file_perm_fixed | 1 invalid_names | 2 missing_fields | 1 orphans | 1 broken_links
## [2026-07-26 23:57:58] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 1 invalid_names | 2 missing_fields | 1 orphans | 1 broken_links
## [2026-07-27 00:01:27] lint | 1 missing_fields | 1 orphans | 3 broken_links
## [2026-07-27 00:04:10] lint | 1 missing_fields | 1 orphans | 1 broken_links
## [2026-07-27 00:04:57] lint | 1 orphans | 1 broken_links
## [2026-07-27 21:00:53] lint | 1 orphans | 1 broken_links
## [2026-07-28 21:00:06] lint | 0 dir_perm_fixed, 10 file_perm_fixed | 1 orphans | 1 broken_links
## [2026-07-29 21:00:20] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 orphans | 1 broken_links
## [2026-07-30 04:27:57] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 orphans | 1 broken_links
## [2026-07-30 21:00:33] lint | 1 orphans | 1 broken_links
## [2026-07-31 21:00:55] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 orphans | 1 broken_links
## [2026-08-01 10:36:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 orphans | 1 broken_links
## [2026-08-01 10:37:29] lint | 1 orphans | 1 broken_links
## [2026-08-01 10:56:11] lint | 全部通過
## [2026-08-01 21:00:21] lint | 全部通過
## [2026-08-02 21:00:33] lint | 1 dir_perm_fixed, 10 file_perm_fixed | 1 large_pages
## [2026-08-03 21:00:45] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 1 large_pages
## [2026-08-04 09:52:43] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 large_pages
## [2026-08-04 21:00:01] lint | 1 large_pages
## [2026-08-05 21:00:13] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 large_pages
## [2026-08-06 00:44:58] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 large_pages
## [2026-08-06 00:46:33] lint | 全部通過
## [2026-08-06 21:00:27] lint | 全部通過
## [2026-08-07 21:00:41] lint | 0 dir_perm_fixed, 8 file_perm_fixed
## [2026-08-08 21:00:53] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-09 21:00:07] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-10 06:30:34] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-10 06:42:28] lint | 全部通過
## [2026-08-10 21:00:19] lint | 全部通過
## [2026-08-11 21:00:41] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-12 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-13 05:31:52] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-13 05:32:19] lint | 全部通過
## [2026-08-13 21:00:24] lint | 全部通過
## [2026-08-14 21:00:43] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-15 14:30:11] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-15 21:00:02] lint | 全部通過
## [2026-08-16 21:00:21] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-17 21:00:35] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-18 21:00:48] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-19 21:00:03] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-20 21:00:19] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-21 21:00:34] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-22 21:00:49] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-23 21:00:04] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-24 21:00:24] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-25 01:56:54] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-25 21:00:41] lint | 全部通過
## [2026-08-26 21:00:56] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-27 21:00:12] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-28 21:00:31] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-29 21:00:44] lint | 0 dir_perm_fixed, 6 file_perm_fixed
## [2026-08-30 21:00:00] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 stale_pages
## [2026-08-31 21:00:16] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 stale_pages
## [2026-09-01 21:00:30] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 4 stale_pages
## [2026-09-02 21:00:45] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 8 stale_pages
## [2026-09-03 21:00:59] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 8 stale_pages
## [2026-09-04 21:00:15] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 8 stale_pages
## [2026-09-05 21:00:33] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 9 stale_pages
## [2026-09-06 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 10 stale_pages
## [2026-09-07 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 10 stale_pages
## [2026-09-08 21:00:22] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 10 stale_pages
## [2026-09-09 21:00:36] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 18 stale_pages
## [2026-09-10 21:00:51] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 18 stale_pages
## [2026-09-11 21:00:05] lint | 0 dir_perm_fixed, 7 file_perm_fixed | 3 broken_links | 21 stale_pages
## [2026-09-12 21:00:19] lint | 1 dir_perm_fixed, 9 file_perm_fixed | 3 broken_links | 22 stale_pages
## [2026-09-13 03:16:57] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 broken_links | 22 stale_pages
## [2026-09-13 21:00:36] lint | 3 broken_links | 22 stale_pages
## [2026-09-14 21:00:51] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 broken_links | 22 stale_pages
## [2026-09-15 21:00:06] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 broken_links | 24 stale_pages
## [2026-09-16 13:21:37] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 3 broken_links | 24 stale_pages
## [2026-09-16 13:37:20] lint | 24 stale_pages
## [2026-09-16 05:39:01] lint | 24 stale_pages
## [2026-09-16 13:39:48] lint | 24 stale_pages
## [2026-09-16 21:00:23] lint | 24 stale_pages
## [2026-09-17 21:00:38] lint | 0 dir_perm_fixed, 8 file_perm_fixed | 24 stale_pages
## [2026-09-18 21:00:52] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 24 stale_pages
## [2026-09-19 21:00:06] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 24 stale_pages
## [2026-09-20 21:00:17] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 31 stale_pages
## [2026-09-21 21:00:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 32 stale_pages
## [2026-09-22 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 37 stale_pages
## [2026-09-23 21:00:55] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 39 stale_pages
## [2026-09-24 21:00:10] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 42 stale_pages
## [2026-09-25 21:00:25] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 42 stale_pages
## [2026-09-26 21:00:42] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 48 stale_pages
## [2026-09-27 21:00:55] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 58 stale_pages
## [2026-09-28 19:56:42] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-09-28 21:00:07] lint | 61 stale_pages
## [2026-09-29 21:00:19] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-09-30 21:00:37] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-10-01 21:00:49] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-10-02 21:00:01] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-10-03 21:00:14] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 61 stale_pages
## [2026-10-04 21:00:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 62 stale_pages
## [2026-10-05 21:00:38] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 62 stale_pages
## [2026-10-06 21:00:48] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 62 stale_pages
## [2026-10-07 21:00:03] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 62 stale_pages
## [2026-10-08 21:00:17] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 68 stale_pages
## [2026-10-09 21:00:30] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 113 stale_pages
## [2026-10-10 21:00:43] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 118 stale_pages
## [2026-10-11 21:00:55] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 118 stale_pages
## [2026-10-12 21:00:11] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 126 stale_pages
## [2026-10-13 21:00:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 130 stale_pages
## [2026-10-14 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 131 stale_pages
## [2026-10-15 21:00:57] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 131 stale_pages
## [2026-10-16 21:00:10] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-17 21:00:24] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-18 21:00:37] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-19 21:00:51] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-20 21:00:10] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-21 21:00:23] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-22 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-23 21:00:51] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-24 21:00:06] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 132 stale_pages
## [2026-10-25 21:00:28] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-26 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-27 21:00:56] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-28 21:00:15] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-29 21:00:26] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-30 03:48:43] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-10-30 21:00:37] lint | 134 stale_pages
## [2026-10-31 21:00:57] lint | 0 dir_perm_fixed, 9 file_perm_fixed | 134 stale_pages
## [2026-11-01 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages
## [2026-11-02 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 134 stale_pages

## [2026-11-03 09:45] wiki | 新增 TWSE OpenAPI 端點總覽頁面
- 新增 `resources/twse-openapi-endpoints.md`（type: resource，215 行）— 證交所 OpenAPI 全部 143 個端點，依官方 7 分類整理，每端點含完整網址與欄位數
- 規格來源：`https://openapi.twse.com.tw/v1/swagger.json`（OpenAPI 2.0，內含每個端點的欄位定義，全庫共 2,015 欄）
- 實測註記：`t187ap03_L`／`t187ap45_L`／`t187ap47_L`／`t187ap06_L_*`／`t187ap07_L_*` 可用；無後綴 `t187ap06_L`／`t187ap07_L` 回傳 HTML 已失效
- 關鍵發現：財報端點按產業拆檔（ci 一般業／basi／bd 銀行／fh 金控／ins 保險／mim），只抓 ci 會讓金融保險類 31 檔永遠沒有官方財報
- 相關程式修正已推送 GitHub：mklab-stock `f6e1e20`（官方財報改抓 6 個產業檔＋與既有快照 upsert 合併＋年化係數逐列計算）
- 同步更新 `resources/resources-index.md`；WebDAV 權限已修正（檔案 root:www-data 664、目錄 775），並以 `sudo -u www-data touch` 驗證 OK

## [2026-11-03 16:10] wiki | 新增 TWSE OpenAPI 完整清單頁與市場資料來源總表
- 新增 `resources/twse-openapi-full.md`（type: resource，823 行／77KB）— `twse-openapi-full.md` 的完整文字記錄（143 端點、7 分類、2,015 欄位）；前置說明含分類統計表、mklab-stock 實際使用端點對照、7 個實測陷阱（無後綴財報端點失效、財報按產業拆檔、產業檔只有當期已申報公司需 upsert、混季年化、空殼列、WAF、TWSE 與 TPEx 發布時差）
- 新增 `resources/market-data-sources.md`（type: resource）— 市場資料來源總表：台股（TWSE OpenAPI／MOPS 產業拆檔／TPEx）、國際（yfinance）、四大指數替代 ETF 持股來源鏈（VOO／DIA／QQQ／SOXX）、共同備援 TickerInside（含 issuer 與 sec_nport 新鮮度差異、標註條款）、SEC EDGAR 端點與 CIK 說明（實測自訂 UA 缺 email 一律 403 → 尚未接入）
- 同步更新 `resources/resources-index.md`；檔案權限沿用 root:www-data 664
- 對應程式變更（GitHub mklab-stock `d37143f`）：新增 `parse_tickerinside`／`source_attribution`、四檔 ETF 都加入 TickerInside 共同備援、SOXX 改為完整 30 檔、逐來源驗證門檻、來源登記 `data/etf-source-urls.json`、README 新增來源鏈一節
- 實測產出：VOO 501 檔 98.71%／DIA 30 檔 99.95%／QQQ 101 檔 99.84%（基準日當日）／SOXX 30 檔 99.85%
- 附帶修正 `index.md` 的 resources 目錄計數（原為 0 篇，實際 3 篇：twse-openapi-endpoints、twse-openapi-full、market-data-sources）

## [2026-11-03 16:40] wiki | 補記 SOXX 來源障礙的實測證據與人工上傳通道
- 實測結論：iShares／BlackRock 全部端點（latest-holdings.csv、舊式 .ajax CSV、產品頁、BlackRock 鏡像）皆 403 Access Denied；阻擋依據是**來源 IP 屬資料中心**（Akamai），非 UA／標頭 —— 帶完整瀏覽器標頭無效，連本機真實瀏覽器（headless Chrome）也被擋（`Reference #18.4752cd17…`，本機 IP 172.104.105.71 Linode）
- 官方 CSV 內容完整（代號／名稱／產業／市值／權重／股數），缺的只是可通過 Akamai 的存取方式；GitHub Actions runner 同為資料中心 IP → CI 無法繞過
- 已實作替代通道：`data/raw/official/SOXX_holdings.csv` 人工上傳（`max_age_days=45`，過期自動讓位給自動來源；不存在僅跳過）→ 更新於 `resources/market-data-sources.md` 第三節
- 對應程式變更（GitHub mklab-stock `8f76493`）：`manual_source_stale()` 新鮮度守門、SOXX 來源順序調整、新增 3 項測試（78 項全過）

## [2026-11-03 17:30] wiki | SOXX 官方檔案納入自動流程、SEC 存取規範、來源驗證原則
- SOXX 改用官方 iShares 下載檔（Ivan 手動下載提供，放入 repo `data/raw/official/SOXX_holdings.xls`）：解析 30 檔、權重 99.83%、基準日 2026-11-02；`max_age_days=45`（過期自動讓位給 TickerInside 自動來源）
- 官方檔案格式陷阱（實測）：檔名 `.xls` 實為 **Excel 2003 XML（SpreadsheetML）** —— `pandas.read_html` 讀不到、`read_excel` 回 format cannot be determined，且檔內含**未轉義的 &**（官方連結屬性）會讓 XML 解析器 ParseError；解法 `parse_spreadsheetml()`（xml.etree + 修 & + 支援 ss:Index），並以 `filter_equity_only()` 濾掉 USD CASH／XTSLA／WFFUT／IXTZ6 等 4 列非股票部位
- 新增「HTTP 200 不等於成功」驗證：`check_content_type()`＋`_preview()`，來源宣告 CSV 卻回 HTML／JSON 時直接報錯並附開頭 100 字元（Invesco action=download 的 415KB 網頁即此類）
- SEC EDGAR 存取規範寫入：不需 API key；UA 必須為「程式名稱＋版本＋可聯絡 Email」（例 `MKLAB Stock evan.hsia@gmail.com`，不接受編造信箱）；速率上限每秒 10 次、本專案控制在 2～3 次
- 新增附錄「來源驗證原則（通用）」6 條：200≠成功、副檔名不可信、403 分標頭／IP 型、人工檔要設期限、來源基準日必記、完整度逐來源驗證
- 對應程式變更（GitHub mklab-stock `6d979b6`）：82 項測試全過、QA Gate ALLOW DEPLOY
## [2026-11-03 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 1 large_pages | 133 stale_pages
## [2026-11-04 00:19:06] lint | 0 dir_perm_fixed, 12 file_perm_fixed | 1 large_pages | 133 stale_pages
## [2026-11-04 00:26:46] lint | 133 stale_pages
## [2026-11-04 00:44:43] lint | 133 stale_pages | 37 bad_tags
## [2026-11-04 00:45:32] lint | 133 stale_pages | 37 bad_tags
## [2026-11-04 01:01:43] lint | 133 stale_pages | 1 bad_tags
## [2026-11-04 01:02:49] lint | 133 stale_pages | 1 bad_tags
## [2026-11-04 01:06:30] lint | 133 stale_pages

## [2026-11-04 01:10] wiki | Tag 白名單檢查上線 + 全庫 tag 遷移（36 檔）
- `obsidian-lint.py` 新增第 7b 節：`CORE_TAGS`（47 個核心 tag，唯一來源 `system/frontmatter-rules.md`）+ 單頁上限 10 + `MERGED_TAGS`（官方「已淘汰並合併」對照 → 報告直接給建議）+ `TAG_FOLDER_EXCEPTIONS`（`clippings/` 專用 tag）+ readonly 區跳過；`REFERENCE_DOCS["schema-skill-sync-protocol.md"]` 補第 4 條同步規範
- 全庫遷移 36 檔（使用者選 B）：`source→data`(7)、`tw-stock→stock`(6)、`auto→automation`(3)、`knowledge→pkm`(3)、`integration→api`(2)、`lint→troubleshoot`(2)，以及 29 種無對照 tag 依建議清單遷移（`mklab-stock→dashboard`、`skills→hermes`、`quant／trading／strategy／market／technical-analysis→finance`、`ui／ux／design／dev／web-components／prototype→web`、`規範→schema`、`運維→deploy`、`文檔→pkm`、`零依賴→architecture`、`rss／technology／daily-news→news`、`cleanup／maintenance→troubleshoot`、`flow→workflow`、`ta-lib→python`、`skill-design→hermes`、`project→pkm`、`clippings→report` 等）
- 驗證：遷移後 36 檔的**內文（frontmatter 之後）完全未變**、YAML 有效、tag 全在白名單；lint 從「36 檔違規」→「✅ Tag 全部在白名單內」；一次性腳本放 `/tmp` 已刪除，遷移前備份於 `/root/backups/vault-tag-migration-20261104/`
- 附帶修正：`concepts/search-aggregation-logic.md` frontmatter 起始線有尾隨空白（`--- `）導致舊掃描漏抓 → 已正規化為 `---`；該檔與 `concepts/shared-stock-table.md` 的 owner 由 `root:root` 修正為 `root:www-data`
- 文件一致性：`system/frontmatter-rules.md` 分類統計（原列 48，實際 47）與 SKILL.md「48 個」均已校正為 47，並註明 `clippings/` 為資料夾專用例外
## [2026-11-04 01:11:12] lint | 133 stale_pages
## [2026-11-04 21:00:05] lint | 133 stale_pages
## [2026-11-05 21:00:06] lint | 0 dir_perm_fixed, 59 file_perm_fixed | 133 stale_pages
## [2026-11-06 17:45:07] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-06 21:00:05] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-07 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-08 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-09 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-10 21:00:40] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-11 00:21:39] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-11 00:28:44] lint | 0 dir_perm_fixed, 1 file_perm_fixed | 133 stale_pages
## [2026-11-11 21:00:40] lint | 133 stale_pages
## [2026-11-12 21:00:17] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages
## [2026-11-13 21:00:17] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages

## [2026-11-14 11:45] TwSE OpenAPI 全端點盤點 | 143 端點實測 + 月營收路徑驗證

- **實測**：對 `https://openapi.twse.com.tw/v1` 全部 143 端點逐一發 GET → **143/143 皆 HTTP 200 且可解析 JSON**。
- **發現**：mklab-stock 管線只用 **19 個**；其餘 124 個中 **36 個是可直接導入的候選**（依效益排序：月營收 `t187ap05_L`、
  官方 EPS `t187ap14_L`、營益分析 `t187ap17_L`、融資融券 `MI_MARGN`、開休市日 `holidaySchedule`、暫停交易 `TWTAWU`…）。
- **驗證使用者指定的 MOPS 月營收路徑**：`mopsov.twse.com.tw/nas/t21/{sii|otc}/t21sc03_115_9_0.html`
  → **仍可存取且為當期**（HTTP 200，456 KB／397 KB，出表日期 115/11/14，資料年月民國 115 年 9 月）；
  編碼為 **Big5（CP950）**，回傳是 HTML 表格。建議優先用 OpenAPI `t187ap05_L`（JSON、一檔即全市場 1,077 筆）。
- **實測限制**：`t187ap06_L_fh` 只回 1 筆全空；`t187ap14_L`／`t187ap17_L` 亦**不含金控／銀行／保險**（救不了金融股 EPS 缺口）；
  `t187ap06_L_basi` 只 9 家；`twtazu_od` 出表日期停在 1150605。

**寫入檔案**

| 位置 | 內容 |
|---|---|
| `resources/twse-openapi-usage-map.md`（新頁） | 完整 143 端點對照（已用／候選／範圍外＋實測筆數＋限制） |
| `resources/twse-openapi-endpoints.md` | 新增「2026-11-14 全量複測」段（含 ★ 候選表） |
| `resources/market-data-sources.md` | 新增 MOPS nas 月營收實測與 `t187ap05_L` 建議 |
| `resources/resources-index.md`、`index.md` | 連結與計數（resources 3 → 4 篇） |
| repo `data/raw/twse-openapi-usage-map.md` | 機器可讀對照（與本頁同步） |
| repo `mklab-stock-sources.html` | 第 8 節填實測結果、第 3 節加使用狀態、**新增第 12 節實測盤點** |
## [2026-11-14 21:00:17] lint | 0 dir_perm_fixed, 6 file_perm_fixed | 133 stale_pages

## [2026-11-15 10:20] ETF 補充資料改為官方自動化抓取

- **問題**：`data/etf-meta.json`（ETF 規模／受益人數／發行人／標的指數）停在 2026-11-02，
  因為一直是**半自動**（人工下載 CSV → 手動跑 `parse_etf_meta.py`），沒有任何 workflow 會跑它。
  該腳本檔頭記載「兩站表格是 JS 動態載入、找不到穩定 API」，所以過去不做自動化。
- **新發現**（Ivan 提供來源後實測）：兩個端點其實都可程式化取得
  - TWSE `wwwc.twse.com.tw/zh/ETFortune/etfExcel?...` → `text/csv;charset=ms950`、約 248 列
  - TPEx `info.tpex.org.tw/api/etfFilter`（篩選頁背後的資料 API；頁面上的 `blob:` 無法直抓）→ JSON、118 檔
- **決策（Ivan）**：官方自動化優先，獲取失敗再由人工 CSV 備援。
- **結果**：TWSE 247(auto)＋TPEx 118(auto)＝365 檔、as_of 2026-11-02 → **2026-11-15**；
  0050 規模 24,556→**25,608 億**、受益人數 374.1 萬→**395.7 萬**。
- **連帶修掉**：`classify_etf.py` 原本沒有任何排程呼叫，`etf-classified.json` 也停在 11-02 →
  新上市 ETF `00413A`／`00418A` 在 `stocks.json` 是 `unverified`／`is_etf=false`，接上分類後修正。
- **排程**：`daily-update.yml` 新增 `etf-meta` job（每週日 18:00）：
  `fetch_etf_meta → classify_etf → compute_indicators → QA → push`。

**寫入檔案**

| 位置 | 內容 |
|---|---|
| repo `skills/data/fetch_etf_meta.py`（新增） | 官方自動抓取 ＋ 備援鏈 ＋ 逐市場護欄 |
| repo `tests/test_etf_meta_2026_11_15.py`（新增） | 11 項測試（含 `rorYTD` 型別坑與護欄） |
| repo `CHANGES-2026-11-15-etf-meta-auto.md`（新增） | 完整變更記錄 |
| repo `.github/workflows/daily-update.yml` | 新增 `etf-meta` job |
| 本頁 `resources/market-data-sources.md` | 補上 ETF 補充資料的來源與自動化現況 |

## [2026-11-15 11:55] mklab-stock：00662 消失、市值／股本科口徑修正

Ivan 提出 6 項問題，逐項確認與修復（repo commit `0a5dd93d`）。

- **① 00662 富邦NASDAQ 整檔消失（最嚴重）**：根因是 `fetch_data.py` 的停牌沿用判定
  `_listed = set(capital_stock_map.keys())` 用的是**資產負債表**（公司財報），
  而 **ETF 沒有資產負債表**（實測 t187ap03_L／t187ap07_L 都不含 0050／00662）
  → ETF 一停牌就被判「不在上市清單」→ 不沿用 → 整檔消失。
  （一般股票 1808 潤隆在清單內所以倖存 —— 這就是「股票活著、ETF 消失」的原因。）
  修正：`_listed` 併入官方基金清單 `etf_ref`；並新增 `restore_missing_etfs()` 把已丟掉的補回。
- **② 5 拆 1**：新增 `data/corporate-actions.json`（逐筆附來源）＋套用邏輯；
  停牌期間標 `suspended`、不冒充現價。**TWTAWU／TWT48U_ALL 實測都不含 00662**，
  故分割倍數來自 Ivan 提供之公告（已記來源），停止日與最後成交價由 K 線交叉驗證。
  `qa_gate` 的「>30% 阻擋」已排除公司行為，否則 11-17 恢復日會誤擋 CI。
- **③ price=null 卻留舊市值**：4 筆（00625K／00643K／00707R／1538）→ 改 null ＋ QA ERROR 規則。
- **④ 檔案大小**：實測 **1,266.8 KB < 1,300 KB**，`test_known_errors` 145/145 通過
  （Ivan 看到的 1,418 KB 與現況不符）。距上限僅 33 KB，未來新增整檔欄位須改獨立檔。
- **⑤ 00413A／00418A 分類**：已於 commit `e0397e11` 修正，本次驗證 `type=etf`。
- **⑥ ETF capital_stock 0 → null**：233 筆已清空（ETF 359 檔現全為 null）；
  一般股票的 0 不動（那是真的異常）。
- **⑦ ETF 持股 n=null（299 筆）**：已是既有正確設計（前端顯示「—」），無需修改。

**待決策**：K 線／技術指標仍用**原始價**，跨越分割日會不連續（MA／RSI 被 5 倍跳空扭曲）；
`adj_close`（還原收盤）欄位在前端已預留但沒有資料在填。

## [2026-11-15 11:55] ETF 分割史：從元大台灣50 到富邦NASDAQ

- **元大台灣50 (0050)** 於 2025-06 完成 1 拆 4，資料區間 2025-08-01 起已完整，無死值列。
- **富邦科技 (0052)** 於 2025-11 完成 1 拆 7，K 線顯示 2025-11-18 (245.3) → 11-19 至 11-25 連續 5 天同價 60.6（死值列），11-26 收 35.35。驗證倍數 245.3/35.35 = 6.94 ≈ **7**，符合公告。K 線中 11-19~11-25 的 5 天同價死值列須剔除。
- **國泰臺灣加權正2 (00663L)** 於 2025-06 完成 1 拆 7，資料區間 2025-08-01 起無跳空，資料乾淨。
- **元大台灣50正2 (00631L)** 於 2026-03 完成 1 拆 22，K 線顯示 2026-03-24 收 443.15 → 2026-03-25 起 35.26（連續 4 天同價），2026-03-31 收 19.26。本站驗證 443.15 / 19.26 = **23.0**，公告倍數 **22**。分割期間出現 **4 天死值列**，須剔除。
- **群益臺灣加權正2 (00685L)** 於 2026-07 完成 1 拆 24，K 線 2026-06-30 收 306.0 → 2026-07-07 收 12.23，驗證 306.0/12.23 = **25.02** (含復刊當日變動)，公告倍數 **24**。分割期間無死值列（僅 1 天）。
- **元大科技市值 (0053)** 2026-12-08 預計完成 1 拆 8，目前 K 線資料未顯示跳空（事件未發生）。
- **富邦NASDAQ (00662)** 2026-11-11 停止交易，2026-11-17 預計復牌。分割倍數 5:1 來自 Ivan 提供之公告（2026-04 底受益人會議通過）。**TWSE OpenAPI 的 TWTAWU（暫停交易證券）與 TWT48U_ALL（除權除息預告）實測均不含本檔**，故無法由現有端點自動取得。停止交易日與最後成交價可由 K 線最後一根（2026-11-10 收 117.8）交叉驗證；分割倍數來自使用者提供之公告，現有端點無法取得。
- **統一 FANG+ (00757)** 2026-11 中下旬投票，預估 1 拆 7，若 2026-12-03 受益人會議通過則正式執行。倍數為預估（estimated），未正式表決，倍數仍可變。
- **富邦台50 (006208)** 2026-12-18 受益人會議表決，預估 1 拆 8，尚未表決，倍數為預估（estimated），未正式執行。

> **註**：所有分割案例均已記錄於 `data/corporate-actions.json`，`resources/etf-splits.md`，以及 `log.md` 第 912 行。K 線死值（連續多日同價）已在上述分析中標記，未來修正時請務必剔除該等死值列，以免影響技術指標。



## [2026-11-15 12:40] 公司行為自動化上線：QA 規則＋每日排程＋前端標註

**已上線 commit `e71ba900`（CI：qa-gate ✓、pages ✓）**

- **QA Gate 新增三條規則**（`skills/qa-gate/qa_gate.py`）：
  - `CORPORATE_ACTION_UNSOURCED`（**ERROR**）：已執行（done）的公司行為必須有 source／type／ratio>0／resume_date；
    規劃中（pending/planned）至少要 source。缺漏即 **BLOCK DEPLOY**。
  - `DEAD_VALUE_RUN`（WARNING）：回溯最近 20 個快照，找「連續同價 **且** 成交量一字不差」≥3 天的死值列。
  - `CORPORATE_ACTION_DETECTED`（WARNING）：自動偵測的跳空候選尚未登錄時提醒（目前 27 檔）。
- **每日排程接入**（`.github/workflows/daily-update.yml`）：在 `compute_indicators` 前新增
  `repair_history.py && detect_corporate_actions.py`，讓死值列修復與分割偵測每天自動跑。
- **前端標註**：research 頁個股資訊卡標題顯示「已分割 7.0:1」徽章
  （`.ca-badge` 於 `assets/css/component.css`，純用設計令牌；line 上實看：0052 顯示「已分割 7.0:1」）。
- **還原價套用範圍**：僅 0052 ÷7、00631L ÷22、00685L ÷24 三檔已落在 K 線序列內者；
  0053（12-08 才執行）與 00662（11-17 復牌）**刻意不套用**，避免均線與股價脫節
  （實測曾誤除：0053 ma20=28.61 對 price=222.75；修正後 ma20=228.84）。
- **死值列清除**：27 檔、265 列（0052 五列 60.6、00631L 四列 35.26…）已從
  history 快照與 K 線檔一併剔除；防護清單改為**累積式**（`removed_cells`），
  避免冪等重跑把清單覆寫成空（曾因此讓 K 線死值列復活）。
- **誠實標記**：00663L 只知道「2025 年 6 月完成」，未給換發日 → `resume_date="2025-06"`、
  `date_precision=month`，**不編造日期**。

**待 Ivan 確認**：偵測器列出 27 檔跳空候選，其中明顯是未登錄公司行為者：
00673R ≈1:4、00674R ≈1:5、00706L ≈1:4、00715L ≈1:1.93（反分割）、
2327 國巨 ÷3.82、8422 可寧衛 ÷10.1、7780 大研生醫 ÷9.09。


## [2026-11-15 14:10] 公司行為登錄 21 筆（反分割／分割／減資）＋減資還原公式

**commit `30f0a6ee`（CI：qa-gate ✓、pages ✓）**

Ivan 指示「執行 1：全面查證後登錄，並修復偵測器缺陷」。

### 1. 偵測器缺陷修復（根因）
`min_gap_days` 用**日曆日**，週五→週一剛好 3 天就過關 → 槓桿／反向 ETF 的正常行情
被誤報成公司行為（29 檔候選中有 8 筆是純週末跳空、缺 0 個交易日）。
改為用 `data/history/*.json` 檔名當**交易日曆**，要求「該標的真的沒交易的交易日 ≥2 天」，
並自動帶出 `halt_from`（第一個缺的交易日）。候選 29 → 21 → 登錄後 0。

### 2. 還原價新增兩種事件（原本只支援分割）
`ratio` 語意統一為**新股／舊股**：分割 7、反分割 0.25、減資 0.75。
- **反分割**：事件前價 ÷ ratio（ratio 0.25 ＝ 4 股併 1 股 → ×4）
- **現金減資**：事件前價 =(前收 − 每股退還股款) ÷ ratio
  （瑞儀 25% 現金減資、每股退 2.5 元：(81.3−2.5)÷0.75 = 105.07；只除 0.75 會得 108.4，偏離 3.3 元）
- 現金減資的退還款＝**減資比率 × 面額 10 元**（榮運 50%→5 元、台產 30%→3 元、泰銘 28.28%→2.828 元），
  且**必須扣掉**才對得上本站 K 線（不扣的版本誤差 20~100%）。

### 3. 官方管道實測結論（下次直接照用）
- **比率查不到**：TWSE 143 ＋ TPEx 225 個 OpenAPI 端點**都沒有**分割／減資比率欄位。
- **停牌區間查得到**：`TWTBAU1`（暫停先賣後買當沖預告）帶 `Reason="ETF分割"`，
  例如 `0053 1151127~1151203`；TPEx `tpex_spendi_history` 有歷史停復牌（限當年度）。
- **公告全文查得到**：MOPS 重大訊息鏡像 `finance.biggo.com.tw/news/twse_major_<代號>_<民國日>_<時間>`、
  goodinfo 公告頁、富聯網 money-link、Yahoo 股市新聞；ETF 反分割另有證交所新聞稿 PDF。
- **內建 web_search 後端在本環境回 0 筆**（連「台積電 股價」都 0）→ 改用抓
  `html.duckduckgo.com/html/?q=` 結果頁當檢索入口，實測可用。

### 4. 登錄結果（registry 共 30 筆，每筆附官方來源與 K 線交叉驗證）
| 類型 | 檔數 | 內容 |
|------|------|------|
| split（含面額變更） | 13 | 原 9 檔 ETF ＋ 2327 國巨 1拆4、6949 沛爾生醫 1拆20、7780 大研生醫 1拆10、8422 可寧衛 1拆10 |
| reverse_split（反分割） | 4 | 00673R／00706L 0.25、00674R 0.2、00715L 0.5 |
| capital_reduction（減資） | 13 | 彌補虧損 8 檔（1516/2314/2321/2380/3057/3321/3593/6550）；現金減資 5 檔（1563/2607/2832/6176/9927，含每股退還款） |

還原後 24 檔序列全部連續（邊界殘差 0~10%＝停牌期間正常市場漲跌）。
前端標籤也分三種（線上實看）：`減資 25%（每股退還 2.5 元）`、`反分割 2:1`、`已分割 10:1`。


## [2026-11-15 16:20] 官方公司行為預告接入每日更新（不必等跳空才發現）

**commit `327d99d8`（CI：qa-gate ✓、pages ✓）**

Ivan 指示「做第一項」：讓未來分割／減資**還沒發生就先知道**。

### 新增
- `skills/data/fetch_split_schedule.py`：抓官方三個端點
  - TWSE `TWTBAU1`（暫停先賣後買當沖**預告**表）／`TWTBAU2`（同表歷史）
  - TPEx `tpex_intraday_trading_pre`（上櫃對應表）
  只留 `Reason` 含「分割／減資／換發」者 → `data/corporate-actions-schedule.json`（附民國＋ISO 日期）
- `--register`：未登錄者以 `status=planned`、`ratio=null` 寫入 registry（冪等；**已人工登錄者絕不覆寫**）
- QA 新規則 `CORPORATE_ACTION_UPCOMING`（WARNING）：官方預告尚未登錄時提醒
- 前端：planned 顯示「分割預告／反分割預告／減資預告」（**不寫任何數字**）
- daily-update 每日跑（排在 build_kline 之前）

### 為什麼安全（設計要點）
- 預告**只有區間與原因、沒有比率** → 一律 `ratio=null`，**絕不推測倍數**；
  `load_actions()` 會略過沒有 ratio 的條目 → 不影響 MA/RSI
- `planned` **不觸發停牌**（sanitize 只對 `status=pending` ＋ `halt_from` 生效）
- **收緊漲跌幅豁免**：只有「已量化（有 ratio）且 done/pending」才豁免；planned 無 ratio 者
  若出現異常漲跌，改列 WARNING（避免預告變成掩蓋真實異常的後門）

### 首跑實測（2026-11-15）
```
0053 元大科技市值  ETF分割   2026-11-27~12-03  [upcoming]  ← 已在 registry（pending，12-08 換發）
6108 競國         減資      2026-12-07~12-11  [upcoming]  ← 自動登錄 planned
```
線上實看：`6108 競國 +4.33% 減資預告`。

### rebase 小插曲
推送時被當日 `daily-update` 排程（ea1ef442，etf-meta 週日任務）插隊 → 非 fast-forward。
解法：`git checkout --ours data/stocks.json`（取遠端版）→ **本地重跑 sanitize＋compute_indicators 決定性重建**
→ `GIT_EDITOR=true git rebase --continue`。驗證 30→31 筆、既有欄位零差異、無資料遺失。
## [2026-11-15 21:00:17] lint | 0 dir_perm_fixed, 14 file_perm_fixed | 2 missing_fields | 1 orphans | 133 stale_pages
## [2026-11-16 01:54:45] lint | 0 dir_perm_fixed, 11 file_perm_fixed, 0 group_fixed | 2 missing_fields | 1 orphans | 133 stale_pages
## [2026-11-16 01:55:54] lint | 2 missing_fields | 1 orphans | 133 stale_pages
## [2026-11-16 02:20:51] lint | 1 orphans | 133 stale_pages
## [2026-11-16 02:20:52] lint | 1 orphans | 133 stale_pages
## [2026-11-16 02:22:27] lint | 1 orphans | 133 stale_pages
## [2026-11-16 02:37:32] lint | 0 dir_perm_fixed, 1 file_perm_fixed, 0 group_fixed | 2 orphans | 133 stale_pages


## [2026-11-16 02:30] Vault 權限與缺欄位問題：治本（A+B1）

Ivan 問「撰寫 WIKI 時經常出現權限與缺欄位問題，未來能不能避免」→ 根因兩個，都治本了。

### 根因 1：目錄缺 setgid，而 lint 每天把 setgid 拔掉
- Vault 根有 setgid（drwxrwsr-x），但 **343 個子目錄全部沒有** → Agent 以 root 新建的檔案
  群組變 root，www-data 落到 other 只有 r-- → WebDAV 無法 PUT/DELETE。
- `obsidian-lint.py` 的 `DIR_PERM_MODE = 0o775` **不含 setgid** → 每天 lint 把 s 位清掉；
  且權限迴圈只 `chmod`、**從不 chgrp** → 修的是 mode、壞的是 group，警告天天重現。

**修法（已完成）**：全 Vault `chgrp -R www-data`（849 項）＋ 所有目錄 `chmod g+s`（343 個，缺 0）
＋ lint 改 `0o2775` ＋ 迴圈補 `p.chown(-1, gid)`（群組取 Vault 根）。
驗證：lint 二次跑「權限（含 setgid 與 www-data 群組）均正確」；以 root 新建檔自動得 `root:www-data`。

### 根因 2：新增頁面沒帶 frontmatter（lint 必填 7 欄）
本次的「缺失欄位 2 處」就是我新增的 `resources/corporate-actions.md`、`resources/etf-splits.md`。

**修法（已完成）**：新增 `/root/.hermes/scripts/vault_new_page.py`
- `--new`（自動組 frontmatter＋權限＋自我驗證）、`--fix`（只補不覆蓋）、`--touch`（只更新 updated）
- type 依資料夾推斷；tags 讀 `system/frontmatter-rules.md` 白名單，非白名單拒絕寫入
- 21 項單元測試（含實測抓到的兩個 bug：`tags: [etf]` 字串被逐字元驗證、標題誤取 code fence 內的 shell 註解）
- 兩個問題頁面已用它補齊；維基警告由 3 → 1（殘 1 為「過期頁面 133 個」既有清單）

### 新增規範頁
`system/vault-write-rules.md`（type: schema），並加入 `system/system-index.md` 索引。
## [2026-11-16 02:55:39] lint | 0 dir_perm_fixed, 11 file_perm_fixed, 0 group_fixed | 1 orphans | 133 stale_pages
## [2026-11-16 02:55:39] lint | 1 orphans | 133 stale_pages
## [2026-11-16 03:44:57] lint | 0 dir_perm_fixed, 5 file_perm_fixed, 0 group_fixed | 1 orphans | 133 stale_pages
## [2026-11-16 08:38:43] lint | 133 stale_pages


## [2026-11-16 13:30] Hermes Agent 更新 v0.22.5 → v0.23.1（含 OOM 根因處置）

- 執行 `hermes update`（Ivan 指示）。程式碼 944799ab → **3b42157858 = v0.23.1**
- ⚠️ **根因：桌機版（Electron）打包階段 OOM**——VPS 只有 1.9 GB RAM、swap 495 MB，
  Node 打包峰值撐不住（dmesg: Memory cgroup out of memory, node-MainThread）。
  這也是 11-07 那次更新中斷的原因。
- **處置（Ivan 確認不需要桌機版）**：`hermes uninstall --gui --yes`
  → 移除 apps/desktop/{dist,release,node_modules}（343 MB；dist 是 6/27 舊產物、gitignored；
  userdata 從未存在 ＝ 桌機版從未使用）。之後更新改用 `--yes --no-gateway-restart` 續完，
  **跳過桌機版建置、秒完成**。
- 驗證：v0.23.1、`hermes update --check` 不再回報 unfinished、config 無重複頂層鍵
  （_config_version 52→53）、自訂 auxiliary.vision 保留、bundle skills 同步 5 個。
- **尚待：gateway 需重啟**才能載入新版（本次刻意用 --no-gateway-restart 以免打斷對話；
  重啟無法從 gateway 內部執行，須由 Ivan 在 Telegram 打 /restart）。
- 備份：`/root/backups/hermes-update-20261116_1217/`（config.yaml + .env）
- 註：更新未動到自訂 skill（obsidian-lint／obsidian-wiki／vault_new_page.py 三處修改均在）。
## [2026-11-16 21:00:17] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-17 03:34:00] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-17 03:34:05] lint | 133 stale_pages
## [2026-11-17 21:00:10] lint | 133 stale_pages
## [2026-11-18 21:00:32] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-19 21:00:33] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-20 21:00:32] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-21 21:00:32] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages

## [2026-11-22 22:45] market-data-sources 更新 | 解析 GitHub dj8111/taiwan-etf-holdings 後實測並登錄兩個新來源：
  ① TWSE MIS 反向 API `mis.twse.com.tw/stock/data/all_etf.txt`（單請求全市場 359 檔淨值/收盤/折溢價/前日淨值，
  實測 ✅ 0050 NAV=84.68、折溢價 −0.27%，需 Referer；歷史須每日盤後累積）
  ② 國泰投信官方持股 Excel API `cwapi.cathaysite.com.tw/api/ETF/DownloadETFWeightExcel`
  （00878=CN 已驗證，56 列完整持股＋官方每單位淨值 NT$27.98）。
  另記錄 MoneyDJ 持股頁 Basic0007a 已失效（JS 空殼；同站 Basic0004 費用頁仍 SSR 可用）。
  與 repo `mklab-stock-sources.html` 第 6 節同步（同日 commit）。

- **2026-11-22** 市場資料來源總表：新增集保 TDCC OpenAPI（134 端點；1-5 股權分散表、2-41 ETF 月分析表實測通，中文欄名 BOM 陷阱）與期交所 TAIFEX OpenAPI（135 端點 spec 解析完成；資料端點自 VPS 回 UI 殼、疑似限台灣 IP 待驗）；同步寫入 repo `mklab-stock-sources.html`（第 5/6 卡）；國泰持股列狀態更新為已導入。
## [2026-11-22 21:00:32] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages

- **2026-11-23** 市場資料來源總表：新增「主動式 ETF 13 家投信官方端點速查」（統一/群益/安聯/中信/野村/台新/玉山/復華/凱基/永豐/聯博/第一金/摩根/兆豐，含基準日欄位對照與各家陷阱；與 repo mklab-stock-sources.html 第 13 卡同步）；fetch_etf_holdings_active.py 每日採集已導入，37 檔中 34 檔官方直出。

- **2026-11-23** 市場資料來源總表：卡 13 改名「ETF 發行商官方持股端點」＋新增各投信可獲取性總表（361 檔：官方直出 73＋混合 50＝123 檔官方持股、CMoney 備援 236、無資料 2；14 家投信破解）；保管費 359/361 補齊（integrate_etf_extras.py）；與 repo sources.html 第 13 卡同步。
## [2026-11-23 21:00:32] lint | 0 dir_perm_fixed, 8 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-24 21:00:32] lint | 0 dir_perm_fixed, 8 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-25 21:00:33] lint | 0 dir_perm_fixed, 8 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-26 21:00:34] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-27 21:00:32] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-28 15:24:50] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 133 stale_pages
## [2026-11-28 16:32:18] lint | 132 stale_pages
## [2026-11-28 21:00:12] lint | 132 stale_pages
## [2026-11-29 21:00:12] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages
## [2026-11-30 21:00:11] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages
## [2026-12-01 21:00:12] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages
## [2026-12-02 21:00:11] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages
## [2026-12-03 21:00:08] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages

## 2026-12-04 市場資料來源：街口/華南永昌/摩根持股來源調查完成

- 更新 `resources/market-data-sources.md`：摩根列 🧪→✅（PR #36 parser 修復，00989A 63 筆/00401A 55 筆復活）；華南永昌 🔴→🟡（hnfunds.com.tw 官網確認、009808 頁渲染成功、官方聲明每日公告投資組合、資產配置 tab 待深挖）；街口 🟡 補 00693U etf-info/34 資料內容實錘（資產配置/期貨部位 487 口/PCF 日期選擇器/每日淨值）
- 雙寫入：repo `mklab-stock/docs/TAIWAN_OFFICIAL_DATA_SOURCES.md`（台股官方資料來源與 API 整理，含成功/未成功全記錄、法人釐清、整合建議）
- 調查全程唯讀 GET、API 端點皆來自頁面實際請求觀察、未執行 POST、未繞過 token/登入

- 2026-12-04 16:45 [導航留痕] type=mklab 任務：導航機制建置測試；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
- 2026-12-04 17:00 [導航機制] wiki_navigate.py 上線（--type mklab/etf/general＋STALE 警告＋log 留痕）＋market-data-sources/dev.md 加 last_verified＋obsidian-wiki v5.1（任務型導航寫入 Startup Navigation，schema/policy 路徑修正為小寫）——Ivan 指示全執行 A~E

## 2026-12-05 看門狗事件：12-04 資料滯後雙告警診斷＋修復（mklab-stock main=8d062c12）

- 看門狗告警①TWSE 記錄 12-04>公告 12-03＝誤報（MI_INDEX 備援合法、STOCK_DAY_ALL 翻新前公告日滯後）②TPEX 118 檔卡 12-03＝真事件（12-04 14:01 早班搶跑＋同日跳過擋死補抓）
- 修復：`673381a2` 回補 117 檔上櫃 ETF（00870B 無成交正確保留）＋1306 檔成交量定稿回寫＋append_prices 同步；`8d062c12` fetch_data 同日跳過一般化；看門狗 v3（MI_INDEX 證實 ℹ️＋TPEX 無成交豁免 ℹ️）重跑全綠 1455/1/1/1
- 驗證：qa_gate ALLOW DEPLOY、pytest 271 passed、線上 Pages 已更新
- 詳見 project/mklab-stock/mklab-stock-dev.md「看門狗事件」章節
## [2026-12-04 21:00:21] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 2 invalid_type | 1 large_pages | 132 stale_pages

- 2026-12-05 02:20 [導航留痕] type=mklab 任務：看門狗 TWSE/TPEX 日期異常（12-04>公告12-03、118檔TPEX停在12-03）診斷；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-05 03:34 [導航留痕] type=etf 任務：ETF 資料庫最終補完 Phase 1 唯讀盤點（母體/覆蓋率/NAV/持股/費率/網址/coverage/gaps）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, resources/etf-splits.md

- 2026-12-05 05:40 [導航留痕] type=etf 任務：ETF Phase2 完成：P0 稽核動態化+0053停牌定性+00682U candidate gap｜P1 006204 277筆/JPM 55+63筆入庫｜P2 meta U6 六檔(370)｜P3 費率 11 檔(370)｜P4 網址 118/118｜branch agent-hermes-etf-phase2-20261205 commit 7b931bf5 待 Ivan 開 Draft PR；讀取頁：schema.md, policy.md, resources/market-data-sources.md, resources/etf-splits.md

- 2026-12-05 09:27 [導航留痕] type=mklab 任務：Validator/QA 盤點重點寫入 wiki＋開發日誌（A＋ 方案已批准）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-05 21:00:13] lint | 0 dir_perm_fixed, 11 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages

- 2026-12-06 12:52 [導航留痕] type=mklab 任務：tests 精簡＋測試檔移植路線圖寫入；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-06 21:00:09] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages

- 2026-12-07 00:51 [導航留痕] type=mklab 任務：PR#48 最後驗收：DATA_FETCH_ERROR 有效收盤價證據＋PRE_LISTING 能力缺口揭露（listing_date=實際上市日，預定日期串接列後續任務）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-07 03:59 [導航留痕] type=mklab 任務：四項剩餘工作最終執行評估（唯讀）：MI_INDEX 防護/街口華南 DOM/fees-ssot verified_at/tests 移植路線圖；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-07 21:00:09] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages

- 2026-12-08 08:47 [導航留痕] type=mklab 任務：PR59合併後 VPS部署與Cronjob唯讀驗證；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-08 21:00:10] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 large_pages | 132 stale_pages

- 2026-12-09 06:44 [導航留痕] type=mklab 任務：industry 成分股表格加漲跌欄位（1D/5D/20D/60D/180D/YTD/1Y/3Y）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-09 15:58 [導航留痕] type=mklab 任務：Phase 3 上游資料補足：indices 洞偵測＋11 檔個股歷史回補（TWSE/TPEX 官方）＋54 檔短歷史盤點公告；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-09 17:11 [導航留痕] type=mklab 任務：Phase 4 前端欄位切換：industry 成分股表 +120D／產業表交易日欄顯示／美股 chg_ytd 命名（PR #74 已合併 3c78cc10b）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-09 21:00:39] lint | 0 dir_perm_fixed, 12 file_perm_fixed, 0 group_fixed | 1 missing_fields | 1 large_pages | 1 orphans | 132 stale_pages

- 2026-12-10 02:20 [導航留痕] type=mklab 任務：PR #77 合併後 VPS 同步與驗收；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 03:07 [導航留痕] type=mklab 任務：共用模組化評估盤點（檔案精簡化）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 06:43 [導航留痕] type=mklab 任務：GitHub main 重同步確認（遠端為主）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 09:00 [導航留痕] type=mklab 任務：PR #100 隔離環境完整資料庫稽核；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 10:13 [導航留痕] type=mklab 任務：PR #100 UNTRADED reconciliation 小修正；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 11:50 [導航留痕] type=mklab 任務：PR #101 唯讀審查；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 13:35 [導航留痕] type=mklab 任務：PR-A stocks.json null 條件序列化 PR #102 f7eb7c260；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 14:00 [導航留痕] type=mklab 任務：Schema 契約調查 PR #103 draft 7942c923a；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-10 14:44 [導航留痕] type=mklab 任務：Schema Phase 1 PR #105 71987d6af；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-10 21:00:42] lint | 0 dir_perm_fixed, 10 file_perm_fixed, 0 group_fixed | 1 missing_fields | 1 large_pages | 1 orphans | 132 stale_pages

- 2026-12-11 00:04 [導航留痕] type=mklab 任務：PR#90 corporate-actions Phase0 盤點補完；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-11 01:03 [導航留痕] type=mklab 任務：PR#90 Phase1 SSOT+當沖分離+parity QA+listing_date+收斂 實作；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-11 03:26 [導航留痕] type=mklab 任務：daily-update#395/396 五檔主動式ETF持股來源修復；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-11 09:04 [導航留痕] type=mklab 任務：009834/009835 補資料評估: nStock+CMoney 四網址實測；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-11 21:00:39] lint | 0 dir_perm_fixed, 9 file_perm_fixed, 0 group_fixed | 1 missing_fields | 1 large_pages | 1 orphans | 133 stale_pages

- 2026-12-11 22:42 [導航留痕] type=mklab 任務：PR115 PhaseA P0完整性+P1假日修正盤點；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 00:13 [導航留痕] type=mklab 任務：Phase B 交易日資料補抓閉環：唯讀盤點與 PR #114 計畫更新；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 05:05 [導航留痕] type=mklab 任務：2026-12-12 原始60筆缺口逐筆追蹤盤點完成（唯讀）：FIXED_VERIFIED 4（PR#107 holdings）/ NATURALLY_RESOLVED 42（NAV例行回補）/ RULE_CHANGED_NOT_FIXED 1（snapshot）/ STILL_OPEN 10 / BLOCKED 0 / N/A_VERIFIED 3（SEC下市）。結果寫入 PR#106 plan 文件附錄（head 217e8f8b8）與 PR body。#32-#100 對原始60直接修復0筆。P0=snapshot unknown4靜默除註冊。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 05:27 [導航留痕] type=mklab 任務：PR #106 補強完成（HEAD fd7df9216）：00419A 降級 PARTIALLY_FIXED_VERIFIED（MoneyDJ 第三方前十大+n=null，非官方）；NAV 42 維持 NATURALLY_RESOLVED（原始定義=MISSING_DATASET_ENTRY 已解），12-07 歷史缺列 42/42 列 G-NAV-HIST 治理項；統計 FIXED 3/PARTIALLY 1/NAT 42/RULE 1/STILL 10/NOT_APP 3 合計 60。unknown 4 檔核實：6806 森崴能源 MOPS 下櫃 2026-06-22 吻合；2867 三商壽媒體報導下市待官方原文；00793B/00847B 未查得官方證據。gap 消失主因 PR#100 emit 條件+2431 停牌排除（RULE_CHANGED）。2431 減資停牌 12-03、復牌 12-14 重驗三條件。下一階段：第一批 A TWIIE/F BFIAMU（先驗證）→ B+C 009830 holdings/fees → D 00682U 87 逐日；第二批 E 指數其餘 → F 治理（退場規則待裁決）。僅改 PR106 文件+body，未動正式資料，維持 Draft。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 06:18 [導航留痕] type=mklab 任務：PR#106 第一階段實作：NEEDS_REVIEW 治理 + 00682U disposition；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 06:34 [導航留痕] type=mklab 任務：PR#117 第二輪補強：00682U 官方證據追溯＋main 同步；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 07:11 [導航留痕] type=mklab 任務：PR #117 第三輪最小範圍補強：close_raw/trades/value/endpoint 語意驗證；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 07:18 [導航留痕] type=mklab 任務：PR #117 第三輪完成（HEAD d71c88451）：close_raw 僅接受 '--'/'—' 標記（移除 float 反推）、volume/trades type-is-int＋分類一致性、value 列必要＋格式/合理性、endpoint urlparse 嚴格白名單；測試 167/167＋新增30負向、QA ALLOW、CI qa-gate 3m4s pass；合法87筆29+58不變、正式資料零變動、OPEN/Draft 等審查；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 08:18 [導航留痕] type=mklab 任務：Batch 1（PR-7~9 測試整併第一批）第二輪修正與驗收：Harness.add_testcases unittest 語意嚴格化、暫存清理、重複 import、覆蓋對照；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 08:41 [導航留痕] type=mklab 任務：Batch 1 PR-7~9 完成（PR #118 Draft, HEAD 72d9a0ce0）：Harness.add_testcases 語意嚴格化（SKIP/xfail/unexpected 不記 PASS、setUpClass 顯式驅動、subTest 全列）、zip 版 extend 回歸已修（main 2/3元組相容）、EndToEnd TemporaryDirectory 零洩漏、重複 import 與 with-open 清理、run_all 分類同步3刪檔；72/22/36/275、run_all 23/23、CI qa-gate+build pass、data/ 零變動；註：--list 23檔（現行基底26-3，zip 說明21係舊基底漂移）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 09:49 [導航留痕] type=mklab 任務：Batch 2（PR-10~12）第二輪審查與低風險修正：A watchdog+mi_freshness 整併、B database_audit+db_quality（mkdtemp/模組狀態/reload 污染修正）、C telegram 與 futures scope 評估分離、FAIL/SKIP 語意釐清；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 10:04 [導航留痕] type=mklab 任務：Batch2 收尾：A watchdog 併入 mi 全6類67項(171全過,修中段 unittest.main 提早exit掩蓋62項)；B database_audit 併入 db_quality 44項(211全過,TemporaryDirectory+addCleanup 還原 q 三變數,移除 reload)；C 不整併保留分離。ZIP 基底107舊版 vs main 167 項，深漂移嚴禁盲套。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 10:36 [導航留痕] type=mklab 任務：Batch3（PR-14-13）任務啟動：解壓 BATCH-3-PR-14-13.zip，先盤基底漂移與測試整併方案；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 10:50 [導航留痕] type=mklab 任務：Batch3 PR-14~13 完成：PR #120 Draft（head 91fe0bc6b，base main d3451575a）。mklab-core 新增 _test 匯出+typeof 守衛、test_frontend(61)+test_valuation(20)→test_js(81) 名稱集合一致、本機 run_all 20/20 + qa-gate 過、CI qa-gate pass。瀏覽器驗證需注意 base-href /mklab-stock/ 前綴，本機須從父目錄 serve。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 11:00 [導航留痕] type=mklab 任務：Batch3 PR-13~14 最終驗收完成（PR #120 Draft, HEAD 91fe0bc6b）：探針重跑舊套件 61+20 與新 test_js 81 名稱集合完全一致、估值數字字面 47/47、_js.js 沙箱 window===globalThis 且 fetch 預設 fail-closed、_test 僅測試消費且生產無枚舉、瀏覽器三頁（index/industry/portfolio）Console 攔截零錯誤、本機 run_all 20/20+655案、qa-gate EXIT0、CI qa-gate pass。盤點：PR-6 無獨立紀錄（疑跳號）；殘留 regex 僅 screener 內嵌與欄位設定靜態檢查（規格保留）；PR-15 拆 known_errors 建議續緩。待 Ivan 核准合併 #120。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 11:38 [導航留痕] type=mklab 任務：PR#106 同步最新 main da58ef05f 並最終驗收完成（Draft, HEAD 5be33af72）：merge 非 force 同步（908c354db）＋驗收修正。實測 gaps 最新 304（open15/pending289/suspended0，tw-kline候選7,499日）、00682U 245列/87日、NAV375、fees三鍵皆無、indices五檔close null、2431 resume 12-14、data-status已同步。修正文件：§6.1母體數字(344→304取代註記)、附錄一supersession＋§B FIXED3+PARTIAL1＋序號02降級、F7 data-status同步狀態、基準SHA da58ef05f、新增附錄三 A/B/C 執行計畫（A=BFIAMU探針綁定；B=009830 holdings+fees3，B1先行；C=00682U MI_INDEX逐日+對照組雙閘；順序B1→A→B2→C）。僅改計畫Markdown一檔，未動正式JSON/程式/排程；CI build-check pass（docs-only，qa-gate路徑未觸發）、PR MERGEABLE。待 Ivan 核准合併與第一批授權。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 12:45 [導航留痕] type=mklab 任務：PDF 辨識能力改善評估：盤點 pypdf/pdftotext/Pillow、評估 Tesseract/OCRmyPDF/Docling，僅評估測試不改正式系統；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 13:00 [導航留痕] type=mklab 任務：輕量 PDF 架構定案＋B1 費率核實：Tesseract 保留/OCRmyPDF+Ghostscript 評估卸載；B1 00421A/00422A/009830 核實；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 13:22 [導航留痕] type=mklab 任務：B1完成 PR#121 Draft：00421A/00422A 經理0.6%/保管0.12%（官方DM p4，CID缺字→OCR複核一致）；009830 經理0.65%固定/保管門檻0.15%(≤100億)/0.12%(>100億) aum_threshold，來源 ctbcinvestments.com.tw/Etf/00724888/Info（正確域名非 ctbcasset）；環境留Tesseract、卸OCRmyPDF/Ghostscript；QA gate 本地275/275＋CI pass；舊臨時分支 fix/b1-evidence 已刪(2500e085e)；輕量PDF架構寫入 docs §2.7.10；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 13:28 [導航留痕] type=mklab 任務：PR#121 最後驗收：009830 保管費100億級距邊界測試(99.99/100/100.01)、aum.as_of vs effective_fee.as_of 語義、OCR 峰值記憶體與逾時保護；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 13:38 [導航留痕] type=mklab 任務：PR#121 最後驗收完成（HEAD 7d031d7d8，Draft/OPEN/MERGEABLE）：009830 邊界 99.99/100→0.15%、100.01→0.12% 已整合既有測試檔並實跑通過；日期語義定案 aum.as_of=AUM觀察日、effective_fee.as_of=套算日（非生效日，無程式讀取，source_date 維持 null），註解寫入 etf_fee_rules docstring；OCR 單頁實測 85s/峰值225MB、timeout 180 保護、無殘留程序，紀錄入 docs §2.7.10；QA 本地275/275＋CI qa-gate pass；未合併未部署待核准；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 14:02 [導航留痕] type=mklab 任務：A/B2/C 唯讀盤點與執行規劃：A 原始需求還原、009830 holdings 官方來源、00682U 87日缺口；不動 B1、不改正式資料；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 14:05 [導航留痕] type=mklab 任務：A/B2/C 唯讀盤點完成：C 00682U 87日已核實 resolved(PR#106任務D，DB計畫文件落後)；B2 009830 fetch_ctbc JSON管線齊備僅待官方公告、免OCR；A ^TWIIE/^TWIIF Yahoo已404、BFIAMU無收盤欄(3523494c3回補值量級異常)。全程唯讀零修改，B1 12-14觀察排程保持；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 14:48 [導航留痕] type=mklab 任務：A 階段：TWSE MI_INDEX type=IND 官方收盤來源驗證（唯讀探查，不改程式、不改資料）；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 14:53 [導航留痕] type=mklab 任務：A 驗證完成：MI_INDEX type=IND 三端點全通（主要/備援 byte-identical、ALLBUT0999 交叉一致），12-09/10/11 與官方 HTML 逐值吻合，漲跌點數 vs BFIAMU 逐日核對＋串接 10/10 自洽；對應 ^TWIIE=電子工業類指數 2268.16、^TWIIF=金融保險類指數 2987.35(12-11)。已寫 wiki market-data-sources 新節＋repo mklab-stock-sources.html 新列（未 commit）。待核准：chg_20d 歷史來源定案後才接線；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-12 15:56 [導航留痕] type=mklab 任務：PR #122 上線前第二輪唯讀品質審查：A 官方API／B 20D語意／C 21日取得／D 舊資料來源標示／E 異常值／F 全專案回歸；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-12 21:00:39] lint | 0 dir_perm_fixed, 15 file_perm_fixed, 0 group_fixed | 1 missing_fields | 2 large_pages | 1 orphans | 133 stale_pages

- 2026-12-12 22:40 [導航留痕] type=mklab 任務：PR #122 第三輪補強完成（2026-12-12）：備援端點改依解析結果啟動（stat異常/缺表/空表亦備援，單一成功不覆蓋）、meta.source 改逐檔 fresh/stale/missing 五情境、新增 TwseSectorRound3Tests 15 項行為測試（84 全過）；真實 API 直連與備援結果一致；QA Gate 275/275 + CI qa-gate/build-check pass；HEAD 011a4352a，停 Draft/OPEN 待 Ivan 最終授權。main 未變、B1 未觸及。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 00:00 [導航留痕] type=mklab 任務：PR #122 最終補強完成（2026-12-12）：新增 test_r3_16 stale+missing 測試（電子沿用保留 as_of/source、金融 missing 全 null 未誤標 stale）；meta.source 新增 stale+missing 描述分支（原文案未揭露無資料一檔，RED 實證）；Pyright 兩類提示修正（re.search assert 非 None、exclude 改傳 frozenset，CLI 16→13、目標 3 項清除）。85/85+106/106+QA Gate 275/275，CI qa-gate/build-check pass@7ded69b51，停 OPEN/Draft/MERGEABLE 待 Ivan 審查。main 未變、B1 未觸及。；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 00:39 [導航留痕] type=mklab 任務：PR#122已合併(bddd4082); 盤點新QA gate重構diff(2277行)是否可套用/通過；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 00:53 [導航留痕] type=mklab 任務：QA gate重構開PR#123(refactor/qa-gate@bdb0f03d):盤點78項同名/0err/verdict過/275回歸過,CI qa-gate+build pass;待Ivan審查合併；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 00:54 [導航留痕] type=mklab 任務：第二輪qa_gate.py審查: P0 syntax/import-ok分離、apply_recovery安全、harness相容、verdict契約;P1 CSS/DataTable/Schema/HTML-JS;更新PR#123；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 03:53 [導航留痕] type=mklab 任務：PR #123 最後安全補強: _atomic_write mkstemp + import probe audit hook 補強 + PR 整理驗收；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 04:06 [導航留痕] type=mklab 任務：PR #123 第三輪最終安全補強完成(HEAD a355fef71, Draft/OPEN/MERGEABLE): _atomic_write 改 mkstemp 唯一暫存(target.parent,O_EXCL)阻預植 symlink 劫持+例外清理+os.replace; 探針 audit hook 補擋 os.remove/unlink/rename/mkdir/rmdir/chmod/chown/lchmod/link/symlink/truncate/mknod/utime + fork/forkpty/exec/spawn 前綴,註解明示非完整沙箱限制; RED 11 FAIL→GREEN known_errors 308/308, --gate allow_deploy=True, CI qa-gate run 49064587258 success 20/20 693案; 已 merge origin/main 3c89bf108 同步, PR diff 僅3檔, 正式資料零變動, body 數字/SHA 已同步; 待 Ivan 核准合併；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 06:25 [導航留痕] type=mklab 任務：PR #123 mergeable=false 原因確認: main 於 2026-12-13 05:06-05:23Z 前進 4 data commits 後 GitHub 非同步重算 mergeability 視窗短暫 false/null, 現 REST mergeable=true mergeable_state=clean + GraphQL MERGEABLE/CLEAN 連續 4 次輪詢穩定, 無衝突(前進僅 4 data 檔不重疊 PR 3 檔)、無 reviews、無 rulesets、checks 全 SUCCESS; 零修改處理, head 維持 a355fef71, 停 Draft/OPEN 待核准；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 07:27 [導航留痕] type=mklab 任務：Branch 五日清理執行: 遠端 20->18; 刪除 agent-chatgpt-futures-etf-backfill(ba4d81951,內容已在main) + agent-chatgpt-etf-batch1c-p0-20261204(2dbe72d15,NAV/holdings修正已在main); restore-a3a911d(ab66a35ff)改名 backup-2026-07-24 同SHA遷移完成; 保留未整合修復: fix-digest(digest 20261201修正41540.04未進main,main仍41252.01)+etf-meta-manual(integrate/manual欄位未進main dividend_freq=0)+hermes-fees(docs/test未進main)+data-quality(待裁示); Dec8四分支建立日期無法可靠證明>5天保留; OPEN PR 5全正常, main f7540d2fe不變, 本機未提交變更完整；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 07:44 [導航留痕] type=mklab 任務：第四階段完成: 建4歷史backup(12-03 digest-pollution 6cb1153e0/etf-meta-manual 028937d19/pr-integration 7ddccf791, 12-05 etf-fees-ssot fb04675b2) SHA全一致來源保留; Digest污染 TWSE MI_INDEX官方核驗 11-30=41119.55/+4.61 12-01=41540.04/+1.02 12-02=41252.01/-0.69, main兩檔錯值為次日值; 全量60檔盤點 OK16/錯34/None10(守衛後); Draft PR #124 fix/digest-20261130-1201-index(a94970bbe)修2digest+rss, --gate allow_deploy=True, CI queued中; main f7540d2fe未動, 本機未提交變更完整；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 08:54 [導航留痕] type=mklab 任務：Digest歷史32盤點: main 1395456aa(PR124已合併); 60檔TWSE MI_INDEX全核驗 OK18/SHIFT_NEXT16/SHIFT_PREV12/OTHER4(09-22,11-24,11-27,12-11)/None10; Draft PR #125(40826ae2d)修28 shift確認檔+RSS13 item同步, --gate allow_deploy=True, Actions qa-gate+build-check SUCCESS, MERGEABLE待審; OTHER4與None10未處理待裁示; 本機未提交變更完整；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 09:45 [導航留痕] type=mklab 任務：PR125正式合併完成: merge commit c354da675 (一般merge, 核准head 40826ae2d), main=1395456aa->c354da675; 29檔與核准清單一致 tree identical; Actions qa-gate/github-pages/telegram-notify SUCCESS (build-check為PR階段SUCCESS, push main未觸發); Pages線上驗證: digest JSON抽樣6檔(09-16/10-22/11-19/11-26/11-30/12-01)與TWSE官方一致, RSS 13同步item一致; RSS剩餘不符5項=既有未處理(OTHER 11-24/11-27/12-11 + None 12-02/12-10 RSS舊快照值); branching未刪；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 09:51 [導航留痕] type=mklab 任務：4筆OTHER根因調查(唯讀): 基準main c354da675, TWSE今日重查全序列60交易日; 09-22=indices as_of 09-23 NEXT混入+prev bar跳09-22(47718.84)資料洞(git f08e3a5f3快照證據)已確認; 11-24=indices as_of 11-23 PREV(36811.89/+2.16恰11-23官方對), 先前OTHER因11-23無digest檔 已確認; 11-27=原正確(5f2d71e66)被Dec1盤中重生覆寫(9bb1054ff, indices as_of 12-01盤中41593.02) 已確認; 12-11=守衛後殘餘: indices 12-11 10:56台北盤中抓取(68914b00d) bar標籤日期對但值未定稿36746.03, 守衛只比標籤放行, 後續定稿36814.39未回寫digest 已確認; 共通: yfinance抓^TWII無定稿檢查+build_digest覆寫歷史檔+tw-stock/global-market parallel無needs; 無TZ轉換bug; 建議: 資料回補單一PR(4檔+RSS3)+程式加固另案; 未修未開PR；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 09:59 [導航留痕] type=mklab 任務：4筆OTHER回補執行(核准): 基準main c354da675確認, TWSE執行時重查4日官方值比對表列值, 範圍僅4檔market兩欄+RSS3 item description, 程式加固不做, 建立Draft PR停等核准；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 10:07 [導航留痕] type=mklab 任務：PR126 Draft建立: fix/digest-other-backfill head 19b101c32, 4筆OTHER回補(09-22/11-24/11-27/12-11)+RSS3同步, 5檔僅核准欄位, qa_gate本地+Actions qa-gate/build-check全綠, MERGEABLE/Draft停等核准; main仍c354da675未動; 本機未提交檔保留; 程式加固未做另案；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 11:43 [導航留痕] type=mklab 任務：watchdog PR1#129+PR2#130 Draft雙開: 基準main 56b619c76先跑基準(qa_gate passed/watchdog171); PR1 head78d7f756b pages改deployments API取最新success sha(實測glob MATCH main) 176測試+本地qa過+Actions全綠; PR2 head00e553ea7疊PR1: 路徑參數化旗標>env>預設/pgrep移除(fail-closed保留)/watchdog.yml台北18:30工作日check/異常才telegram_notify 181測試+本地qa過; PR2無CI因qa-gate PR trigger僅main base需PR1合併後rebase; Hermes停用job已封存註記維持停用(jobs.json備份bak-20261213); 兩PR皆未合併待核准；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 12:12 [導航留痕] type=mklab 任務：watchdog步驟1-3: PR129已合併(merge40aa6658); PR130 rebase至main單commit ad014844d CI綠181測試通過; 步驟3休市日aware已commit fff444e84(TWSE holidaySchedule官方端點實查2026為主+trade-calendar備援+雙缺漏MONITORING降級,三案例測試齊)本地187 passed+qa_gate過+實連TWSE calendar_unknown=false, 但Actions qa-gate fail僅test_h5(REPO=/root/mklab-stock寫死路徑CI不存在)產品碼無誤; 依停止條件停下回報待核准修test_h5; 步驟4 Telegram e2e與步驟5 Email(僅GH內建失敗通知,watchdog.yml無email步驟)待Ivan確認；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 12:48 [導航留痕] type=mklab 任務：watchdog步驟4-6完成: Ivan確認Telegram測試訊息收到; 步驟5經指示放棄; test_h5修正REPO指向checkout根目錄(commit 5017dc78c)187測試過+CI全綠; PR130已合併 merge commit 305653a9c2(Ready後sha守衛合併); watchdog.yml已在main, 首見排程執行待2026-12-14(一)台北18:30, 未手動dispatch(步驟五放棄); PR描述已補步驟三休市日章節；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 12:52 [導航留痕] type=mklab 任務：MKLAB整體架構草案第二版修訂(唯讀): 五決策納入/308vs69-70統計核對/狀態頁整合/Actions重試規則/Pages 13頁SmokeTest; 以最新main SHA盤點, 不改碼不建檔待審核；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 12:54 [導航留痕] type=mklab 任務：架構草案第二版交付(唯讀): 基準main 305653a9c; QA統計實證: 契約70(67固定+3條件式,required12,ci_qa_verdict v2.2) vs ARCHIVE/README舊值69為整合前文件; 實跑qa_gate掃描78列(65PASS/10WARN含Data動態拆分/3MANUAL); 308全文無宣稱出處標待確認(最近候選test_known_errors靜態check()307次僅供參); 13功能頁=mklab-stock-*.html(+index根頁共14URL); 重試現況daily-update retry-or-report僅1次立即重觸發+telegram_notify內建3次暫時性重試; 狀態頁已是資料庫管理中心唯讀頁無網站健康分區/PWA未具備; 五決策全納入待Ivan審核；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 13:07 [導航留痕] type=mklab 任務：PR103 Schema契約治理Phase2啟動: 確認main/PR105/PR103狀態盤點stocks型別契約缺口, 目標Draft PR不合併；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-13 13:31 [導航留痕] type=mklab 任務：PR103 Phase2完成Draft: PR131(feat/schema-phase2-stocks-types@e33543000,base main 305653a9c) master.schema型別契約(census75欄)+qa_gate _validate_stocks_schema fail-closed+8測試(46 passed), 正式stocks驗證0錯SHA未變, QA掃描ALLOW; CI qa-gate+build-check全綠(本地known_errors逾時為既有慢環境問題CI已證通過); 停Draft待Ivan核准合併, Phase3評估待Phase2合併後；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-13 21:00:53] lint | 0 dir_perm_fixed, 8 file_perm_fixed, 0 group_fixed | 1 missing_fields | 2 large_pages | 1 orphans | 133 stale_pages
## [2026-12-14 04:07:44] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 1 orphans | 133 stale_pages

- 2026-12-14 06:24 [導航留痕] type=general 任務：盤點孤立頁與過期頁處理方案；讀取頁：schema.md, policy.md, index.md

- 2026-12-14 10:47 [導航留痕] type=mklab 任務：Phase B1 GitHub Actions 排程可靠性改善：第一階段唯讀診斷；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-14 12:46 [導航留痕] type=mklab 任務：TWSE MI_INDEX type=00 vs ALLBUT0999 官方端點核實；檢查 official-no-close 登錄語意；Draft PR；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-14 12:50 [導航留痕] type=mklab 任務：TWSE MI_INDEX type=00 vs ALLBUT0999 核實任務；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-14 13:15 [導航留痕] type=mklab 任務：MKLAB 官方資料缺口：VPS 原始來源查核任務；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-14 21:00:54] lint | 2 large_pages | 132 stale_pages

- 2026-12-15 11:53 [導航留痕] type=mklab 任務：MKLAB daily-update 排程提前觸發問題－第二輪獨立診斷；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md

- 2026-12-15 13:10 [導航留痕] type=mklab 任務：MKLAB 排程漏跑監控 P1 唯讀補充取證；讀取頁：schema.md, policy.md, resources/market-data-sources.md, project/mklab-stock/mklab-stock-dev.md
## [2026-12-15 21:00:58] lint | 0 dir_perm_fixed, 10 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-16 21:00:53] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-17 21:00:53] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-18 21:00:54] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-19 21:00:54] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-20 21:00:39] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-21 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-22 21:00:46] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-23 21:00:51] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-24 21:00:47] lint | 0 dir_perm_fixed, 8 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-25 21:00:46] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-26 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-27 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-28 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-29 21:00:46] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-30 21:00:46] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2026-12-31 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
## [2027-01-01 21:00:47] lint | 0 dir_perm_fixed, 6 file_perm_fixed, 0 group_fixed | 2 large_pages | 132 stale_pages
