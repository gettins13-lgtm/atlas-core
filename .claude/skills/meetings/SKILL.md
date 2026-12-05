---
name: meetings
description: Turn meeting recaps (Spinach) into tasks and area notes. Run by the evening sweep. Only creates tasks when runs/config says the old app's Spinach import is off.
---
1. Spinach `list_meetings` since the last `meetings` item in `runs/log` (fallback 24 h), limit 10. For each, `get` the summary and action items.
2. Area: match attendees/title to the areas table (clients by company name).
3. Action items that are Jacob's:
   - If `runs/config.md` says the old app's Spinach import is ON: do not create tasks (it does); only append a one-line summary to the area `log`.
   - If OFF: create tasks (source 'core', label `spinach`), due the day before the next meeting in that series if one is on the calendar, else +3 working days. Check near-duplicates first.
4. Decisions and facts → area `log`. Anything someone else promised Jacob → area `log` as "waiting on <name>: <what>" so chasers can pick it up.
5. Prepend `runs/log` `{job:"meetings", note:"2 recaps, 3 tasks"}`.
