# Lean Discord bot builder
The lean rules in the main file still apply. Paths start at the skill folder.

## Start
Get only what is missing: what the bot does, one server or many, Python or JavaScript, where it will run. Default: discord.py for Python users, discord.js for JavaScript users, slash commands, one small file set.

## Open only the guide the step needs
| Step | Guide in `references/discord-builder/discord/` |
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
