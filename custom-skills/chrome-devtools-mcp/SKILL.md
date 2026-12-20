---
name: chrome-devtools-mcp
description: Use when you need to control and inspect a live Chrome browser from an agent — network requests, console, screenshots, cookies/sessions, performance traces — via the official Chrome DevTools MCP server or its CLI.
---

# Chrome DevTools MCP (ChromeDevTools)

https://github.com/ChromeDevTools/chrome-devtools-mcp — Chrome DevTools for coding agents. Apache-2.0, created Sep 2025, 60,937 stars, 5,032 forks, 1,760 commits, 67 releases, actively maintained. Local clone: `~/workspace/bug-bounty-reports/chrome-devtools-mcp/` (20 MB, cloned 6 Dec 2026).

## What it is

An MCP server (and a CLI) that lets a coding agent — Antigravity, Claude, Cursor, Copilot, Gemini CLI — control and inspect a live Chrome browser, using Puppeteer under the hood. Both give access to the full power of Chrome DevTools for automation, debugging, and performance analysis.

## Key features

- **Performance insights**: record DevTools traces and extract actionable performance insights. May send trace URLs to the Google CrUX API to fetch real-user experience data — disable with `--no-performance-crux`.
- **Advanced browser debugging**: analyze network requests, take screenshots, check browser console messages (with source-mapped stack traces).
- **Reliable automation**: Puppeteer automates actions in Chrome and automatically waits for action results.

## Setup

Requirements: Node.js LTS, current Chrome stable or newer, npm. Officially supports Google Chrome and Chrome for Testing only; other Chromium browsers may work but are not guaranteed.

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

The MCP server starts the browser automatically once a tool that needs a running browser is used. CLI alternative:

```bash
npm i chrome-devtools-mcp@latest -g
chrome-devtools navigate_page 1 --url "https://developers.chrome.com"
chrome-devtools take_screenshot 1 --filePath screenshot.png
chrome-devtools stop
```

## Bundled skills (in `skills/`)

| Skill | Use it to |
|---|---|
| `chrome-devtools` | Debug and automate pages with the MCP tools. |
| `chrome-devtools-cli` | Run the CLI and write shell scripts with it. |
| `a11y-debugging` | Audit and fix accessibility issues. |
| `cookie-debugging` | Debug cookies, sessions, and authentication. |
| `debug-optimize-lcp` | Debug and improve Largest Contentful Paint. |
| `memory-leak-debugging` | Find and fix memory leaks. |
| `inspect-in-devtools` | Inspect pages in DevTools. |
| `troubleshooting` | Fix connection problems between MCP and Chrome. |

Install as a plugin (Claude Code: `/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, then `/plugin install chrome-devtools-mcp@chrome-devtools-plugins`; Codex, Copilot/VS Code, Gemini CLI have their own commands — see the README) or manually copy skill folders from the npm package into the agent's skills directory. **Keep skills up to date with the server version** — outdated skills can tell an agent to use tools or parameters that changed.

## Configuration notes

- `--slim` exposes a reduced tool set for basic browser tasks. Full parameter list (e.g. `--headless`, `--isolated`) in `docs/configuration.md`; full tool list in `docs/tool-reference.md`.
- Advanced: concurrent sessions, persistent user data directories, custom `--executablePath`, Chrome Built-in AI APIs, connecting to a running Chrome instance, debugging on Android (`docs/advanced-usage.md`, `docs/debugging-android.md`).

## Privacy and safety notes

- **Usage statistics are collected by Google by default** (tool invocation success rates, latency, environment info). Opt out with `--no-usage-statistics` or the `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` / `CI` environment variables. Opting out of Chrome's own metrics does not opt you out of this tool, and vice versa.
- The server periodically checks the npm registry for updates — disable with `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS`.
- **Disclaimer**: the tool exposes the browser instance's content to MCP clients, allowing them to inspect, debug, and modify any data in the browser or DevTools. Avoid sharing sensitive or personal information you don't want MCP clients to see.

## How this fits bounty work

Browser-side testing of web targets: inspect network requests and responses directly, watch console errors, capture screenshots as evidence, and debug cookies/sessions/authentication with the `cookie-debugging` skill (pairs with `auth-flow-testing`). It is tooling for testing, not a bounty program — scope and authorization rules still apply to everything done through it.

## Red-flag check (6 Dec 2026)

CLEAN: official Google/ChromeDevTools project, 120 TypeScript source files, no webhooks, no Discord/Telegram callbacks, no exfiltration. The only outbound calls are the documented ones: npm registry update checks and the CrUX API for performance data, both disableable.
