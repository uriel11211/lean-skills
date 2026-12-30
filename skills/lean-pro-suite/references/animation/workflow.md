# Lean animation
The lean rules in the main file still apply. Paths start at the skill folder.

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
