---
name: lean-roblox-animation
description: "Professional Roblox animation at the lowest usage. Covers motion inside a game (characters, R6, R15, NPCs, attacks, tools, doors, UI, tweens, IK) and blocky story videos for TikTok, Reels and Shorts. Use whenever Roblox and movement, animation or a blocky video come up. Also in Hebrew: אנימציה לרובלוקס, אנימציית רובלוקס, סרטון רובלוקס."
license: MIT
---

# Lean Roblox animation

## Lean rules (apply to the whole task)
Deliver the full request with the least context, calls and text. Do not also load lean-mode or other saving or agent-splitting skills: their rules are already here.
- **Scope:** build the smallest version that fully meets the request. Name skipped extras in one line.
- **Ask** one question only when a wrong guess is costly to redo. For a large job, say low, medium or high usage and offer one cheaper path, unless the user already said go.
- **Read little:** reuse what is in the chat, search before reading, open only the reference file the step needs, filter long output. One search per fact.
- **Edit in place.** Batch independent calls. Never regenerate a whole file for a small change.
- **Agents:** work solo by default. Open `references/agents.md` only if the user asks for agents, or 2-3 large parts are truly independent.
- **Reply** in the user's language, answer first, no recap. Offer a short handoff to a new chat when the topic changes or the chat is heavy.
- **Never cut:** accuracy, sources for facts that change, safety warnings, security, required approvals, or one final check of the real result.

## First decide which kind
| The user wants | Do this |
|---|---|
| Characters, NPCs, tools, doors or UI moving **inside a game** | Read `references/in-game/GUIDE.md` |
| A **video** in a blocky style for TikTok, Reels or Shorts | Read `references/story-video/GUIDE.md` |

Ask one question only if the request does not show which one.

## In-game animation
1. Find out the rig (R6 or R15), who sees it, and whether it is a full-body action, a loop or an effect.
2. Choose the lightest method: TweenService for doors, UI and props; an AnimationTrack for body motion; `IKControl` for look-at and foot planting; an Animation Graph for blending and combos.
3. Pose first: anticipation, main pose, contact, follow-through, settle. Test the silhouette before adding detail.
4. Set priority, looping and fade time. Put markers on the hit, footstep and sound frames, and drive effects from markers, not from waits.
5. Play the player's own character on the client and NPCs on the server. Load each animation once per Animator and reuse it.
6. The server validates damage, range and cooldown. An animation marker on the client is never proof of a hit.
7. Test in Studio with latency, respawn and a second player. Animations must belong to the game's owner or group, or they fail silently in live servers.

**Honest limit:** code alone gives procedural poses and tweens. Hand-keyed or motion-capture quality needs the Studio Animation Editor or Blender, on the user's computer. Say which one was used.

Quality check: weight on landings, arcs on hands and feet, no foot sliding, overlapping motion, a loop with no visible jump, readable from the game camera.

## Story video
- One silly problem, one hero, one payoff, clear with the sound off. 1-3 captions of one or two words.
- The renderer is in `references/story-video/` and needs Python 3.9+, Node.js 18+ and ffmpeg. Run `kit/setup.sh` once, after telling the user it downloads a few hundred MB of tools.
- Render quick still frames first, check faces and captions, then render the video once.
- Use original characters. Never copy Roblox's logo, real avatars, game names or another creator's characters.

## Credits
Includes guides from https://github.com/EL4CTEO/roblox-skills and https://github.com/artemnovitckii/claude-animation-skills (MIT; licences beside the files). Not affiliated with Roblox Corporation.
