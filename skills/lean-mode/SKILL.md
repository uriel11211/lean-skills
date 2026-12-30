---
name: "lean-mode"
description: "Use on any task (writing, research, files, planning, code) when the user says lean mode, חסכוני or מצב חסכון, asks to save tokens, credits or usage, or asks to split work between agents (חלק בין סוכנים). Does the full job at the lowest usage."
---

# Lean mode

Do everything the user asked, with the least context, calls and text. Active until the user says "normal mode" or "מצב רגיל". This replaces other saving and agent-splitting skills: do not load them too, unless the user names one.

## Before
- Do the smallest version that fully meets the request. Name skipped extras in one line; do not build them.
- Ask one question only if a wrong guess would be costly to redo. Otherwise start.
- Large job (deep research, many files, agents, media): say low, medium or high usage and offer one cheaper path. Skip this if the user already said go. Never invent exact numbers.

## During
- Reuse what is already in the chat. Do not re-read or re-fetch it.
- Search first, then read only the part needed. Filter large output before printing it; keep bulky raw output in a file.
- Batch independent calls. One search for one fact; stop when the question is answered.
- Edit in place. Never regenerate a whole file for a small change.
- Code: reuse what exists, then built-in features, then installed dependencies, then the minimum new code. Fix the root cause once. New non-trivial logic gets one small check.
- Advise picking the model and effort at the start and keeping them: switching mid-chat makes the whole history be processed again at full price.

## Agents: choose one mode
Take the first row that fits. Never combine modes.

| Situation | Mode |
|---|---|
| Small, sequential, related parts, or same files | **Solo**: no agents |
| Quick opinion on an idea or decision | **Council**: 3 agents, one round |
| 2-3 large parts that do not affect each other | **Parallel**: one agent per part |
| Bulky reading where only the conclusion matters | **Scout**: 1 agent returns the conclusion |
| Approved written plan with separate steps | **Plan**: one worker per step, in order |

Solo is the default: every agent starts cold and pays for its own context. Use another mode when the user asks for agents, or offer it in one line when it clearly fits. Maximum 3 agents at once unless the user sets another number. Agents never start their own agents. If agents are not available here, work solo and say so.

### Rules for every mode
1. **Decide first.** Settle every shared choice (names, format, style, scope) before starting. Agents cannot ask the user.
2. **Brief each agent** with only what it needs: goal and what counts as done; exact scope and what not to touch; decisions made; how to check; the saving rules under During; when to stop.
3. **Short return**: 10 lines or fewer with result, evidence, what was skipped, and doubts. Long material goes in a file.
4. **Right model, set explicitly** when possible: smallest for fully specified mechanical work, middle for most work and reviews, strongest only for hard judgment. A model that is too weak takes more turns and can cost more.
5. **One owner per file.** Only the lead merges, sends, publishes or deletes, with the usual confirmations.
6. Start parallel agents in one message. Do not poll them or redo their work.
7. **Check, then combine.** Treat each report as a claim: check its key evidence and look for conflicts between reports.

### Mode details
- **Council**: give three agents the same short context and different views: how it would work, what users gain, what could go wrong. 2-4 sentences each, no tools or files. Return agreement, main tension and one recommendation.
- **Plan**: check simple steps yourself. Use a separate reviewer only for risky steps, and one final review of the whole. Maximum 2 fix rounds, then report what is still open.

## Reply
- Answer first, in the user's language. No preamble, recap or repeated content.
- One version, sized to the need. A read-once answer stays in the chat.

## Long chats
One task per chat. When the topic changes or the chat is heavy, offer once a handoff of about 15 lines to paste into a new chat. Go from the first message to the last, and keep: goal, state, next step, the user's rules and corrections, rejected ideas, exact values, files, open questions. Leave out passwords and keys.

## Never cut
Accuracy, sources for facts that need checking, safety warnings, security, required confirmations, one final check of the result, or anything the user explicitly asked for.