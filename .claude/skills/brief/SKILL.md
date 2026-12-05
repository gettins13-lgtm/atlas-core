---
name: brief
description: Write today's brief to the portal. Run at the end of the morning sweep or when Jacob says "brief me".
---
Inputs (cheap): project notes from the last 24 h (`core_handoff` direction to_atlas, status seen, `at > now()-interval '24 hours'`, titles only), today's and overdue open tasks from Supabase (limit 80; P1s and timed first), today's calendar (Outlook + Google 16), the open cards count, each `areas/{slug}` first line.
Write `today/brief` (set): `date` (New York, YYYY-MM-DD), `headline` = the one thing that matters most today in one sentence, `top` = 3 next moves (each "verb + object + why now", under 15 words), `areas` = one line per area that has something today (skip quiet areas), `at`.
Also fix obvious day overload: if more than ~8 untimed tasks are due today, move the lowest-priority untimed non-P1 ones to the next lighter weekday (never into an away window) and say so in one `fyi` card.
**Run health:** compare `runs/log` for the last 24 h with the schedule in `runs/config.md`. If a run is missing or has `ok:false`, add `areas.system` = "Missed: <job> at <time>" (or the failure) and put it first in `top` only if two or more were missed. If the same run was missed 2 days running, write a `decide` card in area `personal` titled "Atlas run keeps failing: <job>".
No fluff, no greetings. The portal can read the brief aloud, so write it to be heard.
