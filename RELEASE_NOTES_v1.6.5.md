# NoorUp v1.6.5 (versionCode 25) — Production Release Notes

Paste the matching language block into Google Play Console. Both descriptions
are below the 500-character Play release-note limit.

Play already has versionCode 24 (1.6.4), so this build uses 25.

## EN — What's new in 1.6.5

The Qada Ledger now syncs with the Consistency Timeline. Marking a missed prayer as made up completes it on the day it was owed, so the timeline counts it and both screens always agree. The timeline also shows every date without gaps, including days you never recorded.

## BN — ১.৬.৫-এ নতুন কী

কাজা খাতা এখন ধারাবাহিকতা টাইমলাইনের সঙ্গে মেলে। বাকি নামাজ আদায় হিসেবে চিহ্নিত করলে সেটি যে দিনের কাজা ছিল সেই দিনেই আদায় হিসেবে দেখায়, তাই টাইমলাইনে তা গণনাও হয় এবং দুই স্ক্রিনের হিসাব একই থাকে। টাইমলাইনে এখন প্রতিটি তারিখ দেখায়, কোনো ফাঁক নেই—রেকর্ড না করা দিনগুলোসহ।

## Included changes

### Fixes
- **Consistency Timeline skipped whole dates.** The list was built only from days that already had a `user_has_logged_*` flag plus a cached `prayer_record_*_completed` count, so any day without both disappeared — which is why two untouched days in a row left no rows at all. It now walks one calendar date at a time from the tracking start date (falling back to the earliest record, capped at 365 days) through today, and today is always present. Counts are read from the same `prayer_habit_*` flags the indicators and the Crescent Journey use, so a row can no longer disagree with its own ✓/✕ marks.
- **Marking a Qada done changed nothing on the timeline.** `fulfillQada()` only edited per-prayer counters (`qada_count_*`, `qada_manual_offset_*`, `qada_made_up_*`); it never wrote a prayer record, so the day being made up stayed at 0/5 and "Pending Qada" drifted away from the timeline. The ledger has no dates, so a fulfillment could not be attached to any day. Fulfillment now marks the **oldest owed date** for that prayer through the normal write path, so the timeline, streak, home widget and Journey all see it, and the pending count drops on its own.
- **"Add to Qada" was overwritten.** The banner wrote `qada_count_*` directly and the next ledger sync replaced it with `automatic + offset`, silently losing the transfer (and double-counting prayers that were already owed). The derived ledger already counts those days, so the action now only acknowledges the day.
- **Overall Prayer Health was mislabelled.** The 7-day figure summed the entire history list. It now uses the seven completed days ending yesterday, matching the Journey rule that today is not scored yet.
- **Manual adjustments could drift.** Recalculating the ledger now leaves user-entered offsets untouched, so editing an old day no longer moves a manual count.

### Improvements
- **Made-up prayers are visible as such.** A completed Qada shows as ✓ on the date it was owed with a gold "Qada made up: …" line, so a late prayer is counted without being passed off as on-time. Un-ticking it removes the tag and its fulfilled credit, so the totals cannot drift.

### Good to know
- No data migration is needed. Existing records are read as they already are; the timeline simply stops hiding dates.
- Fulfilled counts recorded before this version were counter-only and stay as numbers; every fulfillment from now on is attached to a date and appears on that row.
- Build the AAB from this version (`versionCode` 25); the 24 build is already used.
- Tests added: no date gaps in the timeline spine, and fulfilling a Qada completes the owed date while pending drops and fulfilled rises.
