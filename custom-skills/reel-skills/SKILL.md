---
name: reel-skills
description: 66 code-drawn vertical video styles (satyaxbt/reel-skills, MIT) — storyboard, art direction, local Node/Chrome/ffmpeg render, no AI video generation, no API key, no npm packages. Use for short explainer/reel videos rendered locally from code.
---

# reel-skills

Source vetted 2026-12-13 (user approved manual vetting): sparse clone at
`~/workspace/bug-bounty-reports/reel-skills/` (media showcase excluded).
MIT, Node >=22, zero npm dependencies, no API key, no paid service.
Network: localhost only (serve.mjs binds 127.0.0.1, chrome.mjs talks to local
Chrome DevTools). Child processes: local Chrome/Edge + ffmpeg only.
`scripts/install.mjs` only copies pack files to a target folder — do not run
it; read pack files directly from the clone instead.

## What it is

66 style packs in 7 families (data-and-charts, paper-and-print,
flat-and-sticker, game-and-retro, 3d-and-cinematic, ui-type-abstract,
pixel-dot-ascii). Each pack: `styles/<family>/<id>/SKILL.md` (art direction),
`story.js` (code that draws it), `pack.json`, storyboard. One reference story
(rocket to orbit, 6 scenes, 24s) told in every style. Core skills in `core/`:
house-rules, qa-gate, failure-log, word-highlight-caption, host-corner.
Style chooser: `router/choose-style/SKILL.md`.

## Workflow for a new video

1. If user has not chosen a look, read `router/choose-style/SKILL.md`, ask a
   few questions, offer 3 candidate styles.
2. Read chosen pack's `SKILL.md` + `core/house-rules/SKILL.md` +
   `core/qa-gate/SKILL.md` in the clone.
3. Copy `template/` (brief.js, story.js, index.html) to a work folder, write
   the sentences in brief.js, draw scenes in story.js. Guide:
   `docs/make-a-video.md`, reference `docs/reference.md`.
4. Render locally with the clone's renderer (Node + Chrome + ffmpeg):
   `scripts/render-video.mjs`; QA with `scripts/qa-video.mjs`.
   Preview/compare styles: `npm run play` (localhost:4173).
5. Sound is code-generated SFX, no voiceover. Captions per word via
   `kit/word-captions.js`.

## Notes

- This is code-drawn animation, NOT AI video generation — usable even where
  video generation is region-blocked.
- Honesty labels in repo: showcase / shipped (3 packs) / inferred (4 packs);
  one collage study uses AI cutouts, disclosed. See `docs/audit.md`,
  `docs/provenance.md`.
- Do not run install.mjs or copy packs into other skill folders without need;
  the clone is the source of truth. Update by re-cloning sparse.
