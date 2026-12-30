---
name: lean-discord-builder
description: "Builds, fixes and secures Discord bots at the lowest usage: slash commands, buttons, forms, tickets, moderation, roles, embeds, databases, permissions, rate limits and hosting, in Python or JavaScript. Use for any Discord bot or app task. Also in Hebrew: בוט לדיסקורד, תבנה לי בוט, בוט טיקטים. Not for chatting through Discord."
license: MIT
---

# Lean Discord bot builder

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
Get only what is missing: what the bot does, one server or many, Python or JavaScript, where it will run. Default: discord.py for Python users, discord.js for JavaScript users, slash commands, one small file set.

## Open only the guide the step needs
| Step | Guide in `references/discord/` |
|---|---|
| Create the app, token, intents, connection | `bot-setup-gateway/GUIDE.md` |
| Commands, buttons, forms, 3-second reply rule | `interactions-commands/GUIDE.md` |
| Messages, embeds, limits, safe mentions | `messages-components/GUIDE.md` |
| Permissions, roles, invite link | `permissions-roles/GUIDE.md` |
| Errors, rate limits, growth | `rate-limits-scale/GUIDE.md` |
| Rules, privacy, token safety | `policy-security/GUIDE.md` |

## Workflow
1. List the commands and the smallest permissions each needs. Never ask for Administrator by default.
2. Build one working command end to end on a private test server.
3. Add features one by one, each with input checks, a clear error reply and a permission check on the server side.
4. Reply within 3 seconds, or defer first and finish later.
5. Save data in a real database when it must survive a restart. Store only what the feature needs.
6. Test: no permission, wrong input, two users at once, restart, Discord error.
7. Hand over the code, a settings example without secrets, setup steps, hosting choice and its cost.

## Rules
- The token stays in the environment on the user's side. Never ask for it in chat or write it in code. If it leaked, reset it.
- Turn off mass mentions unless the feature needs them.
- Never build self-bots, scrapers, mass direct messages, token collectors, fake activity or bots that hide what they do.
- Moderation bots log who did what and why. Risky actions such as bans and mass deletes need confirmation.
- Say whether the bot was run or only written. Library versions change, so check before pinning them.

## Credits
Includes guides from https://github.com/Viprasol-Tech/claude-discord-bot-skills (MIT; licence beside the files).
