---
name: area-review
description: Nightly review where each area agent updates its own knowledge and proposes the next moves. Run by the "Core: nightly review" schedule.
---
0. Add the `review` item to portal `runs/now` (CLAUDE.md); at step 2 set `step:"area agents"` and `areas` = the slugs whose agents run; remove the item at the end.
1. Read all `areas/*` docs (`db_list areas`). Pull the last 2 days of mail subjects per area once with the `reader` subagent (one call, all areas, subjects + senders only).
1b. Run the `store-pulse` skill once and add its block to the `stores` bundle (and the YouTube/Discord lines from the task log to `brand`).
2. For each area, call its subagent (`area-<slug>`) with that area's mail list. Run them in parallel. Skip an area that had no tasks change, no mail and no dumps in 2 days (just bump nothing).
   Give each agent ONLY its area's bundle (`rules/scope.md`): its tasks, its mail list, its `knowledge`, `log` and `autonomy`.
2b. Any `Handoff:` line in an area's `log` since the last review is a task Jacob handed to that area's agent: the agent works it (within `rules/autonomy.md`) and proposes the card or result; mark it handled in the log.
3. Each agent also does hygiene on its own memory: fold new `log` facts into `knowledge`, drop lines older than 60 days that no longer matter, flag contradictions (two lines that disagree: keep the newer, note it in `log`), and flag orphans (people or threads in knowledge with no task, mail or mention in 30 days: remove). It may propose an autonomy promotion per `rules/autonomy.md`.
4. For each answer: write `areas/{slug}` (`knowledge`, `open`, `late`, `updated`) and write its proposed cards (skip any that duplicate an open card).
4a. Run the `dream` skill (memory clean-up), then the `focus` skill (status nightly; keep-alive on Sundays; the quarter card when due). On the 1st of the month also run `tune`.
4b. On Sundays (New York), after the areas are written, run the `weekly-review` skill.
4c. Every night run `clarity` (vague task titles). On Sundays and Wednesdays also run `lookahead` (next 14 days).
5. Prepend `runs/log` item `{at, job:"review", note:"5 areas, 7 cards", ok:true}`. Trim each area `log` to the last 60 entries.
