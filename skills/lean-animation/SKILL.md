---
name: lean-animation
description: "Professional animation at the lowest usage: animated shorts, cartoons, explainers, promos, motion graphics and interface motion, from brief and beat sheet to checked render. Use for any request to animate something or improve timing and motion outside Roblox. Also in Hebrew: תכין אנימציה, סרטון מצויר, אנימציה ללוגו, מוושן."
license: MIT
---

# Lean animation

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
| The user wants | Route |
|---|---|
| A finished short film, cartoon, promo or explainer with sound | Use the `animation-studio` skill if available |
| Motion on a website or app | CSS first, then the project's own motion library |
| Data, maths or a diagram that moves | A code-drawn scene; one idea per shot |
| Footage to cut | That is video editing. Switch skill |
| A Roblox look or Roblox game motion | Use the Roblox animation skill |

If the tool cannot run here, deliver a storyboard and timing sheet, and say plainly that nothing was rendered.

## Workflow
1. **Brief in one line:** who watches, the one feeling or idea, length, format (16:9, 9:16, 1:1), sound.
2. **Beat sheet:** hook, build, turn, payoff. One idea per shot. For music, plan in bars and cut on the beat.
3. **Style lock:** palette of 3-5 colours, one line weight, one or two fonts, one character sheet. Show one still and get a yes before animating.
4. **Animate in passes:** key poses, timing, in-betweens, overlap, effects, sound. Do not polish a shot whose timing is still wrong.
5. **Make every frame a function of time.** Use a seeded random, never clocks or live random, so renders repeat exactly.
6. **Check stills** from each shot, then one full render. Look for jumps, clipped text, off-model characters and drift between sound and picture.

## Quality rules
- Anticipation before action, follow-through after it. Things start and stop at different times.
- Ease by meaning: fast start and soft landing for entrances; no linear motion except for machines and scrolling.
- Squash, stretch and overshoot come from the material's weight.
- Hold important poses and text long enough to read twice. Move one main thing at a time.
- Interface motion: about 150-300 ms, transform and opacity only, interruptible, and it respects reduced-motion settings.
- Keep flashing under 3 times a second for safety.
- Original characters and licensed or synthesized sound only.
