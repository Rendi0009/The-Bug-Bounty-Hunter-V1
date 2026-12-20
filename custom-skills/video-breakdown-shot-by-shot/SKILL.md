---
name: video-breakdown-shot-by-shot
description: Reverse-engineer a reference video shot by shot before remaking it: split into shots and audio stems, gather hard evidence (frame cadence, sensor noise, AIGC tags, physics), decide live vs AI vs code from evidence not looks, and plan the remake in batches sized to the target model's real limits. Layered VIDEO.md reading keeps token cost low. Adapted from rea-video (JuneYaooo/rea-video) methodology — manual discipline, no CLI install required to use the method.
---

# Video Breakdown, Shot by Shot

> **Provenance:** adapted from rea-video (`JuneYaooo/rea-video`, Apache 2.0) —
> its Split → Evidence → Decide → Plan-remake pipeline, the layered
> VIDEO.md format, and its live/AI/code discrimination signals.
> This is a manual method for the user's creator work (study a reference
> video, then remake it in their own style). It does NOT require installing
> the rea-video CLI, registering any API key, or running any breakdown.
> If the CLI is ever used, that needs the user's explicit approval per
> case — a breakdown can upload video to a vision API and remake-run
> costs money.

## 1. The pipeline

```
SPLIT → GATHER EVIDENCE → DECIDE → PLAN REMAKE
```

### Split
- Cut the video into shots (a shot = one continuous camera take).
- Split audio into voice / music / effects stems. Note BPM, key, and
  where cuts land relative to the beat.
- Log per shot: start/end time, duration, and a keyframe (first, middle,
  last).

### Gather evidence (per shot)
For each shot, collect — do not judge yet:
- **Frame cadence:** duplicate-frame pattern. A 24fps generative model
  transcoded to 30fps leaves ~20% repeated frames. A phone shooting
  30fps natively has almost none.
- **Sensor noise:** real camera footage has sensor noise; its absence
  pushes toward AI — BUT platform re-encoding (e.g. WeChat/Tencent
  transcode, markers `Tencent CAPD MTS` / `Wxmm_` / `vid:v…`) destroys
  noise evidence, so "no noise" stops being evidence after transcode.
- **AIGC tags in metadata:** a present tag is hard evidence for AI.
  An ABSENT tag proves nothing — platforms routinely strip metadata.
- **Flat-plane movement:** whole-image push/pull/pan with no parallax
  suggests a still image being moved (Ken Burns) or a code render.
- **Hands, text, physics:** deformed hands, inconsistent objects
  across frames, impossible physics, garbled on-screen text.
- **Audio:** singing vs speaking (sustained pitch on the dry vocal),
  music source (AI song vs library track — usually unknowable from
  signal alone; mark "to confirm" and give a confirmation method,
  e.g. the platform's music tag or song recognition).

### Decide — hard evidence beats "looks like"
- Rank evidence: AIGC tags + frame cadence + measured noise > visual
  impression. A cartoon 3D style can be AI video OR a Blender render —
  look at deformation, flicker, and geometric stability, not the style.
- Conflicts get flagged for visual check by a human/agent that can
  actually see the frames. **If nobody has seen the frames, the verdict
  is "live vs AI — awaiting visual confirmation", never a guess.**
- If you cannot see images, do NOT overturn a tool's production-method
  call on pixel statistics alone (proven to make results worse).
- Write the verdict per shot with a probability and a runner-up, e.g.
  "live-action 70% / AI 30%". Never invent certainty: "live or AI —
  to confirm (leaning AI 70%)" beats a fabricated definite answer.

### Honest limits (from rea-video's own eval)
- Tools-only accuracy collapses on unseen content: ~46% on e-commerce
  videos, ~15% on film clips (tools cannot detect the "film clip"
  class at all — only eyes can), ~51–75% on night talking-heads.
- SFX detection from signal alone is near-random (precision ~0.2) —
  treat signal-detected SFX as low-confidence candidates only.
- Music source (AI-generated vs library) is usually unknowable from
  signal; write "leaning library, to confirm".
- The fix is always the same: **agent/human visual review of the
  keyframes**, which lifts accuracy to ~97–100% on the same sets.

## 2. Layered reading (VIDEO.md format)

Read only the layer the question needs — same idea as a skill router:

1. **Card** (a few hundred tokens): what the video is about, how it
   was made, how certain.
2. **Overview + map** (~1–2k tokens): conclusions, narrative line,
   remake summary, open questions. The map lists one file per line:
   `path | approx tokens | what is inside · when to read it`.
3. **Timeline** (one line per shot): `story` · `seen` · `act` ·
   `camera` · `overlay` · `made~` · `material~` · `remake` · `flag`.
   **Key convention: a key with a `~` suffix is an inference; without
   `~` it is seen on screen or measured.** Only open a per-shot file
   when verifying that specific shot.
4. **Per-shot files + frames** only for verification. Never read the
   full raw breakdown (a 3-minute video's raw data can be ~190k tokens
   vs ~2k for the overview, ~4k with the timeline).

When writing your own breakdown, follow the same layers: card first,
then overview, then timeline, then shot files. A reader should be able
to answer most questions from layer 2 alone.

## 3. What is real material vs what to prepare

- **Embedded real pixels** (live footage, photos, screenshots, screen
  recordings inside the frame): the remake MUST obtain the original
  files. Dark / semi-transparent background photos are easily missed —
  check for them explicitly.
- **Products, logos, people appearing inside AI/3D shots:** these are
  reference images to prepare for generation, NOT embedded material.
- Never write a user's real material as "can be AI-generated".
- Do not count text that is part of a code-rendered frame as an
  "overlay layer" — that text IS the picture.

## 4. Plan the remake (per target-model capability)

Write an intent file first:

```yaml
model: magi-2              # the model actually used this time
generate: all              # all: remake everything; ai (default): only AI shots, live shots get a shooting plan
swaps:
  - from: original hero
    to: thirty-something male host, short hair, dark suit
  - from: original lipstick
    to: user's thermos
    image: /absolute/path/product.jpg
adapt:                     # a swapped subject changes what actions are possible — check every shot
  - at: 7.5                # seconds in the original; omit = whole segment
    source: both hands grab the front and pull it open
    why: original is a zip-less open vest; new jacket is zipped to the chest
    now: hands pinch both sides of the zipper and show the fabric, zipper stays closed
```

**Swapping a subject is not copying the motion.** Check every shot
where a person touches the swapped subject: does the new subject have
that part (no pocket → cannot put a hand in it), does its current state
allow it (a zipped jacket cannot be pulled open), is weight/material
right (thick down does not flutter on a turn). Write the fix in `adapt`.

Then plan by the model's REAL limits — check its current official docs
first, and record source + verification date:
- Max clip length per call, multi-shot in one call or not, number of
  reference images/videos/audio, first/last frame support, native
  audio, prompt style.
- Batch shots into the fewest calls that fit those limits. Prefer the
  model's reference-video/edit mode when only appearance changes and
  camera/motion/pacing stay the same.
- Rewrite prompts per the model's own prompt guide; verify with a
  plan check. **Do not call paid generation before the user approves
  the plan (calls, inputs per call, check results).**

### Magi 2 (user's current model) — NOT in rea-video's capability map
As of Dec 2026 rea-video's map lists 36 video models (seedance,
kling, veo, grok, gemini-omni, vidu, wan, minimax-h3, …) but no Magi 2.
To use rea-video's planner with Magi 2, a custom capability file is
needed (`~/.rea-video/capabilities/models/magi-2.yaml`). Specs from
our own research (verify against current docs before use):
- Up to 30 seconds per call, 1080p, 25 fps, synchronized audio in the
  same pass (dialogue, lip-sync, foley, ambience, music).
- Text, image (first/last frame), and reference modes; up to 10 images,
  5 videos, 5 audio clips per generation.
- Price ~$0.08/second via Sand AI's API ($2.40 for a 30s clip);
  third-party front-ends use their own credit systems and may discount.
- MiniMax H3 IS in the map with full support (t2v, first frame,
  first+last, multi-reference, reference video, multi-shot, native
  audio) — the default remake model in rea-video's flow.

## 5. Sound checklist

- Voice: human or TTS? Singing vs speaking (measure sustained pitch
  on the DRY vocal, not the mix — accompaniment inflates it).
- BGM: style / BPM / key / sections; does the cut land on the beat?
- SFX: timestamp, type, which on-screen event it lands on. Signal-only
  SFX are low-confidence candidates; the VLM/heard list rules.
- AI music MV (a whole sung song) is probably an AI song; ordinary
  video BGM is probably a library track — but AI-workflow videos often
  use Suno BGM too, so mark "to confirm" unless there is platform
  evidence.

## 6. What NOT to do

- Do not judge by style alone (cartoon 3D ≠ AI).
- Do not treat missing metadata as proof of "not AI".
- Do not call paid generation before the user approves the plan.
- Do not upload a private video (or one containing other people's
  data) to any third-party endpoint without the user's approval —
  video only leaves the machine when a vision model is explicitly
  enabled.
- Do not share a breakdown package before stripping local paths
  (`rea-video clean-paths <dir> --apply`); by default it contains
  absolute local paths.
- Do not present a single check as proof of clean: one refuted shot
  does not close a video, and "no findings in the last audit" is not
  evidence — only your own executed checks count (see
  `unknown-is-not-a-pass`).
