---
name: dream
description: Nightly memory clean-up ("dream" pass). Fixes area knowledge that later evidence proved wrong (keeping a one-line old version), merges duplicates, and proposes hidden rules for promotion. Run by the nightly review after the area agents, or when Jacob says "clean your memory".
---
Cheap: portal db only, no mail. Never touch `plan/main` (Jacob's own page) or `tuning/overrides`.
1. `db_list areas`. For each area changed today (log entries since the last `dream` run):
   - **Wrong notes.** A knowledge line contradicted by a newer log entry, a card reply, or a completed task (e.g. "Kyle sends the edit Fridays" vs three log lines of Tuesday) → rewrite the line with the new fact and keep the old one at the end in brackets: `Kyle sends the podcast edit Tuesdays (was: Fridays, fixed Dec 7)`. Only on evidence; never on a guess.
   - **Duplicates.** Two lines saying the same thing → one line, newest date.
   - **Stale.** Dated one-offs that passed 30+ days ago and no longer change what he does → drop.
   Keep `knowledge` under ~2500 chars. Write each area once with `ifVersion`.
2. **Hidden rules.** Patterns that show up 3+ times in logs across 14 days but are not written anywhere (he always moves X, always skips Y, always answers Z the same way) → ONE `decide` card a night max, area of the pattern: title "New rule: <short>", ask "Make this a rule?", why "Seen 4 times in 2 weeks.", `apply` = `{knowledge_add:"<the rule line>"}` (approved → the sweep adds it to that area's knowledge). If it is really a skill change, leave it for `tune`.
3. Also clean `faq/*` docs the same way (duplicates, answers he later changed).
4. Prepend `runs/log` `{job:"dream", note:"4 fixed, 2 merged, 1 rule proposed"}`.
