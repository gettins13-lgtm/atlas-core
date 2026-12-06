---
name: people
description: People timeline. Links each person to their company, area and deals, and keeps a per-person history including what Jacob promised them. Run by the evening sweep, or when Jacob asks "what's going on with <name>".
---
Entities live in Supabase `people` (the old app's table: name, aliases, org, role, project, emails, domains, last_contact_at). Timeline in `core_people_log` (person_id, person, org, area, kind mail|meeting|promise|deal|note|call, text, ref, due, done_at). Client firewall (rules/scope.md): every row has an area; client rows never show on personal/brand cards.
1. **Since the last `people` run** (first run 7 days), cheap sources only, via the `reader` subagent: subjects + senders of mail Jacob SENT and replied to (both mailboxes), today's meetings (Outlook), `meetings` and `chasers` area-log lines, `core_handoff` titles. It returns `{person, email, org, area, kind, one-line text, ref, due?}`.
2. **Match** by email, then alias, then name + org; create a `people` row only for a real person he has written to twice (`source='core'`, `confirmed=false`). Update `last_contact_at`. Insert timeline rows (skip a same-person same-ref duplicate). Promises from `chasers` step 3 go in as `kind:'promise'` with `due`; when closeout or the sweep completes the matching task, set `done_at`.
3. **Deals:** a thread about money with a client/sponsor/brand (quote, rate, invoice, contract, renewal) → `kind:'deal'` row with the amount if stated (else UNAVAILABLE).
4. **Asked "what's going on with X"** (dump/question): answer from `people` + the last 10 timeline rows + open tasks mentioning them: who they are, company, last contact, open promises (overdue first), deals. One `fyi` card or the chat answer.
5. **Promises overdue** 2+ days → feed the brief's accountability list (brief step "Still undone"). No card of its own.
6. Prepend `runs/log` `{job:"people", note:"14 rows, 2 promises open"}`.
