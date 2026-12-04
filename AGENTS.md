# AGENTS.md

Kyo 的個人入口站（kyomind.tw）。Astro 建置，部署在 Cloudflare Pages。目錄結構與指令見 README.md。

## 規則

- **push 前必須先問 Kyo**；commit 可以。push 到 `main` 即部署正式環境 `kyomind.tw`（Cloudflare Pages 專案 `profile`）；`redesign` 是預覽站。
- **每次 commit 前 `make ready` 必須通過**。
- **改任何視覺前先讀 `DESIGN.md`**。
- **安全 header（含 CSP）只放在 `public/_headers`**。新增外部資源（script、圖片、analytics、字型）時要更新它，否則會被擋。
- **舊站遺留與退路保留到 #10（切換滿 2 週後關閉舊站）**：不要修改或刪除 `CNAME` 與根目錄的 `index.html`、`assets/`，也不要刪除 `legacy` 分支；GitHub Pages 目前服務凍結的 `legacy` 分支作為退路。
- **文案需同步**：所有文案集中在 `src/content/index.ts`。修改簡介或標語時，須同步成對欄位（`bio` ↔ `description`、`tagline` ↔ `title`；版型會自動帶入 `og:*` 與 `twitter:*`），中英兩版都要同步。

## Agent skills

### Issue tracker

Issues live in GitHub Issues (`kyomind/profile`), managed via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`, created lazily. See `docs/agents/domain.md`.
