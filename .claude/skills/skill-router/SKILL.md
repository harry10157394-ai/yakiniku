---
name: skill-router
description: 動手前先找技能（skill-first）。每一次接到工作、每一個要動手的步驟之前使用：先想這件事有沒有已安裝的技能能幫忙，有就載入一起用；沒有合適的，用 find-skills 到 skills.sh 搜尋，經 skill-inspector 審查後安裝並當場使用。Use at the start of every task and before each new kind of operation in Harry's repositories (小滿雅舍、麻古、cf-ai-hub、燒肉LIKE) — before writing code, copy, documents, media, or answering a how-to question.
---

# 動手前先找技能（skill-first）

老闆的要求（2026-12-03）：「每次操作時，先思考這項操作有沒有需要其他 skill 輔助，找出它，並同步使用。」

這不是只在開頭想一次。工作做到一半換了性質（例如寫完程式要寫給客人的 LINE 文案、要做 Excel、要畫圖表），就再跑一次這個流程。

## 流程

### 1. 先拆：這件事是哪幾種工作

一句話列出來，例如「改點餐畫面＋寫按鈕文字＋測試」＝ 前端改版、中文文案、功能改動驗證。

### 2. 對已安裝的技能

看系統列出的可用技能（Skill 工具的清單）。常用對照（不是全部，清單上有更貼切的就用那個）：

| 工作 | 技能 |
|---|---|
| 新增／修改功能、老闆回報問題 | `ripple-check`（一定要） |
| 版面、流程調整 | `layout-proposals`（先給三個預覽）；檢查用 `impeccable`、`web-design-guidelines` |
| 介面文字、給客人的訊息、官網、公告、給老闆的說明 | `zh-tw-humanizer` |
| 找程式碼、看架構 | `graphify` |
| 部署、上線前檢查 | `store-deploy`、`store-change-check` |
| Cloudflare Worker、Durable Object、wrangler | `cloudflare:workers-best-practices`、`cloudflare:durable-objects`、`cloudflare:wrangler` |
| 行銷文案、社群貼文 | `store-marketing-copy`、`social-media-skills:*`（caption-writer、threads-post…） |
| 影片、動畫 | `hyperframes`（優先）、`motion-design`、`gsap-*` |
| Excel、Word、PDF、簡報 | `anthropic-skills:xlsx`、`docx`、`pdf`、`pptx` |
| 圖表、儀表板 | `dataviz`、`executive-dashboard-generator` |
| 文件給別人看 | `anthropic-skills:docs`、`artifact-design` |
| 叫貨、庫存 | `inventory-reorder-planner` |
| 讀外部平台內容（小紅書、YouTube 字幕…） | `agent-reach` |
| 安全檢查、程式審查 | `security-review`、`code-review` |
| 要裝新技能 | `skill-inspector`（一定要先審） |

對到的就用 Skill 工具載入，照它的做法做；好幾個都對到就一起用。

### 3. 沒有合適的才去找

```bash
cd /tmp && DISABLE_TELEMETRY=1 NODE_USE_ENV_PROXY=1 npx -y skills@1.10.0 find "<英文關鍵字>"
```

- 雲端環境要 `NODE_USE_ENV_PROXY=1` 才連得到 skills.sh（「門市系統」環境已允許 skills.sh）。CLI 出錯時直接打 `curl -s "https://skills.sh/api/search?q=<關鍵字>&limit=10"`。
- 關鍵字只放一般英文詞（例如 `line messaging api`、`invoice pdf`），**不放店名、老闆姓名、顧客資料、網址、金鑰**。
- 一件工作最多搜兩次；小事（改一個字、回答一個事實問題）不用搜。
- 挑選順序：官方來源（anthropics/skills、vercel-labs、cloudflare、廠商自己的 repo）＞安裝數多的＞其他。安裝數個位數的要更小心。

### 4. 裝之前一定審

1. 用 `curl -s https://raw.githubusercontent.com/<owner>/<repo>/<branch>/<路徑>/SKILL.md` 讀全文（下載的東西放在 scratchpad 自己的新資料夾，不執行裡面的程式）。
2. 用 `skill-inspector` 技能審（`skillspector` 已裝；維持 `--no-llm`）。
3. 看授權：MIT、Apache-2.0 可以；商用要授權的（像 Remotion）先問老闆。

### 5. 能不能自己裝

| 情況 | 做法 |
|---|---|
| 審查 APPROVE、只有說明文字（沒有可執行檔、不連外、不要金鑰、不加 hook 或權限）、來源可信 | 直接裝到要用的 repo 的 `.claude/skills/<名字>/`，同一件工作就用 |
| 有程式、會連外、要金鑰或帳號、要掛 hook、要改權限或網路設定、CAUTION | 先問老闆，說明它會做什麼 |
| REJECT | 不裝，跟老闆說為什麼 |

裝法：在該 repo 目錄下 `NODE_USE_ENV_PROXY=1 DISABLE_TELEMETRY=1 npx -y skills@1.10.0 add <owner/repo@skill> -a claude-code -y --copy`（一定要 `--copy`，連結到主目錄的檔案換一台雲端機器就不見），或把審過的資料夾原樣複製進去。裝好後在 commit 訊息寫來源與授權。剛裝的技能這一輪可能還不在 Skill 清單裡，就直接讀它的 SKILL.md 照著做。

### 6. 規則衝突時

repo 的 CLAUDE.md、工作記憶裡老闆的決定 ＞ 技能的說明。例如：設計技能不開 hooks、live 模式；影片技能不執行上傳發布；版面一律先給三個預覽。

### 7. 回報

回覆老闆時用一行講用了哪些技能（例如「這次用了：ripple-check、zh-tw-humanizer」）；有新裝的另外講來源、授權、審查結果。沒有用到任何技能也不用硬湊。
