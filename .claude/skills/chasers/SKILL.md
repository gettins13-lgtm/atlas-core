---
name: chasers
description: Daily follow-ups: replies Jacob is waiting on, replies he owes, promises in his sent mail, unanswered invites. Run once a day by the morning sweep.
---
One pass a day (skip if `runs/log` already has a `chasers` item today). Use the `reader` subagent for the mail reading.
1. **Waiting on them:** threads Jacob sent 3-10 days ago (Gmail `in:sent newer_than:10d older_than:3d`, Outlook sent items same window, limit 30 each) with no reply since. Skip newsletters, receipts, one-word thanks, and any thread that already has an open task labelled `waiting` (the old app makes those). For each real one (max 5): save a short chase draft in that mailbox and write a `draft` card: title "Chase <first name>, drafted", ask "Send this nudge?", why "No reply in N days."
2. **Owed by him:** inbound threads from real people 2-7 days old where his reply is the last thing missing and no draft exists → `draft` card "Reply to <name>, drafted" (max 5). Clients first.
3. **Promises:** his own sent mail in the last 2 days that commits him ("I'll send", "will get back", "by Friday") → a task with the date he gave (check for a near-duplicate first). No card; log it in the area `log`.
4. **Invites:** calendar invites in the next 14 days he hasn't answered → one `decide` card listing them, ask "Accept these?". Core never answers invites itself.
5. Prepend `runs/log` `{job:"chasers", note:"2 chases, 1 owed, 1 promise"}`.
