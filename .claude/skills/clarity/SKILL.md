---
name: clarity
description: Clearer task titles. Nightly, rewrites vague open task titles (e.g. "Walker", "the thing for RTR") into plain verb-first titles using what Core knows. Run by the nightly review, or when Jacob says "clean up my tasks". Core's version of the old app's nightly clarity pass.
---
1. Supabase: open tasks created or edited in the last 3 days (plus up to 20 older P1/P2 ones never checked), where `content` has fewer than 3 words, no verb, or only a name/pronoun. Skip any task with label `keep-title` and recurring tasks. Limit 30.
2. For each, use only what is known (description, project, the dump or card it came from, the area log). Write a title of ≤8 words, verb first, keeping names and dates exactly ("Reply to Walker about Tuesday call"). Not sure what it means → leave it and add the label `unclear` instead (the brief may ask him).
3. Update `content`; put the old title at the end of `description` as "(was: <old>)". Never change dates, priority or project.
4. One line in `runs/log` note of the nightly review: "clarity: 5 retitled, 2 unclear". No cards.
