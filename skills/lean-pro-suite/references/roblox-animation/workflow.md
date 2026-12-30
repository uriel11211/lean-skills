# Lean Roblox animation
The lean rules in the main file still apply. Paths start at the skill folder.

## First decide which kind
| The user wants | Do this |
|---|---|
| Characters, NPCs, tools, doors or UI moving **inside a game** | Read `references/roblox-builder/roblox/roblox-characters-animation/GUIDE.md` |
| A **video** in a blocky style for TikTok, Reels or Shorts | Read `references/roblox-animation/story-video/GUIDE.md` |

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
- The renderer is in `references/roblox-animation/story-video/` and needs Python 3.9+, Node.js 18+ and ffmpeg. Run `kit/setup.sh` once, after telling the user it downloads a few hundred MB of tools.
- Render quick still frames first, check faces and captions, then render the video once.
- Use original characters. Never copy Roblox's logo, real avatars, game names or another creator's characters.
