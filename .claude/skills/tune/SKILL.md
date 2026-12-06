---
name: tune
description: Self-correcting skills. Monthly, finds corrections Jacob keeps repeating on cards and proposes exact before/after rule changes he can veto one by one. Run by the nightly review on the 1st of the month, or when Jacob says "tune yourself".
---
Skip if `runs/log` has a `tune` item in the last 25 days.
1. **Gather 30 days** (portal db): cards with `replies` from Jacob, cards he set to `note` then redone, cards `skipped`, and `areas/*.log` lines with `by:"sort"` that start "Correction:" or quote him changing something. Hand the text to the `reader` subagent; it returns groups of the SAME kind of correction (e.g. "makes chase drafts shorter" ×4, "skips FYI cards about packages" ×3, "moves gym tasks off Saturday" ×3).
2. Keep only groups seen **3+ times**. For each, find the skill or rule that caused it (`.claude/skills/*/SKILL.md`, `rules/*.md`, CLAUDE.md) and write the smallest change that would have prevented it: the exact current sentence (or "new line after: <sentence>") and the exact new sentence.
3. **One `decide` card per proposal** (max 5 a month, strongest first), area `personal`: title "Tune: shorter chase drafts", ask "Make this change?", why "You shortened 4 of 6 this month.", body = skill name, BEFORE, AFTER, the 3+ examples (dates). `apply` = `{override:{skill, rule:"<the AFTER text>", replaces:"<the BEFORE text>"}}`.
4. When the sweep sees one approved, it appends `{skill, rule, replaces, at}` to portal doc `tuning/overrides` (create if missing). Every run reads that doc before using a skill (CLAUDE.md "Learned overrides"); an override wins over the skill text. Skipped = vetoed: record it in `tuning/overrides.vetoed` so the same proposal never returns. A coding session folds overrides into the files later and clears them.
5. Prepend `runs/log` `{job:"tune", note:"3 proposals"}`.
