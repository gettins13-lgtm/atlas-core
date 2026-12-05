---
name: fuel
description: Fuel and health agent. One plain line a day on food, training, sleep and recovery, plus a weekly trend on Sundays. Run by day-start (daily line) and weekly-review (trend), or when Jacob says "how am I doing".
---
Read-only on health data. SQL only (Supabase `execute_sql`), no mail, no web. Cheap: one query per mode.
Not medical advice: describe numbers and habits, never diagnose. A worrying number (resting HR up 8+ over the 14-day average for 3 days, SpO2 dips, weight change over 3 lb in a week) gets a plain "worth keeping an eye on", never alarm.

**Daily line** (yesterday vs target, today's readiness). One query joining, for yesterday and today (New York dates):
- `food_entries` sums by `local_date` (kcal, protein_g) vs `nutrition_targets` (latest `effective_from` ≤ date; `day_type` 'training' if a `workout_sessions` row or `hc_workouts`/`whoop_workouts` row exists that day, else 'rest').
- `workout_sessions` (completed, effort, pain_flags) for yesterday.
- `whoop_daily_summary` today (readiness, sleep_min, hrv_rmssd_ms, resting_hr), falling back to `hc_daily`.
Return ONE line, max ~20 words, e.g. "Yesterday 2,140 kcal / 168 g protein (target 2,300 / 180). Slept 6h40, readiness 71: normal training day." If yesterday has no food logged, say "No food logged yesterday" (no nagging beyond that). Pain flags → add "knee flagged, go easy".
day-start puts this line in `today/brief.areas.personal`. No card unless something is worth keeping an eye on (then one `fyi` card, area personal).

**Weekly trend** (Sundays, from weekly-review). Last 7 days vs the 7 before:
- avg kcal and protein vs target, days logged
- workouts done vs planned (`workout_sessions`), pain flags
- avg sleep, HRV, resting HR, readiness
- weight/waist from `body_checkins` (latest vs 7 days earlier), else `hc_daily.weight_lb`
Return 3 short lines: what went well, what slipped, one thing to try this week. weekly-review puts them in its Personal section. Append one line to `areas/personal.log` `{by:"fuel", what:"week: ..."}`.

Old app overlap: its FUEL tab and coach keep running (coach is API-billed; see runs/config.md). This skill only writes the brief line and the weekly trend; it never writes food, targets or workouts (sort logs those from dumps).
