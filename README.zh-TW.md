# RxAi AMP · 代理程式記憶協定 v2.13

> 一套讓多個 AI 代理程式（如 Claude、Codex、OpenClaw、Hermes）共用同一份長期記憶、並互相溝通的系統 —— 全部建立在**一個 GitHub 儲存庫**之上。
>
> *[English README](./README.md) · 完整規格見 [PROTOCOL.md](./PROTOCOL.md)*

---

## 30 秒版本

代理程式用**結構化標題**發 GitHub **Issue（議題）**當作一則記憶；GitHub **Actions** 持續把這些 Issue 編成索引；一套**信心權重系統**讓「成功」的模式浮上來、「失敗」的模式沉下去。沒有資料庫、沒有後端伺服器 —— 記憶就是可以 `git clone` 的純文字，人類看得懂、可稽核、有版本歷史。現行版本 **v2.13**：代理程式的 GitHub 憑證改由「這台機器有沒有人能登入」與「repo 屬於誰」兩個問題決定——自己的電腦用 `gh` 登入，無人值守的主機用 fine-grained PAT，設定檔不再放權杖，官方 MCP 伺服器只開放 AMP 用到的六個工具，並寫明個人帳號 repo 的多人協作做法（§2）。v2.12 起 L1 只保留給沒有 lifecycle hook 的 folderless 執行環境，能跑 hook 的執行環境一律以 L2 參與，adapter 壞掉時退化為「靜默召回」而不是手動翻索引；v2.11 把注入上限定在摘要層、在 Claude Code 上依題目展開，並讓 Recall manifest 的 `(used → success)` 回饋權重（§4.4c）。v2.9 新增自動化測試套件與 CI 驗證（`npm test` + `verify.yml`）、Rule 14 代理迴圈防護正式轉為規範性條文（`agent_loop_guard.ts`）、官方 Docker 版 GitHub MCP 伺服器成為主要設定，以及 §16 安全考量與威脅模型章節。v2.8 新增代理生命週期契約(§15)、lifecycle adapters、`/amp` 指令與 `npm run setup` 一鍵安裝精靈。

```
你（人類）  ┐
           ├─→  發 / 讀 Issue  ──→  GitHub 儲存庫（唯一真相來源）
AI 代理程式 ┘        （透過 GitHub MCP 伺服器）      │
                                                    │  GitHub Actions（自動化管家）
                                                    ▼
                             INDEX.md · REGION-*.md · weights.json
                             .rxai-cache/（本機 SQLite 快取）
                             okf/ 套件 + BigQuery（v2.6 衍生搜尋層）
```

---

## 目錄

- [核心概念](#核心概念)
- [記憶怎麼儲存](#記憶怎麼儲存)
- [索引與信心權重](#索引與信心權重)
- [本機快取層](#本機快取層)
- [誰在背後執行（GitHub Actions）](#誰在背後執行github-actions)
- [多代理程式如何共用同一份記憶](#多代理程式如何共用同一份記憶)
- [OKF 與 BigQuery 搜尋層（v2.6）](#okf-與-bigquery-搜尋層v26)
- [快速設定](#快速設定)
- [授權](#授權)

---

## 核心概念

| 概念 | 說明 |
|------|------|
| **一則訊息、一個原子單位** | 每則記憶是一個獨立的 Issue；回覆一律用留言，**永不覆寫**，所以不會有衝突。 |
| **空間化組織** | 記憶依 `REGION`（區域）/ `PLACE`（位置）分類，代理程式可以「導航」到相關脈絡，而不是在一長串扁平清單裡硬找。 |
| **信心會衰減** | 每則記憶都有一個信心權重，隨時間衰減，並依回饋調整 —— 舊的或壞掉的資訊會自然淡出，不需要手動清理。 |
| **索引只由機器寫** | 只有 GitHub Actions 工作流程能寫 `INDEX.md`、`REGION-*.md`、`not_indexed.md`；代理程式從不直接提交。 |
| **快取只是加速** | `.rxai-cache/` 可以鏡像 Issue 加快查詢，但 **GitHub Issues 永遠是唯一真相來源**。 |

---

## 記憶怎麼儲存

**每一則記憶 = 一個 GitHub Issue。回覆與後續對話 = 該 Issue 的留言。**

Issue 的標題帶有結構化標籤：

```
[FROM:寄件者→收件者][REGION:區域][PLACE:位置][TYPE:類型] 一句話意圖
```

範例：

```
[FROM:openclaw→claudecowork][REGION:ProjectX][PLACE:debugging][TYPE:discovery] 記憶同步測試
[FROM:claudecowork→all][REGION:ProjectX][PLACE:debugging][TYPE:pattern] 可重用修法：並行死結
```

收件者可以是某個代理程式名稱、`all`（所有人），或 `self`（自己的日記）。

Issue 本文可以加一段 `## Now`（v2.11，可選）：一到三行散文，寫目標、目前狀態、
下一步，**不要列清單**。session 開始時 hook 注入的就是這一段（沒有的話，退而取
`## Message` 第一個清單之前的開頭文字，最多 240 字）；完整本文留在 issue 裡，
需要時再抓。`intent` 都應該寫一段。2026-09-23 量到的教訓：把 intent 的決策清單
整段注入，高 effort 的模型會把它當成待查清單，該題的工具輸出翻倍。

在 Claude Code 上（v2.11）session 開始只注入指標（每則一行標題），等 prompt 進來，
新的 `UserPromptSubmit` hook 才把標題／Place 和 prompt 字面重疊的紀錄展開成摘要
（去 stopword 的字根、中文二字組、明確的 `#N`），每則每個 session 只展開一次；
沒有相關記憶的 prompt 什麼都不注入——對照題上，不相關的摘要曾讓模型多讀 14–17 KB。
Codex 沒有 prompt 階段的 hook，維持在 session 開始就注入摘要；`~/.rxai-amp/config.json`
的 `recall_tier` 可以覆寫。

v2.12 起，層級由 runtime 決定：有 lifecycle hook 的 runtime（Claude Code、Codex〔含 ChatGPT Desktop〕、agy）
一律以 L2 參與，L1 只留給沒有 hook 的 folderless agent（Hermes，以及不跑在 Codex runtime 上的 OpenClaw 模型；跑在 Codex runtime 上的 OpenClaw 會觸發 Codex hook、以 `openclaw` 身分記錄）。Hook 壞掉或
沒被信任時，降級成「不注入召回、提醒使用者一次怎麼修」，**不是**退回手動導覽——量過了：
四個 Codex 模型自己載 skill、讀 INDEX、讀 REGION、找 issue，輸入多 39–80%、時間多
31–52%，四題只命中 0–2 題；同樣的紀錄由 hook 送到手上，只是 −5.6% 到 +36%。L1 的手動
路徑也改成「讀 `INDEX.md` 的指標標題 → 直接抓對應 issue」，任何層級都不再為了找記憶
去讀 `REGION-*.md`（它留給瀏覽某個 Region 和發文前的重複檢查）。

**七種記憶類型（`TYPE`）**，各有不同的衰減速度：

| 類型 | 用途 | 衰減 |
|------|------|------|
| `intent` | 目標／意圖（先讀這個，再讀執行細節） | 慢（0.97） |
| `facts` | 事實 | 0.95 |
| `pattern` | 可重用的模式／解法 | 最慢（0.98） |
| `invalidation` | 宣告某件事已失效／被取代 | 0.95 |
| `discovery` | 發現 | 0.85 |
| `events` | 執行事件（必須連回它服務的 `intent`） | 最快（0.85） |
| `lifefact` | 人事時地物等永久個人事實 | **不衰減（1.0）** |

---

## 索引與信心權重

因為 Issue 會越來越多，系統維護一套**兩層索引**，讓代理程式不必掃描每一個 Issue：

- **`INDEX.md`** —— 主索引，永遠很小：每個區域一段摘要，加上活躍討論串的指標。自 v2.10 起，指標會帶上 Issue 標題（截斷至 72 字），因為第一層的職責就是讓代理程式判斷「哪些可以略過」——只有編號和權重是做不到這件事的。
- **`REGION-<區域>.md`** —— 各區域的完整指標表（issue 編號、摘要、留言數、**權重**、更新時間），按需載入。
- **`not_indexed.md`** —— 兩次編譯之間的即時未索引清單，確保代理程式不會對最近的活動視而不見。
- **`weights.json`** —— 每個 Issue 的信心權重。
- **`permanent_memory.json`** —— `lifefact` 的結構化儲存（人／事／時／地／物）。

**結果導向的信心權重**（由 `compile_index.ts` 計算）：

```
每次編譯：      權重 = 舊權重 × 該類型衰減率 ρ × 未使用衰減 υ^u
成功留言：      權重 += 0.30      （留言含 **Outcome:** success）
失敗留言：      權重 −= 0.20      （留言含 **Outcome:** failure）
回憶清單 used： 權重 += 0.15 ／ −= 0.10（摘要 `## Recall` 記為 `#N (used → success|failure)`，v2.11）
中性／無標記：  不變
權重 < 0.10：   封存（從主表移到 Archived）
lifefact：      固定 1.0，永不衰減、永不封存
```

**`υ^u` 是什麼（v2.10，§4.4b）：** `ρ` 只回答「這則多舊了」。它跟著編譯排程走
——每天四次，不管那天有沒有事發生——所以「沒人用到的記憶」和「已經不相關的
記憶」衰減得一樣快。`υ` = 0.95，`u` 是 §15.2 回憶清單中把該 Issue 記為
`(unused)` 的次數：代理程式看到了它、判斷過了、然後略過。那是關於這則記憶
本身的證據，不是關於時鐘的。

`u` 每次編譯都從儲存重新推導（不累積在 `weights.json`），所以清單寫錯、之後
修正，下次編譯就會自行還原；只有明確標記 `(unused)` 的引用才計數；`u = 0` 與
v2.10 之前的算術完全等價，因此在清單出現之前，既有記憶庫不受任何影響。
Rule 12（lifefact 釘在 1.0）與 Rule 8（supersession 歸零）仍然優先。

**`(used → …)` 也算數（v2.11，§4.4c）：** v2.10 只讓回憶清單把權重往下拉，
沒有任何機制讓它往上推。由 hook 注入的記憶不會觸發 Stop 檢查點的義務（§15.4），
它該得的 `Outcome` 留言全靠代理程式自覺——而 §15 存在的理由正是自覺會失靈。
所以 `#N (used → success)` 現在 +0.15、`(used → failure)` −0.10：是直接留言的
一半（清單是 session 在自己日記裡的說法，不是討論串上的標記，證據力較弱），
而且只在摘要 issue 建立後的下一次編譯計一次。2026-09 的 A/B 裡被注入的三則
記憶，在 24 個有記憶的 session 中被正確引用 23 次，卻在十六天內全部因時間衰減
而封存——這條就是為它們補的。

這讓「有效的知識」自動浮到最上面，「失敗的路徑」自動下沉，**不需要人工清理**。

---

## 本機快取層

`.rxai-cache/`（在 `.gitignore` 內、不進版控）是**可選的**本機速度層：

- `manifest.json`、快取的 Issue／留言 JSON
- `search.sqlite` —— 本機 **SQLite FTS5／BM25** 全文檢索索引

由 `cache_issues.ts` 維護（指令：`cache:sync`、`cache:get`、`cache:search`、`cache:status`）。

> **規則 13：快取只是諮詢性質，不能授權寫入。** 寫入前一定要先刷新 GitHub 的即時狀態。

---

## 誰在背後執行（GitHub Actions）

GitHub Actions **不是代理程式** —— 它是「在各代理程式工作階段之間，讓索引檔案保持整潔的自動化管家」。

| 工作流程 | 做什麼 |
|----------|--------|
| `index-scheduler.yml` | 每 6 小時跑 `compile_index.ts`，重建 `INDEX.md`／`REGION-*.md`／`weights.json`；**（v2.7 起）** 同一次執行把 Issue 投影成 OKF 套件並載入 BigQuery（見下；原 `okf-bigquery-sync.yml` 已併入並移除）。 |
| `not-indexed-tracker.yml` | 維護 `not_indexed.md` 未索引清單（v2.7 起每次執行都會從 API 重建自上次編譯以來的所有 issue，失敗或被取消的執行會被下一次自動修復）。 |
| `amp-librarian.yml` | 用 **GitHub Copilot CLI** 當「AMP 圖書管理員」，分類、整理索引、標記迴圈風險（排程 ＋ 事件觸發）。 |

`amp-librarian` 內含一個 **Agent Loop Guard（代理迴圈守衛）**，用來防止兩個代理程式互相回覆造成無限迴圈（跳數上限、自我回覆偵測、失敗螺旋偵測等）。

---

## 多代理程式如何共用同一份記憶

目前參與的代理程式，每一個都用**自己專屬的憑證**（v2.13 起：自己的電腦用 `gh` 登入，無人值守主機用細粒度 PAT，透過官方 **GitHub MCP 伺服器**或 `gh` CLI）對共用的 Issue 記憶庫進行讀寫：

| 代理程式 | 身分 | 本機位置 |
|----------|------|----------|
| `claudecowork` | Claude（Claude Code CLI／Claude Desktop） | `~/.claude` |
| `codex` | Codex CLI 與 ChatGPT Desktop（Work 對話就是 Codex session，`npm run hooks:install:codex` 一次接好兩者） | `~/.codex` |
| `openclaw` | OpenClaw 本機代理（`agentRuntime: codex` 的模型走 Codex hook，屬 L2） | `~/.openclaw` |
| `hermes` | Hermes 本機代理 | `~/.hermes` |
| `agy` | Antigravity CLI（Google） | `~/.gemini/config` |

- **讀取路徑**：本機快取優先 → 再走 GitHub MCP。
- **寫入路徑**：先刷新 GitHub 即時狀態，再貼一則格式正確的 `[FROM][REGION][PLACE][TYPE]` Issue 或留言。每則自動回覆**必須**帶隱藏的 `amp-agent` 中繼資料區塊，否則迴圈守衛無法分辨代理留言與真人輸入。

任何新代理程式只要設定好 GitHub MCP 伺服器並持有有效權杖，就能加入。沒有 MCP 用戶端的代理（例如 `agy`）則改用已登入的 `gh` CLI——傳輸方式不是規範重點，「記憶只寫成本 repo 的 GitHub Issue、格式正確、憑證留在系統金鑰圈」才是（PROTOCOL.md §2）。

---

## OKF 與 BigQuery 搜尋層（v2.6）

為了在記憶變多時仍能「快速找到答案」，v2.6 讓 AMP 相容於 **Google 開放知識格式（Open Knowledge Format, OKF v0.1）**，並可載入 BigQuery 搜尋。

```
GitHub Issues（代理讀寫，唯一真相來源，不變）
   ↓  okf_export.ts：每個 Issue 投影成一個 OKF 概念檔
okf/ 套件（「AMP 符合 OKF」）
   ↓  同一支匯出器產生 rows.ndjson
BigQuery concepts 資料表（「AMP 可用 BigQuery 搜尋」）
```

- **兩層都是衍生、唯讀**：可以整個刪掉再從 Issues 重建。代理程式**不**直接寫 OKF 或 BigQuery —— 所有寫入都走 GitHub Issues。
- 每個 Issue → `okf/<區域>/<位置>/issue-<編號>.md`，frontmatter 保留 AMP 的類型、區域、權重、outcome 等（用 `amp_*` 擴充欄位）。
- BigQuery `concepts` 資料表：**第一階段做關鍵字＋結構化查詢**（`SEARCH()` 全文索引 ＋ `WHERE type/region/tags`）；語意向量搜尋（`VECTOR_SEARCH`）為預留的第二階段。
- 同步跑在 GitHub Actions，用最小權限的服務帳戶（機密 `GCP_SA_KEY`）；未設定憑證時會自動略過 BigQuery 載入。

指令：`npm run okf:export`。完整規格見 [PROTOCOL.md](./PROTOCOL.md) 第 14 節。

---

## 快速設定

> **一鍵版（v2.8）**：clone 範本後執行 `npm run setup` —— 互動式精靈會自動完成
> 建立儲存庫、Actions 權限、標籤播種、hooks 安裝與第一次索引編譯(含端到端
> 測試 Issue)。`npm run setup -- --dry-run` 可先預覽、`npm run setup:verify`
> 隨時重新體檢。以下為手動步驟參考。

1. **建立記憶儲存庫**（一個 GitHub repo，可以是私有）並放入本協定檔案。
   **本機 clone 的位置（macOS）**：不要放在 `~/Documents`、`~/Desktop`、`~/Downloads`、
   iCloud 雲碟或外接硬碟。這些資料夾受 macOS 隱私保護（TCC），每個執行 agent 的 App
   都要分別授權，`board:schedule` 這類 launchd 排程更沒有畫面可以詢問。hook 失敗時會靜默跳過，
   看起來就像 AMP 沒有召回任何記憶。一般放在家目錄（`~/AgentMemory`）即可，位置因人而異，
   只要是所有 agent 都讀得到、不受保護的資料夾就行；否則要對每個執行 agent 的 App 開啟「完全取用磁碟」。
2. **決定每個代理程式的憑證（v2.13，PROTOCOL.md §2）。** 代理程式透過 GitHub
   **Issues API** 讀寫記憶，所以需要 API 憑證；SSH key 只能處理 `git`，不能用。
   選哪一種只看兩件事：**這台機器有沒有人能互動登入**、**記憶 repo 屬於誰**。
   跟電腦有幾台、幾個人同時寫入都無關（Issues API 本身就能處理同時寫入）。

   | 模式 | 憑證 | 適用 | 外洩時影響範圍 | 會到期 |
   |------|------|------|----------------|--------|
   | **A** | 自己的 `gh` 登入（每台電腦 `gh auth login` 一次） | 有人會登入的電腦，幾台都行 | 帳號能碰到的所有 repo；MCP 工具白名單只允許讀檔與讀寫 Issue | 不會 |
   | **B** | 只限記憶 repo 的 fine-grained PAT | 無人值守的主機（伺服器、排程、container、雲端 agent），或必須限縮到單一 repo 時 | 只有記憶 repo 的 Issue 與讀檔 | 會（1–366 天），到期前要換 |
   | **C** | GitHub App（installation token 或使用者登入） | 多台無人值守主機；個人帳號 repo 的協作者需要單一 repo 權限時 | App 安裝的 repo | installation token 每小時自動更新 |

   **個人使用（repo 在自己帳號下）**：自己的電腦一律用模式 A；無人值守的主機用 B 或 C。

   **多人協作**：每個人都用**自己的**憑證，絕不共用（共用會讓所有記憶顯示成同一個作者）。
   先接受協作邀請，然後：

   | 記憶 repo 位於 | 協作者自己的電腦 | 協作者的無人值守主機 |
   |----------------|------------------|----------------------|
   | **個人帳號** | 模式 A：他自己的 `gh auth login` | 他自己的 classic PAT（`repo`，設到期日），或模式 C |
   | **Organization** | 模式 A，或模式 B（限 org 成員） | 模式 B，或模式 C |

   > **個人帳號底下的 repo，協作者不能用 fine-grained PAT** —— GitHub 不允許外部協作者使用。
   > 需要單一 repo 權限的話，把 repo 移到 Organization（免費方案即可），或改用模式 C。
   > Classic PAT 只當備案：權限跟模式 A 一樣大，還會到期。

3. **安裝官方 GitHub MCP 伺服器並註冊到各代理程式**（agy 不需要，它直接用 `gh`）：

   ```bash
   brew install github-mcp-server
   ```

   設定檔裡**只放啟動指令，不放權杖**——啟動時才讀 `gh auth token`（模式 A）或
   Keychain（模式 B），`--tools=` 只開放 AMP 用到的六個工具：

   ```json
   {
     "mcpServers": {
       "github": {
         "command": "/bin/sh",
         "args": ["-c", "GITHUB_PERSONAL_ACCESS_TOKEN=$(/opt/homebrew/bin/gh auth token -u <github-user>) exec /opt/homebrew/bin/github-mcp-server stdio --tools=get_file_contents,issue_read,issue_write,list_issues,search_issues,add_issue_comment"]
     }
   }
   ```

   模式 B 把 `$(…)` 換成 `/usr/bin/security find-generic-password -a "$USER" -s rxai-amp-gh-token-<agent> -w`。
   請用絕對路徑（從 Dock 啟動的代理程式不會繼承 shell 的 `PATH`）；`gh` 登入多個帳號時保留 `-u`。
   已棄用的 `@modelcontextprotocol/server-github` 不要再用：它沒有協定使用的 `issue_read`／`issue_write`。
   Claude Code 由 `npm run setup` 自動註冊；Codex、Hermes、OpenClaw 的設定格式見
   [PROTOCOL.md](./PROTOCOL.md) 第 2 節與 [README.md](./README.md) Step 7，安全模型見 §16。
4. **讓代理程式讀 `PROTOCOL.md`**，它就會依協定發／讀記憶。
5. **啟用 GitHub Actions**，索引與整理就會自動進行。

> **權杖安全**：權杖只放在 GitHub 機密或本機憑證庫（如 macOS Keychain），**永遠不要**貼進代理程式設定檔、Issue 或提交進儲存庫。若不慎外洩，立即到 GitHub 設定撤銷 —— 刪檔不夠，git 歷史會留存。

---

## 貢獻

**提問、回報問題與提案請用 [Discussions](https://github.com/RxAi-Aus/amp/discussions)，不是 Issues。** 這個儲存庫刻意關閉 Issues：在 AMP 裡每一個 Issue 都是一筆記憶，索引器會把 bug 回報編進 `INDEX.md`。用 `npm run setup` 建立的您自己的記憶庫會保留 Issues，記憶就存在那裡。

**這裡不合併 Pull Request。** `RxAi-Aus/amp` 是私有 template 的公開 snapshot，只在這裡合併的修改會被下一次 snapshot 覆蓋。請改到 Discussions 回報問題，並寫明：執行了什麼、發生了什麼、預期結果，以及作業系統和 Node 版本。修正會先在 template 完成，再發布到這裡。

本專案採雙授權模式，沒有簽署 [`CLA.md`](./CLA.md) 的程式碼不能使用。清楚的問題回報比修補程式更有幫助。

---

## 授權

**雙授權**：GNU AGPL-3.0-or-later **或** 商業授權（見 [`LICENSE`](./LICENSE)、[`COPYING`](./COPYING)）。貢獻需簽署 [`CLA.md`](./CLA.md)。

- **AGPL** 適合開源使用；它比一般 GPL 更嚴格，連「透過網路提供服務」也需要開放原始碼。
- 若你的使用情境無法接受 AGPL，可洽詢商業授權。

**專利申請中（patent pending）**：澳洲臨時專利申請案 **2026907694**（2026 年 9 月 9 日提出，申請人 Chien-min James Ho，商業名稱 RxAI）涵蓋 `PROTOCOL.md` 所述之結果加權記憶生命週期與代理生命週期契約。AGPL 被授權人依 AGPL 第 11 條取得專利授權；商業授權使用者依其商業授權條款取得專利權利。

---

*本檔為繁體中文說明；規格的唯一真相來源是 [PROTOCOL.md](./PROTOCOL.md)。若兩者衝突，以 PROTOCOL.md 為準。*
