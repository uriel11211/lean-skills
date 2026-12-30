---
name: lean-free-finder
description: "Finds and verifies the best free option for a need at the lowest usage: free tools, apps, tiers, credits, open source and startup or student offers, with limits, hidden costs, card requirements and sources. Use for a free alternative, a way to avoid paying, or whether something is really free. Also in Hebrew: אופציה חינמית, חלופה חינם, זה באמת בחינם."
license: MIT
---

# Lean free option finder

## Lean rules (apply to the whole task)
Deliver the full request with the least context, calls and text. Do not also load lean-mode or other saving or agent-splitting skills: their rules are already here.
- **Scope:** build the smallest version that fully meets the request. Name skipped extras in one line.
- **Ask** one question only when a wrong guess is costly to redo. For a large job, say low, medium or high usage and offer one cheaper path, unless the user already said go.
- **Read little:** reuse what is in the chat, search before reading, open only the reference file the step needs, filter long output. One search per fact.
- **Edit in place.** Batch independent calls. Never regenerate a whole file for a small change.
- **Agents:** work solo by default. Open `references/agents.md` only if the user asks for agents, or 2-3 large parts are truly independent.
- **Reply** in the user's language, answer first, no recap. Offer a short handoff to a new chat when the topic changes or the chat is heavy.
- **Never cut:** accuracy, sources for facts that change, safety warnings, security, required approvals, or one final check of the real result.

## Goal
Find the option with the lowest **real** cost that does the job, not the longest list. Free means free for this user's use, country and volume.

## Workflow
1. Define the job in one line: must-haves, volume, commercial or private, device, privacy needs.
2. **Check what the user already has:** installed skills, connected apps, existing subscriptions, built-in system tools.
3. Search in this order: built in, open source, permanent free tier, student or startup programme, trial. For AI services, credits and developer tools, follow `references/perq.md`.
4. Verify the best 2-3 on the maker's own pricing page today. Free plans change often, so memory and lists are only leads.
5. Recommend one, plus a backup.

## Check before calling it free
| Check | Question |
|---|---|
| Limits | How much a month, and what happens after |
| Card | Is a payment card required, and does it renew by itself |
| Rights | Commercial use, watermark, credit required |
| Data | What is collected, used for training or shared |
| Exit | Can the user export and leave |
| Health | Recent updates, known maker, official download |
| Hidden cost | Hosting, add-ons, set-up time, a computer that must stay on |

## Answer format
**Use this:** name, why, exact limit, card needed or not, source and the date checked. **Backup:** name and when to choose it. **Pay only if:** the point where a paid plan saves money. Use a table only for 3 or more real candidates.

## Rules
- Label each: free forever, free with limits, trial, open source with your own hosting costs.
- No cracks, stolen keys, shared accounts, repeated trial accounts or ways around a paywall.
- Never sign up, enter a card or accept terms for the user. If the exact limit was not found, say so.

## Credits
Includes the Perq guide from https://github.com/f-o-x11/perq-skill (MIT).
