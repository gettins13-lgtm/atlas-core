---
name: prep
description: Meeting prep. A short brief for each real meeting today (who, what they want, last emails, open tasks and promises with them). Run by the morning sweep (whole day) and the 12:40 sweep (afternoon only), or when Jacob says "prep my meetings". Core's version of the old app's prep-brief push.
---
Read only; never accept, decline, move or create events. Use the `reader` subagent for mail.
1. Today's events (Outlook `outlook_calendar_search`, Google calendar 16). Keep meetings with at least one other person or a call link. Skip all-day items, focus blocks, gym, flights (trips owns those), and anything already in `today/brief.prep` with the same id.
2. For each (max 6), gather cheaply:
   - attendees → Supabase `people` + last 5 `core_people_log` rows for them (promises Jacob made);
   - the last 3 mail threads with them in 30 days (reader returns: date, who, the ask, anything unanswered);
   - open `tasks` mentioning their name or company;
   - the area's `knowledge` line for that client/company.
3. Write a brief of at most 4 lines: who and why the meeting, what they want / last open thread, what Jacob owes them (promises, unanswered mail, open tasks), one suggested goal for the call. Facts only (CLAUDE.md "No guessing"); unknown → `UNAVAILABLE`.
4. Save into `today/brief.prep` `[{id, time, title, area, lines:[...]}]` (read with `ifVersion`, keep others, sort by time). The portal shows it on Today and Day. No card unless prep needs him before the meeting (e.g. he must send a deck) → one `decide` card.
5. Append one line to the area `log`. Prepend `runs/log` `{job:"prep", note:"3 meetings prepped"}` only when standalone; inside a sweep, add the count to the sweep note.
Client firewall (`rules/scope.md`): a client meeting's brief uses only that client's data.
Old app overlap: the old app still pushes its own prep brief 25-65 min before timed meetings until Jacob OKs switching it off (`runs/config.md`).
