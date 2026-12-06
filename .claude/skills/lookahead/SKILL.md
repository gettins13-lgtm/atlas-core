---
name: lookahead
description: 14-day look-ahead. Spots what's coming that needs work before it lands (trips, events, deadlines, birthdays, game nights, renewals) and makes the prep tasks now. Run by the nightly review on Sundays and Wednesdays, or when Jacob says "what's coming up". Core's version of the old app's foresight.
---
Never create calendar events. Tasks and one card only.
1. Read the next 14 days: Outlook + Google 16 calendars, Supabase `tasks` with due_date in range, `money/ledger.bills` due in range, `trips/*`.
2. For each item that needs lead time (travel, event announcing, a client deadline, a gift/birthday, a form or fee, a big delivery), check there is an open prep task. Missing → create it (source 'core', area project, due = sensible lead time, P2/P3; check for near-duplicates first; nothing inside away windows).
3. Clashes (two things at once, a task inside a flight window, back-to-back travel) → one `decide` card per clash.
4. Write `week/review.ahead` `[{date, what, ready: yes|no, task_id?}]` (read with `ifVersion`) so the portal and brief can show it. At most one `fyi` card "Next 2 weeks: N things, M not ready" when M ≥ 2, body = the list.
5. Append to touched area `log`s; prepend `runs/log` `{job:"lookahead", note:"9 ahead, 2 tasks made"}`.
