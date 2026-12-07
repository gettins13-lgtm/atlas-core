---
name: wrap
description: Evening wrap: what got done, what slipped, tomorrow's top 3, and the food day. Run by the "Core: evening wrap" schedule.
---
Cheap. No pushes. Writes to the portal only.
0. Add the `wrap` item to portal `runs/now` (CLAUDE.md); remove it at step 5.
1. Supabase: tasks completed today (count + top 5 titles), tasks due today still open, tomorrow's dated tasks and timed items, tomorrow's calendar (Outlook + Google 16).
2. Food: `select round(sum(kcal)) kcal, round(sum(protein_g)) p from food_entries where local_date=<today>`; targets from `nutrition_targets` (latest `effective_from` ≤ today; `day_type` training if a workout was logged today, else rest). WHOOP: today's `whoop_daily_summary` recovery if a row exists.
3. Slipped items: for each open task due today, pick tomorrow or the next free day (respect away windows) and write ONE `decide` card "Move 4 tasks to tomorrow?" with the dates as `apply`. Do not move them yourself.
4. Write `today/brief` field `wrap` = {at, done:N, slipped:N, food:"1,850 kcal · 160g protein (target 2,200 · 180)", tomorrow:[3 lines]}. The morning brief replaces it.
5. Prepend `runs/log` `{job:"wrap", note:"9 done, 3 slipped"}`. Final reply "Nothing new." unless something for tomorrow morning is urgent (rules/notify.md).
