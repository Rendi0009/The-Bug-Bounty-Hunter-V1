---
name: openai-screenshot-reference
description: "Screenshot capture methodology adapted from openai/skills curated screenshot: tool-specific capture first, OS-level capture for desktop/full-screen/region, save-location rules, temp captures for agent inspection, multi-display handling."
---

# Screenshot Capture (adapted reference)

Source: `github.com/openai/skills` `skills/.curated/screenshot`, commit 49f948f,
Apache-2.0 (LICENSE.txt kept alongside). Vetted text-only 14 Dec 2026; upstream
scripts were read, not copied or run. This is a methodology summary adapted to
this environment (Linux VM, no desktop session; browser screenshots come from
the browser tools).

## When to use

- User explicitly asks for a desktop/system screenshot (full screen, specific
  app/window, or a pixel region).
- A tool-specific capture cannot get what is needed.

## Tool priority

1. Prefer tool-specific capture when available (browser/Playwright for web and
   Electron, design-tool MCP/skill for design files).
2. OS-level capture only for whole-desktop, native apps without a better
   integrated tool, or when explicitly asked.

## Save-location rules

1. User specifies a path → save there.
2. User asks for "a screenshot" with no path → OS default screenshot location
   (here: `~/workspace/your_files/` when delivering to the user).
3. Agent's own visual inspection → temp directory, never the user's folders;
   delete temp captures after use, especially if they may contain sensitive
   content (QR codes, tokens, private screens).

## Capture modes (upstream helper semantics)

- Full screen: macOS saves one file per display; Linux/Windows use the virtual
  desktop (all monitors in one image) — use a region to isolate one display.
- App/window by name or title, list window ids first (macOS only upstream).
- Pixel region `x,y,w,h`; focused/active window; specific window id.
- Multiple matches → multiple files with `-w<windowId>` / `-d<display>`
  suffixes; view each printed path sequentially, manipulate only if needed or
  requested.

## Platform notes (upstream, for reference)

- macOS: Screen Recording permission preflight once before window/app capture;
  combine preflight + capture in one command to avoid repeated prompts.
- Linux: helper picks first available of `scrot`, `gnome-screenshot`,
  ImageMagick `import`; region capture needs `scrot` or `import`; app/window
  name matching is macOS-only, use active-window or window id on Linux.
- Windows: PowerShell helper with equivalent modes. Upstream suggests
  `-ExecutionPolicy Bypass` — do not apply bypass flags blindly; only with the
  user's explicit approval on their own machine.

## Guardrails here

- Screenshots can capture secrets, OTPs, QR pairing codes, and private data:
  never print/share a capture beyond the task that requested it; redact before
  any external send; move the cursor off QR codes before decoding attempts.
- Do not install screenshot tooling or request OS screen-recording permissions
  without the user's explicit go-ahead.
- For bounty evidence, pair with evidence-hygiene skills: capture the proof,
  redact tokens/PII, stop at first proof.
