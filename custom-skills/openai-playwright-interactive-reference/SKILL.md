---
name: openai-playwright-interactive-reference
description: Persistent Playwright browser/Electron UI debugging methodology adapted from openai/skills playwright-interactive (reference only). Use for iterative local web/Electron QA: QA inventory, persistent session handles, functional + visual QA, viewport-fit checks, CSS-normalized screenshots.
---

# Playwright Interactive (reference)

Source: github.com/openai/skills skills/.curated/playwright-interactive, commit 49f948f, vetted 14 Dec 2026. Original folder: SKILL.md + LICENSE/NOTICE + agents/openai.yaml + 2 icon assets, no scripts. This is an adapted summary, not a copy.

## Safety adaptation (overrides upstream)
- Upstream tells Codex users to run with sandbox disabled (danger-full-access) and enable js_repl in ~/.codex/config.toml. DO NOT follow that here: never disable sandboxing or edit agent config for this workflow. Use the browser tools / Playwright already available in this environment, scoped to the user's own local apps or explicitly authorized targets.
- Never point interactive browser automation at bug-bounty targets outside program rules; manual-only guardrails still apply.
- npm install playwright / electron only inside a project workspace the user asked to debug, never globally, and only when needed.

## Methodology worth keeping
1. QA inventory first: build from (a) user requirements, (b) implemented user-visible features, (c) claims you will make in the final report. Every item maps to at least one check. Note control, state changes, functional check, visual-check state, expected evidence. Add 2+ exploratory/off-happy-path scenarios.
2. Persistent session: keep one browser/context/page handle alive across iterations (var bindings in a REPL, or a long-lived session); reload for renderer-only changes, relaunch for main-process/startup changes. Reset only as recovery.
3. Session modes: explicit viewport by default (deterministic screenshots/breakpoints); native-window (viewport null) as a separate final pass for window-size/DPI bugs; Electron always native. Switching modes = new context.
4. Functional QA with real input (keyboard/mouse/touch via Playwright APIs), end-to-end critical flow, visible result not just internal state, full cycle for toggles, then 30-90s exploratory pass. page.evaluate may inspect/stage but is not signoff input.
5. Visual QA separate pass on the same inventory: initial viewport before scrolling, post-interaction states, in-transition state if motion matters, densest realistic state, minimum supported viewport. Presence != perceptible: weak contrast/occlusion/clipping = visual failure. Screenshot evidence beats numeric metrics when they disagree.
6. Viewport-fit checks: verify intended initial view (above-the-fold or full app shell) with screenshots + region bounds (getBoundingClientRect), not just document scroll metrics; fixed shells can clip internally while document metrics look clean.
7. Screenshots for model interpretation: normalize to CSS pixels (scale css, JPEG q85) so returned coordinates click correctly; native-window/Electron may return device pixels, resize via canvas (web) or capturePage+nativeImage (Electron). Raw captures only for DPI/pixel-fidelity debugging.
8. Dev server in a persistent TTY; verify port responds before goto; prefer 127.0.0.1 over localhost.
9. Cleanup explicitly at the end (close app/contexts/browser); exiting the agent does not clean up Electron.
10. Signoff: functional + visual + viewport-fit each pass independently; state coverage and exclusions; brief negative confirmation of defect classes checked and not found.
