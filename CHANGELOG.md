# CHANGELOG

All notable changes to CordwainerOS will be noted here. I try to keep this updated.

---

## [2.4.1] - 2026-05-02

- Fixed a regression in the hide lot reconciliation screen that was doubling vegetable-tanned inventory counts after a partial receipt (#1337). No idea how this survived testing.
- Lead-time estimator now correctly accounts for cure time on chrome-tan hides when a commission is flagged as rush — previously it was just ignoring that entirely and giving customers wildly optimistic dates
- Minor fixes

---

## [2.4.0] - 2026-03-18

- Overhauled the customer-facing order portal status page to show per-stage progress (measurement → lasted → stitched → finishing → ready). Customers can now see where their $900 is at without emailing you
- Commission workflow now supports splitting a single hide lot across multiple concurrent orders with proper reservation locking so you don't promise leather you don't have (#892)
- Added bulk last measurement import via CSV for shops migrating off spreadsheets — handles the weird foot width notation inconsistencies I kept seeing in the wild
- Performance improvements

---

## [2.3.2] - 2026-02-01

- Fixed final fitting appointment reminders not firing when an order was marked complete on a Friday. Embarrassing bug, sorry (#441)
- Tannage notes field now persists correctly when editing an existing hide lot record instead of silently reverting on save

---

## [2.3.0] - 2025-09-14

- Initial release of the lead-time estimation engine. It pulls from your historical commission completion data and gives you an actual defensible number to tell customers instead of "probably 12 weeks?" — this was the whole reason I started this project honestly
- Leather inventory now tracks by hide lot *and* tannage type as separate dimensions, which matters more than I expected once you're juggling four different suppliers
- Added email notification hooks for order status transitions; SMTP config lives in Settings now, not a config file buried somewhere