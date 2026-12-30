---
name: lean-roblox-builder
description: "Designs and builds Roblox games at the lowest usage: core loop, Luau systems, secure networking, saving, combat, NPCs, maps, UI, monetization, testing and launch, with 23 professional guides opened on demand. Use for any Roblox game, Studio or Luau task. Also in Hebrew: משחק רובלוקס, תבנה לי משחק ברובלוקס, סקריפט לרובלוקס."
license: MIT
---

# Lean Roblox game builder

## Lean rules (apply to the whole task)
Deliver the full request with the least context, calls and text. Do not also load lean-mode or other saving or agent-splitting skills: their rules are already here.
- **Scope:** build the smallest version that fully meets the request. Name skipped extras in one line.
- **Ask** one question only when a wrong guess is costly to redo. For a large job, say low, medium or high usage and offer one cheaper path, unless the user already said go.
- **Read little:** reuse what is in the chat, search before reading, open only the reference file the step needs, filter long output. One search per fact.
- **Edit in place.** Batch independent calls. Never regenerate a whole file for a small change.
- **Agents:** work solo by default. Open `references/agents.md` only if the user asks for agents, or 2-3 large parts are truly independent.
- **Reply** in the user's language, answer first, no recap. Offer a short handoff to a new chat when the topic changes or the chat is heavy.
- **Never cut:** accuracy, sources for facts that change, safety warnings, security, required approvals, or one final check of the real result.

## Start
Get only what is missing: the game idea in one sentence, player age and device, solo or team, and whether a project exists. If one exists, read its structure first and follow it.

## Open only the guide the step needs
All are in `references/roblox/<name>/GUIDE.md`.
| Step | Guides |
|---|---|
| Code and structure | `roblox-luau`, `roblox-architecture`, `roblox-networking` |
| Safety and saving | `roblox-security`, `roblox-data-stores` |
| Gameplay | `roblox-game-systems`, `roblox-npc-ai`, `roblox-physics`, `roblox-input`, `roblox-characters-animation` |
| Look and feel | `roblox-ui`, `roblox-audio`, `roblox-world-building`, `roblox-text-chat` |
| Money and growth | `roblox-monetization`, `roblox-analytics-liveops` |
| Scale and checking | `roblox-performance`, `roblox-testing`, `roblox-code-review`, `roblox-teleport-matchmaking` |
| Tools | `roblox-studio-mcp`, `roblox-tooling`, `roblox-open-cloud` |

Skill names mentioned inside a guide mean the guide of that name here.

## Build order
1. **Core loop in one line:** action, reward, upgrade, new goal. If it is not fun with grey blocks, more content will not fix it.
2. **First playable:** one map area, one action, one reward. Test it before anything else.
3. **Saving and security** before the economy. Server owns money, items, damage and progress.
4. **Progression and content**, with numbers in config files so they are easy to tune.
5. **First 5 minutes:** the player acts within seconds and gets a reward in the first minute.
6. **UI and polish** on phone first, then sound and effects.
7. **Monetization** that is fair and optional, following current Roblox rules.
8. **Test:** two players, slow network, respawn, leaving mid-save, phone. Then release small and read the numbers.

## Rules
- Never trust the client: check type, range, ownership, distance and rate for every remote.
- Purchases are granted once, on the server, and only after they are saved.
- Use Studio's built-in MCP connection to edit and playtest when it is available. Otherwise deliver scripts with the exact place each one goes, and say they were not run.
- Work in a copy or version-controlled place. Get a yes before publishing, spending Robux or changing live data.
- Check free models for hidden scripts. Use original names, art and sounds.
- Roblox APIs and policies change. Verify anything dated before relying on it. Never promise players or income.

## Credits
Includes guides from https://github.com/EL4CTEO/roblox-skills (MIT; licence beside the files). Not affiliated with Roblox Corporation.
