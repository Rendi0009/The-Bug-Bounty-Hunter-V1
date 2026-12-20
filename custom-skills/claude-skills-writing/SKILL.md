# Claude Skills — writing skills that actually fire

Source: "Claude Skills", Ruben Hassid (How to AI, 1 Apr 2026),
https://ruben.substack.com/p/claude-skills — a non-developer guide to
Anthropic's Skills format (SKILL.md). The format is an open standard and
portable across platforms. This skill is about **authoring quality** — it
applies to every SKILL.md in `~/workspace/custom-skills/`.

## How skills work

- A skill is a long context + instructions that lives inside the AI and is
  invoked with a slash command (e.g. `/brief`, `/linkedin`) — or fires
  automatically when the model recognizes the task.
- Only the short header/description of each skill is read first; the full
  instructions load only when a task matches. Dozens of installed skills
  barely touch the context window.
- A skill produces a consistent starting point (~80% there) every time, not
  perfection. Review and push back on the output.

## The description is everything

- If the description is vague, the skill never fires — it looks broken, but
  the description just does not match the request.
- **Negative boundaries matter more than the positive trigger.** The
  "Do NOT use for…" line prevents a skill from hijacking conversations it
  should not touch. A too-broad description fires on unrelated requests.
- Debug a non-firing skill by asking: "When would you use the X skill?"
  The model quotes the description back — that shows exactly what is vague
  or missing. Fix the description from that answer.

## Building a skill

- Pick the task you re-explain most. Be specific: "I write reports" is
  useless; "weekly reports that always start with the headline metric, use
  3 sections max, and end with next steps as bullet points" works.
- Use the skill-creator (interview → generates the SKILL.md) or write it
  directly: folder name lowercase with hyphens, SKILL.md inside with
  trigger description + instructions.
- **Evaluate before installing.** Try 5 phrasings that should trigger it
  and 2–3 unrelated requests that should not. Fix the description until
  both behave.
- Separate layers: the skill handles **process** (structure, steps, checks);
  a voice/persona file handles **tone**. Do not bake voice rules into a
  skill that should stay reusable.
- Package existing repeated prompts: past prompts already contain the
  process — convert them instead of starting from zero.

## Prompting with skills

- If the model cuts corners inside a skill (skips a step, rushes), do not
  rewrite the skill file first — change the **user prompt**: "Take your
  time. Quality over speed. Don't skip steps." Per Anthropic, this works
  better in the prompt than inside the skill instructions.

## Applied here

- Every bounty skill in `~/workspace/custom-skills/` should carry a sharp
  description (what it is for + what it is NOT for), a worked example, and
  its hard rules. After adding a skill, verify it with `muse.skill_search`
  using the words a real task would use — if it does not surface, the
  description is the problem, not the content.
