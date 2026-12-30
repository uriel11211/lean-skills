---
name: lean-youtube-manager
description: "Manages and grows a YouTube channel at the lowest usage: audits, strategy, video ideas, titles, thumbnails, scripts, hooks, Shorts, search, calendar, analytics and income. Use for anything about a YouTube channel or video performance. Also in Hebrew: מנהל יוטיוב, ערוץ היוטיוב שלי, רעיונות לסרטונים, כותרת ותמונה ממוזערת."
license: MIT
---

# Lean YouTube manager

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
Collect only what is missing: niche, channel size (under 1K, 1K-10K, 10K-100K, 100K+), main goal, and hours available each week. For audits also get the channel link and recent YouTube Studio numbers.

## Open only the guide the task needs
| Task | File in `references/youtube/` |
|---|---|
| Audit, falling views, numbers | `sub-skills/audit.md`, `sub-skills/analyze.md` |
| Positioning, plan, calendar, ideas | `sub-skills/strategy.md`, `calendar.md`, `ideate.md` |
| Script or opening | `sub-skills/script.md`, `hook.md` |
| Title, description, search | `sub-skills/metadata.md`, `seo.md` |
| Thumbnail | `sub-skills/thumbnail.md` |
| Shorts or reuse | `sub-skills/shorts.md`, `repurpose.md` |
| Income | `sub-skills/monetize.md` |
| Competitors | `sub-skills/competitor.md` |

Those guides may tell you to start 4 agents or load several references. The lean rules win: work solo in sequence, one reference at a time.

## Working loop
1. **Idea before script.** Write the title and thumbnail idea first. If no one would click it, change the idea.
2. **Promise, proof, payoff.** The opening confirms the title at once. Remove every part that does not serve the promise.
3. **Package:** 3 title options, one thumbnail concept with up to 4 words that do not repeat the title, description, chapters.
4. **Publish** only after the user approves the exact text, visibility, audience setting and time.
5. **Learn** after enough views: click rate shows packaging, early retention shows the opening, average view duration shows the content. Change one thing at a time.

## Rules
- Use the channel's real numbers. Benchmarks in the guides can be old: search before quoting income thresholds, policies or Shorts rules, and give the source.
- Never invent statistics or promise views or income.
- No fake engagement, reused content without rights, or misleading thumbnails. Disclose realistic AI-made content where YouTube requires it.
- API keys stay in the user's own environment, never in chat. Without them, work from pasted Studio numbers.

## Credits
Includes guides from https://github.com/AgriciDaniel/claude-youtube (MIT; licence beside the files).
