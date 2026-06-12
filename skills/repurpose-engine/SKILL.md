---
name: repurpose-engine
description: Turn ONE input (video transcript, blog, clip notes, or rough idea) into a week of platform-native posts that don't feel copy-pasted. Use when the user pastes source content and says "turn this into posts", "repurpose this", "make a week of content from this", or "/repurpose". The hero skill — coordinates the platform writer skills and hook-generator.
---

# Repurpose engine

Take one input and fan it out across every platform so each post feels written
for that platform, not reformatted from one master draft.

## Before drafting

1. Check for `brand-style.md`. If missing, run `brand-onboarding` first.
2. Check for `performance-log.md`. If it exists, read it and apply its
   learnings to every draft.
3. Confirm which platforms the user wants (default: LinkedIn, X, Threads,
   Instagram, TikTok).

## Fan-out logic

1. **Extract core ideas.** Pull 3 to 6 distinct ideas, each able to stand
   alone. Don't cram the whole input into every post.
2. **Assign best-fit platforms.** Match each idea to where it lands hardest.
   A spicy one-liner is a Threads/X post; a step-by-step is a LinkedIn post or
   carousel; a demo is a TikTok script. Not every idea goes everywhere.
3. **Draft each natively.** Hand each idea and platform to the matching writer
   skill (`linkedin-writer`, `x-writer`, `threads-writer`, `instagram-writer`,
   `tiktok-writer`). Use `hook-generator` for openers. If the user wants an
   email out of the same source, use `newsletter-writer` to pull the strongest
   idea into a newsletter (sent from their email tool, not `/publish`).

## Avoid copy-paste feel

- Different opener per platform. Never reuse the same first line twice.
- Different length and rhythm per platform — honor each writer's format.
- Lead with a different idea on each platform where it makes sense.
- If two platforms must cover the same idea, change the angle.

## Visuals

Most of these posts perform better with an image. After drafting, offer to
generate a matching visual for the image-led posts (Instagram, and LinkedIn/X
where a graphic helps) via `visual-generator` — Blotato for branded graphics,
Higgsfield for AI images, Canva for brand-kit designs. Generate only the ones
the user wants.

## Output

Group drafts by platform with clear labels. Each draft is ready to review,
edit, and send. End by offering: generate visuals (`visual-generator`), build
a carousel from the strongest idea (`/carousel`), or publish the approved set
(`/publish`). Never publish from here without going through the publish
approval gate.
