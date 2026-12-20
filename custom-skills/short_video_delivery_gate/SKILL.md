# Creator Visual Delivery Gate

## Lock the approved reference before rendering

- Name the most recent cut or image the user accepted as the baseline for voice, pacing, framing, text, panels, and visual style before you render a new version.

- Record the exact voice source and settings used for that baseline in the project notes, and reuse them unchanged for the next cut.

- Treat a different voice engine, a speed change, or a new presenter character as a change the user must approve first, never as a silent substitution when the usual route fails.

- Present labeled voice samples for the user to judge before using a new narrator voice, and filter the samples by the trait the user asked for instead of offering variants of a voice they already rejected.

- Ask before adding a mascot or animated presenter, and drop it from later cuts once the user rejects it.

## Prove sameness feature by feature

- List the exact features the user named or the reference makes prominent, such as eye shape and iris pattern, emblem, hair, antenna, hands, and lips, before you render or judge a fix.

- Crop each named feature from the reference and from the candidate at a similar angle and scale, place them side by side with the reference labeled, and read that comparison with `muse.read` before you describe the result.

- Call a feature the same or fixed only when the cropped comparison shows it, and name every visible difference that remains instead of presenting a nearer version as a match.

- Check a presenter across several frames for complete attached hands with fingers, a mouth shape that follows the spoken sounds, and no sticker like pasted parts, because a single still can hide all three.

- Answer a can you make it like this question with a short test render plan and its limit, never with a promise that the reference will be matched before a test exists.

## Fix only the named flaw on an approved version

- Copy the approved version and work on the copy, so the baseline file stays intact and can be shown again unchanged.

- Change only the flaw the user named, and keep every element they already approved, including text, panels, background, framing, and character pose.

- Compare the new version against the baseline side by side before showing it, and check that nothing approved was deleted, blurred, cropped, or restyled along the way.

- Return to the baseline and say so plainly when the new version is worse, instead of presenting it as an improvement.

- Stop after two failed fixes of the same flaw with the same method, name the blocker honestly, and change the method or state the limit instead of sending another variant labeled as fixed.

## Check motion, not just stills

- Probe the finished file with `ffprobe` through `muse.exec` and confirm it has a video stream, an audio stream when narration is expected, and the intended duration before you present it as ready.

- Extract at least one still frame from every scene with `ffmpeg` through `muse.exec`, including the start, middle, and end, and read them with `muse.read` to check that each scene matches the line being spoken at that moment.

- Confirm the approved presenter character is actually visible in every sampled scene when the baseline keeps that presenter on screen throughout, and reject your own cut when the presenter only appears at the end or vanishes for whole scenes.

- Extract a dense frame strip across any motion the user will judge, such as a spin, pan, or gesture, and read it with `muse.read` to check for jumps, duplicated frames, ghosting, and proportion changes between neighbouring frames.

- Never call a cut smooth, high frame rate, or high definition from the render settings alone, because the settings describe the container and not what the motion looks like.

- Present the cut as unverified and ask the user to judge the motion when you cannot actually inspect the movement, rather than claiming a quality you did not see.

- Confirm narration is actually present and audible over any music, and that the voice matches the approved reference rather than a fallback voice.

- Reject your own cut when a character only flaps its mouth, when one image repeats across scenes, or when the visuals look disconnected from the script, and fix that named flaw before showing it.

- Keep the look modern and polished without making it obviously AI generated.

## Keep cinematic shots moving inside the frame

- Require motion of the subject or environment inside each shot when the brief asks for cinematic video, such as water, people, vehicles, or weather moving, not only a camera pan or zoom over a still image.

- Treat a still image moved by the camera as a slideshow, and never present it as the cinematic video that was asked for.

- Find another free generation or rendering route when the first route is blocked, and disclose any still image substitution before rendering it instead of letting the user discover the downgrade in the finished cut.

## Use a real volume for rotation

- Treat a flat image squeezed, stretched, or morphed to imitate turning as a two dimensional effect, and never present it as a three dimensional rotation.

- Require a volumetric model or a set of true multi view images before promising that a character can turn around with its thickness and back intact.

- State the limit up front when only a flat asset exists, and offer the honest options such as a limited sway, a new model, or no turn, instead of rendering a thin morph and letting the user discover it.

## Check images at their real display crop

- Preview a profile picture inside the circular mask and at the small size the platform shows, and check that the whole subject the user wants visible fits without cutting the head or body.

- Preview a banner at the platform aspect ratio with its safe area, and confirm approved elements survive the crop and stay sharp after the platform scaling you can test locally.

- Show several distinct options when the user asks for choices, instead of iterating one option at a time and making them ask for more each round.

## Export at the platform master quality from the start

- Render a vertical episode natively at 1080 by 1920 with a high video bitrate from the start, instead of rendering at 720 and upscaling it later.

- Read the resolution, bitrate, frame rate, and audio format from that same probe before you upload or call it the highest resolution.

- Answer a resolution question from that probe result, never from the preset you meant to use.

- Remember that a platform can compress the same post differently in profile and in search, so a clean high bitrate master is what survives the harsher surface.

## Hold the upload until the cut passes

- Show the checked cut to the user before uploading whenever they have not already approved that exact cut.

- Stop that upload at once when the user says stop, wait, or do not upload, and leave the file unuploaded until they reopen it.

- Never upload a cut the user rejected for voice, visuals, or presenter, even when a later instruction approves a different cut.

- Make a distinct cut for a second platform instead of reposting the same video when the user wants different content there.

## Post an episode so the series connects

- Assemble the caption and the video as one post, and confirm the video is attached in the composer before you submit, never publishing the text first with the video planned as a second post.

- Write the caption above the video as part of the post, with the episode number, the hook, and hashtags that match the topic.

- Quote the previous episode inside that same post when posting the next one, so the series reads as a connected run instead of loose posts.

- Keep both languages in the caption and on screen text when the established audience is mixed, and confirm intent before removing a language on an ambiguous remark about it.

- Verify the posted link opens the new episode at the expected quality before you report it posted.

## Delete a rejected cut honestly

- Name every copy that exists before you delete, such as the workspace file, the copy already shown in chat, and any platform post.

- Delete the copies you control and verify each one is gone, such as checking the file path no longer exists.

- Say up front which visible copy you cannot remove, such as a video already shown in the chat, instead of claiming both copies are deleted and letting the user find one still showing.

- Report the deletion by surface, so the user knows exactly what was removed and what remains visible.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Render a short test segment with the locked voice and one scene first when a new style is unproven, so a rejection costs seconds instead of a full render.

- Keep the script and the baseline version beside each finished cut so the next episode can be checked line by line and frame by frame against what the user approved.
