---
saved-at: 2026-12-04T19:07:27Z
saved-at-sha: d07d708
saved-at-branch: claude/practical-archimedes-358xyo
saved-from-cwd: /home/user/whsites
---

Paused at a clean point. There is no unfinished task. Bug, security and design-review fixes are all merged to `main` (Lataruz/whsites#1 and Lataruz/whsites#2) and live on GitHub Pages; the user confirmed it looks good. Next, ask the user what they want to work on.

- **Where things are:** `index.html` holds the markup and CSS, `app.js` the site data and rendering, `fonts/` the self-hosted fonts, and `scripts/update-prices.mjs` plus `.github/workflows/update-prices.yml` the daily price refresh. The price job commits `prices.json` and `app.js` (it rewrites the built-in fallback prices between `/*FALLBACK_START*/` and `/*FALLBACK_END*/`), so expect daily bot commits on `main`.
- **Keep these decisions:**
  - Keep the strict Content-Security-Policy. Add no inline scripts, CDNs or external fonts.
  - Keep the Actions pinned to commit SHAs.
  - Site value headlines count only reliable prices; thin-market prices are shown as "+ X on thin prices" and are excluded from value sorting.
  - Glare Crust cargo is 4,080,000 m³ (confirmed by the user).
- **Git:** start new work from the latest `main`. Force-push is blocked in this environment, so sync a branch with `main` by merging instead of resetting. Commit or push only when asked. The user has asked for PRs to be opened and merged on request, using `gh api` REST (the GitHub MCP tools may be unavailable).
- **Testing:** check UI changes in headless Chromium at 1440, 768 and 375px, both served over HTTP and opened from `file://`; the live site is not reachable from the cloud sandbox.
- **Optional follow-ups the user hasn't asked for:** a light theme, and comparing prices across hubs. Raise these only if relevant.
- **Background:** the user's GitHub account was briefly suspended on 2026-11-09 (cause unknown, since reinstated). Nothing in this repo was identified as the cause. Don't bring it up unless asked.
