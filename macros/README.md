# Macros

A macro is a small piece of SQL with a name. The models call it instead of writing the same SQL again.
So each rule lives in one place.

- [`timestamps.sql`](timestamps.sql) reads the EHR's time format. It turns times into New York dates
  and months. It also handles the `as_of` cut-off. That's the setting that rebuilds the numbers as they
  stood at a past moment.
- [`phones.sql`](phones.sql) puts phone numbers into one format. That's +1 and then 10 digits. It also
  splits off any extension.
- [`snapshots.sql`](snapshots.sql) has helpers for the snapshots. One dates each version by the
  delivery it came from and not by today's date. Another stops a snapshot when changed files come in
  without a later extract date. The rest pick the columns the monthly snapshot compares and find where
  a snapshot and the latest data disagree.

Two tests try the tricky cases.
[`assert_report_dates_use_new_york_time.sql`](../tests/assert_report_dates_use_new_york_time.sql)
checks the time helpers.
[`assert_phone_numbers_normalize.sql`](../tests/assert_phone_numbers_normalize.sql) checks the phone
helpers.
