---
name: day-start
description: Morning set-up of Jacob's day (the old app's 5am maintenance). Run by the morning sweep before the brief.
---
Cheap, idempotent, safe to run while the old app still runs its own maintenance. Check `runs/config.md` "Old app overlap" first.
1. **Roll overdue.** `update tasks set due_date=<today NY> where completed_at is null and due_date < <today> and due_datetime is null and priority < 4 and recur is null and source <> 'habit' returning id, content` (untimed, non-P1). Timed or P1 overdue are NOT moved: list them for the brief as "needs a decision".
2. **Away days.** If today is an away window (a flight on the calendar), move untimed non-P1 tasks dated today to the next home day and say so in the brief.
3. **Stacked day.** More than ~6 dated tasks or > 5 h of task minutes today → one `decide` card: "Today is overloaded", ask "Move these 3 to Thursday?", detail lists them with the exact new dates as `apply`.
4. **Meetings today** (Outlook + Google 16): for each real meeting with other people, a 3-line prep (who, last thread with them, open tasks for that client) into the brief's `areas` line for that area. No pushes, no calendar writes.
5. **Packages:** Gmail/Outlook search `newer_than:3d (out for delivery OR arriving today OR delivered OR "has shipped")`, limit 10, skip his own store's order mail. Arriving today → one brief line. Needs a signature → a task for today.
6. **Plan the day** (place tasks into time slots) ONLY when `runs/config.md` says the old app's auto-plan is off. Until then the old app plans.
7. **Fuel line:** run the `fuel` skill (daily line) and put its line in the brief's `areas.personal`.
Return a few lines for the brief: rolled N, needs-decision list, meetings prep, packages.
