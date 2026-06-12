---
name: performance-review
description: The improvement loop. Take the user's best and worst performing posts (pasted, or pulled via Blotato for organic and the Meta/Facebook connector for paid), spot patterns, and append learnings to performance-log.md so future drafts inherit them. Use when the user shares post performance data, says "review my last month", or "what's working".
---

# Performance review

Turn results into learnings the rest of the plugin can use. Be honest about
what this is: a workflow, not autonomous memory. The learnings only apply
because every writer skill reads `performance-log.md`.

## Inputs

Accept pasted numbers, a screenshot, a CSV, or — if Blotato (organic) or the
Meta/Facebook connector (paid) is connected — pull recent post metrics
directly. Ask for the top few and bottom few performers if the user hasn't
specified.

## Pattern analysis

Look across the winners and losers for what actually correlates:

- **Hooks** — which opener styles won (contrarian, story, stat, question)?
- **Formats** — single vs thread, carousel vs image, video vs text.
- **Topics / pillars** — which themes overperformed.
- **Length and structure** — short vs long, list vs narrative.
- **Timing** — days or times that did better, if the data shows it.

State patterns as "more of X, less of Y", grounded in the data — not vibes.
Call out where the sample is too small to trust.

## Append to performance-log.md

Append (don't overwrite) entries in this format:

```markdown
## [Date] review
- [Platform] — [post, short] — [metric] — Learning: [one line]
- ...
### Standing learnings
- Do more: [pattern]
- Do less: [pattern]
```

Keep it structured so the writer skills can read it cleanly. Confirm the
learnings with the user before saving. End by noting these now feed every
future draft.
