---
name: sort
description: Sort new brain dumps from the portal into tasks, list items, ideas and notes in the right area. Run by the "Core: sort dumps" schedule or when Jacob says "sort my dumps".
---
1. `db_query` collection `dumps` where status == "new", limit 50. If none: append a one-line run log ("sort: nothing new") only if the last log item is not already that, and stop. No other reads.
2. If a dump has `photos`, look at each with `read_asset` (slug from config, the asset id; max_bytes 4194304). Treat the photo as part of the dump: a receipt (log the expense line as a task note or Personal list item), a part or product (identify it, add specs/links to the task description), a whiteboard or handwritten list (transcribe it into items), a document or letter (pull the dates, amounts, who to reply to). Put the asset id in the created task's description as `photo: <id>` so it can be found again. Text like "(photo)" alone means: work out what Jacob wants from the image.
3. For each dump, split it into items (one dump can hold several). For each item decide area (CLAUDE.md table) and kind:
   - **task**: something Jacob must do. Insert into Supabase `tasks` (source 'core', project from the area, priority 2 unless urgent words, due_date if a date is said or implied, else none; 15 min default; duration if he says one). Check for a near-duplicate open task first (one `ilike` query on 3-4 key words).
   - **list item** (groceries, wants, needs, buy): task in project Personal with label `list:<name>` e.g. `list:groceries`, no due date.
   - **idea**: run the `idea-check` skill on it and write an `idea` card.
   - **note/fact** about a person, preference or rule: append to the area's `areas/{slug}.log` (`{at, by:"sort", what}`); the nightly review folds it into `knowledge`.
   - **question/ask of Atlas** ("find out", "look up", "draft"): do it now if it takes a couple of tool calls, and post the result as a card; otherwise make a task.
   - **complaint/frustration**: treat as a request to change how Core works; write a `decide` card proposing the change.
4. Update each dump: status "sorted", `area`, `result` (one short line: what was created). Errors: status "error" with the reason.
5. Prepend one item to `runs/log`: `{at, job:"sort", note:"3 dumps → 4 tasks, 1 idea"}` (keep 30).
