---
description: Run the performance loop on real results.
---

Run the `performance-review` skill.

Take the user's best and worst performers from $ARGUMENTS (pasted numbers, a
screenshot, or a CSV), or — if Blotato (organic) or the Meta/Facebook
connector (paid) is connected — pull recent post metrics directly. Ask for the
top few and bottom few if not provided.

Spot patterns across hooks, formats, topics, length, and timing. State them
as "do more of X, do less of Y", grounded in the data, and flag where the
sample is too small to trust.

Confirm the learnings with the user, then append them to `performance-log.md`
in the skill's format. Note that these now feed every future draft because the
writer skills read this log.
