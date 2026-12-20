# telegram-group-directory — reference adaptation

Source: https://github.com/AZeC4/TelegramGroup (user link truncated as `AZeC4/Telegram`, which 404s; repo resolved via search), commit 992e5ce (8 Dec 2026), no license. Vetted text-only 14 Dec 2026; upstream content NOT copied wholesale, nothing installed or run. Clone hit the system execution-risk check, so this is a summary adaptation only.

## What it is
Chinese-language curated directory of 10,000+ Telegram groups, channels, and bots. Single README.md (~140 KB, 2,272 lines, ~1,830 t.me links), no code. Categories: search/index bots, Telegram tutorials & privacy settings, tool bots (group/channel management, giveaway, join verification, anti-spam/welcome, downloaders, translation, AI bots, RSS/stickers/image hosting), promotion/ad slots, exchanges & crypto/finance navigation, VPN/proxy ("airport") services, official Telegram resources + appeal templates, Chinese communities (programming, Apple, Android, networking/VPS/NAS, regional, podcasts), channels (software, news, VPN, VPS), and a bot index.

## How to use it (discovery only)
- Treat it as a lead list, never as verified endorsement. Every bot/group/channel must be checked live before joining or recommending: still exists, actually does what the entry claims, admin/owner identifiable, no impersonation of official Telegram.
- Strip referral/start parameters from t.me links before use or sharing (many search-bot links embed `?start=` referral codes and ad-discount codes; the directory monetizes clicks).
- Prefer official resources first (telegram.org, official bots, in-app support) over third-party "customer service" or appeal-helper bots — impersonation/scam risk.
- Useful patterns: search bots to find niche communities, join-verification + anti-spam bots for group moderation, RSS-to-Telegram bridges, translation bots, privacy-settings checklist for new accounts.
- Entries go stale fast (dead bots are struck through in-place); re-verify at use time, don't bulk-join.

## Guardrails — do NOT follow upstream as-is
- Account-selling listings (overseas Apple ID / Google / Telegram / X accounts) and SMS-activation ("接码") platforms for bypassing phone verification: skip — ToS violation and account-security risk. Never buy accounts or use virtual numbers for registrations.
- "Free usable API key / API hash" section: shared Telegram API credentials are someone else's credentials — never use, store, or redistribute them. Apply for own API ID/hash at my.telegram.org if ever needed.
- Wallet / virtual-credit-card / payment bots and exchange referral navigation: money-touching, outside free-only; never connect wallet, deposit, or enter card details via a Telegram bot found in a directory.
- Channel-mirroring / mass-messaging ("群发") / follower-growth ("涨粉") tools: spam tooling — skip; also risks the user's Telegram account.
- Restricted/NSFW group access tutorials ("开车群"): skip.
- VPN/proxy "airport" recommendations are paid third-party services with affiliate incentives; only consider with explicit user decision, never install profiles/configs from directory links blindly.
- Download bots (multi-platform media/book downloaders): copyright risk for channel content/monetization; original/licensed material only.
- ID/account-lookup bots: privacy-sensitive; only ever look up the user's own accounts, never dox third parties.
- No license on the repo: read and adapt ideas, do not republish the list.
