---
name: lean-video-editor
description: "Professional video editing at the lowest usage: cut, reorder, reframe, caption, clean sound and render real footage for YouTube, Reels, Shorts or ads. Use for any request to edit, trim, assemble, subtitle or fix a video file, or plan an edit. Also in Hebrew: ערוך לי סרטון, עריכת וידאו, כתוביות, תחתוך את הסרטון. Not for drawn animation."
license: MIT
---

# Lean video editor

## Lean rules (apply to the whole task)
Deliver the full request with the least context, calls and text. Do not also load lean-mode or other saving or agent-splitting skills: their rules are already here.
- **Scope:** build the smallest version that fully meets the request. Name skipped extras in one line.
- **Ask** one question only when a wrong guess is costly to redo. For a large job, say low, medium or high usage and offer one cheaper path, unless the user already said go.
- **Read little:** reuse what is in the chat, search before reading, open only the reference file the step needs, filter long output. One search per fact.
- **Edit in place.** Batch independent calls. Never regenerate a whole file for a small change.
- **Agents:** work solo by default. Open `references/agents.md` only if the user asks for agents, or 2-3 large parts are truly independent.
- **Reply** in the user's language, answer first, no recap. Offer a short handoff to a new chat when the topic changes or the chat is heavy.
- **Never cut:** accuracy, sources for facts that change, safety warnings, security, required approvals, or one final check of the real result.

## Choose the route
| Material | Route |
|---|---|
| Vertical Reel, Short or TikTok from real footage | Use the `it-reelsmaker` skill if available and commands can run on the user's computer |
| Trim, reorder, reframe, caption or clean audio in the cloud | Use Creative Claw editing tools if connected (`creativeclaw-edit-media`) |
| Long or horizontal edit, interview, tutorial, montage | ffmpeg workflow below |
| No footage, a drawn or generated video | That is animation, not editing. Say so and switch skill |

If none can run here, deliver an edit plan (cut list with timecodes, captions, sound notes) and say what is missing. Never claim an edit that was not rendered.

## Workflow
1. **Inventory.** `ffprobe` every source: length, size, frame rate, audio. Never change the originals; write to an `edit/` folder beside them.
2. **Transcribe** with word timings and cache the result. Prefer a local tool. If a paid service needs a key, the user sets it in their own environment; never ask for a key in chat.
3. **Read the transcript, not the video.** Look at frames only where a cut is uncertain.
4. **Plan in 4-8 sentences:** goal, length, format, takes, pace, captions, sound. Get a yes before cutting, unless the user said to just do it.
5. **Cut and render a low-resolution preview.** Final quality only after approval.
6. **Check the rendered file** at every cut, the first and last 2 seconds, and 2-3 middle points. Maximum 3 fix passes, then report what remains.

## Rules that prevent broken output
- Cut on word boundaries, never inside a word. Pad each edge 30-200 ms, because timestamps drift.
- Silences of 400 ms or more are the safest cuts. Under 150 ms is risky.
- Add 30 ms audio fades at each cut to prevent pops.
- Extract each segment once, then join without re-encoding.
- Shift every overlay to its start time. Burn captions last, above all overlays, with times from the final timeline.
- Keep the reaction after a punchline. Judge every cut on picture and sound together.
- Measure loudness with ffmpeg `ebur128`. About -14 LUFS with true peak under -1 dB is a good online target. You cannot listen, so report the numbers.

## Craft
- The first 2 seconds show the payoff or the question. Remove greetings and set-up.
- Change the picture when the idea changes, not on a timer.
- Captions: short lines, high contrast, inside the platform's safe area, spelling checked.
- Music sits clearly under speech. Use only sound and footage the user has rights to.

Hand over the file, its length and format, and one line on anything not checked.

## Credits
Footage rules adapted from https://github.com/browser-use/video-use (MIT, Copyright (c) 2026 Browser Use).
