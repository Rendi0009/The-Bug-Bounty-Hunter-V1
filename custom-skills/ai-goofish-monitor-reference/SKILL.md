# ai-goofish-monitor — reference adaptation

Source: https://github.com/Usagi-org/ai-goofish-monitor (user link truncated as `ai-g`; repo resolved via search), commit 7b9f9e5 (13 Dec 2026), MIT. Vetted text-only 14 Dec 2026; upstream code NOT copied, installed, or run. Clone hit the system execution-risk check, so this is a summary adaptation only.

## What it is
Self-hosted monitor for Xianyu/Goofish (Alibaba second-hand marketplace): Playwright scheduled searches per watch task (keyword, price range, region, posting-time, free-shipping filters), a vision-capable OpenAI-compatible model judges each new listing's text+photos against user criteria, matches pushed via ntfy/Bark/Telegram/WeChat Work/webhook. Web UI for tasks/accounts/prompts/logs/results, SQLite storage, cron scheduling, Docker deployment.

## Methodology worth adapting (marketplace/listing watch in general)
- Watch task = explicit criteria first (keyword + price band + recency + region), AI judging second; cheap deterministic filters before any model call.
- Natural-language requirement → generated analysis criteria, reviewed before the task runs.
- Dedup by listing id + price-history table; notify only on new match or price change, never re-notify unchanged listings.
- Notification channels are pluggable; keep the alert payload small (title, price, link, one-line reason).
- Results/logs in one embedded DB (SQLite) beats scanning flat files.

## Guardrails — do NOT follow upstream as-is
- Login relies on exporting Xianyu session cookies via a third-party Chrome extension and pasting login-state JSON into the app. Session cookies are credentials: never export/paste them into third-party tools, never store them in workspace files, never share them. This alone makes the upstream flow reference-only for us.
- Account rotation + proxy pool rotation to get around risk controls = anti-bot evasion. Skip; also conflicts with manual-only/no-IP-rotation bounty guardrails if ever pointed elsewhere.
- Web UI default login is admin/admin123 — if ever self-hosted (only on explicit user instruction), change it before first run and bind to localhost only.
- AI judging needs a paid OpenAI-compatible vision API key (OPENAI_API_KEY/BASE_URL/MODEL_NAME) — outside free-only; reference-only unless user explicitly approves cost.
- Scraping a marketplace likely violates its ToS and risks the account; the project's own disclaimer says learning/research only. Adapt the pattern to sources that allow it (official APIs, RSS, user-owned data) instead.
- Announced cloud platform (forced private chat with sellers, one-click ordering, commercial API) is a paid third-party service touching the user's marketplace account — do not sign up or connect accounts without explicit user decision.

## Relevance for Cartiman
Pattern fits price/listing watches (e.g. second-hand gear) if rebuilt on allowed sources with free notifications; the Xianyu-specific cookie/proxy machinery does not transfer.
