---
name: closeout
description: Auto check-off. Closes tasks and cards that Jacob has already done, using evidence (sent mail, replies, calendar). Run by every sweep, or when Jacob says "clear what I've done".
---
Jacob (2026-12-06): "how to get tasks to auto check off, like my email to Mike and Jake, I sent that email so it should come off the list."
Completing a task is reversible, so this acts without asking, but only on clear evidence, and it always says what it closed.

1. **Candidates (cheap, one query each):**
   - Open tasks (`completed_at is null`, `recur is null`, not `source='habit'`) due within the last 21 days through the next 3, whose text is a message-type action: email, reply, send, respond, follow up, chase, invoice, confirm, RSVP, text, message, DM. Max 40.
   - Open portal cards with a `draft` (kind `draft`), any age.
2. **Evidence (one `reader` subagent pass, Haiku):** for each candidate, look in Sent mail of BOTH mailboxes (Gmail `in:sent`, Outlook sent items / `recipient` search) since the task's creation (or the card's `at`, minus 1 day). It counts as done only if a sent message:
   - goes to the person or address the task/card names (draft `to` addresses win), AND
   - matches the subject or the ask (same thread as the drafted reply, or the same topic in his own words).
   For "invoice X": a sent mail to X with an invoice attached or "invoice" in the subject. For "confirm/RSVP": a sent reply or an accepted calendar invite.
   Not evidence: a draft still sitting in Drafts, a reply FROM the other person, a mail only CC'ing them about something else.
3. **Act, only on clear matches:**
   - Task: `update tasks set completed_at=now(), description = coalesce(description,'') || E'\n\n— Atlas — closed <date>: sent "<subject>" to <who> on <date>' where id=... and completed_at is null`.
   - Card: set `status: "done"`, append reply `{by:"atlas", text:"You sent it <day time>, so I closed this."}`.
   - Unsure (right person, unclear topic): leave it open. At most one `decide` card per run listing them: "Done with these?", with `apply` = the task ids to complete.
4. Add one line to the area `log` per closed item, and a brief line for the next brief: "Closed for you: Email Mike and Jake (sent Sat 4:09 PM)". Prepend `runs/log` `{job:"closeout", note:"closed 2 tasks, 1 card"}`. Nothing found: no log line beyond the sweep's own.

Old app overlap: its reaper may close the same tasks; every update is guarded by `completed_at is null`, so nothing doubles.
