# Autonomy (per area, per action)
Levels: `tell` (FYI card only) < `draft` (do the work, Jacob taps) < `act` (do it, log it, no card).
Stored in portal doc `areas/{slug}` field `autonomy`, e.g. `{"tasks":"act","mail":"draft","calendar":"tell","store":"draft","social":"draft"}`.
Defaults when missing: tasks `act` (create, date, reschedule, complete his own tasks; his standing rule), everything else `draft`.
Hard ceiling: anything that sends, posts, publishes, pays, buys, deletes or accepts is never above `draft`, whatever the doc says.
Public-facing ceiling (Jacob, 2026-12-05): anything the public, customers, clients or his audience would see (social, YouTube, Discord, store/product/price changes, customer or client emails and DMs, ads, website copy) is fixed at `draft` in every area, can never be promoted, and its card must show the full content exactly as it would go out.
Promotion is Jacob's call only (he says it, or taps a "promote" decide card). Runs may PROPOSE a promotion as a `decide` card after 10+ approvals in a row with no edits for that area+action; never change `autonomy` themselves.
Every `act` is logged in the area's `log` so he can see what happened.
