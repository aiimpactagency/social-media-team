---
description: Generate an on-brand image or graphic for a post or carousel.
---

Run the `visual-generator` skill for the post, topic, or carousel in
$ARGUMENTS.

Check which visual connector is connected (Blotato, Higgsfield, or Canva) and
pick the best fit for the content: branded infographic or carousel → Blotato;
AI photo/illustration or short video → Higgsfield; brand-kit design → Canva.
Read `brand-style.md` so the result is on-brand. Generate, poll until done,
and return the image URL(s).

If no visual connector is connected, tell the user which one to add and offer
a design brief as a fallback. Offer to hand the finished visual to `/publish`.
