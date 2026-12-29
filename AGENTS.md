# AGENTS.md

Kyo 的個人入口站（kyomind.tw）。Astro 建置，部署在 Cloudflare Pages。目錄結構與指令見 README.md。

## 規則

- **push 前必須先問 Kyo**；commit 可以。push 到 `main` 即部署正式環境 `kyomind.tw`（Cloudflare Pages 專案 `profile`）。目前沒有預覽分支，上線前用 `make dev` 在本機確認。
- **留在 `main` 的 commit 會自動部署**：Kyo 的機器每小時同步目前 checkout 的分支，working tree 乾淨且最新 commit 滿 45 分鐘就會 push。尚未獲准上線的修改，commit 到沒有 upstream 的本機分支。
- **每次 commit 前 `make ready` 必須通過**。
- **改任何視覺前先讀 `DESIGN.md`**。
- **安全 header（含 CSP）只放在 `public/_headers`**。新增外部資源（script、圖片、analytics、字型）時要更新它，否則會被擋。
- **舊站檔案（#10）**：根目錄的 `index.html` 和 `assets/` 保留至 Kyo 確認清理。
- **文案需同步**：首頁、專案與關於頁文案在 `src/content/index.ts`，404 文案在 `src/pages/404.astro`。修改簡介或標語時，須同步成對欄位（`bio` ↔ `description`、`tagline` ↔ `title`；版型會自動帶入 `og:*` 與 `twitter:*`），中英兩版都要同步。

## Agent skills

### Issue tracker

Issues live in GitHub Issues (`kyomind/profile`), managed via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`, created lazily. See `docs/agents/domain.md`.
