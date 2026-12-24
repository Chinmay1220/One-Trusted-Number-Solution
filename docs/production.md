# Loading the feeds incrementally in production

Right now every build reads the whole files, which is quick at this size. In production each feed would
land in a raw table as it arrives, and each model would only process what's new.

## Keep every delivery

Each file gets saved exactly as it arrived, in a dated folder such as `landing/ehr_clients/2026-12-01/`,
and nothing is ever overwritten. Once it's loaded and the build has passed, the folder moves to
`archive/` instead of being deleted. The archive shows what each source sent and when, and replaying it
in order rebuilds the history of the files. It holds personal data, so it needs access limits and a
rule for how long files are kept. Here the five files in `data/` are the first delivery. They stay where
they are because the brief's queries read them from there.

## How I'd load each feed

| Feed | What arrives | How I'd load it |
|---|---|---|
| `ehr_appointments` | An append-only load log | Append rows by `_loaded_at`, re-reading a short window so rows that commit late aren't missed, and skip exact duplicates by a row hash. Then rebuild the history only for appointments that got a new row, replacing all their versions (delete+insert on `appointment_id`), because a new row can end the previous version or turn out to be late. The current state follows, merged on `appointment_id`. |
| `ehr_clients` | A full snapshot each time. Its `updated_at` can't be trusted: it only repeats the created, archived or deleted time | **Built:** `snp_ehr_clients`, a snapshot of the raw file with every column compared, keyed on `id`, so each account keeps its history. An account dropped from a delivery gets a final version marked deleted. Person matching reruns on the current versions; it's cheap, and decisions in the seed carry over. |
| `ehr_appointment_types` | A small lookup | Rebuilt in full on each load. **Built:** `snp_ehr_appointment_types` keeps the history of each type's name, category and billable flag. |
| CRM contacts | A full export, then exports of contacts created or updated since | Land each export as delivered, tagged with its file and date. Staging maps every export's columns to one contract (`ehr_patient_id` becomes `ehr_client_id`) and enforces it, so a renamed or missing column stops the load instead of silently losing links. Merge into current contacts on `id`: the latest `updated_at` wins, and a tie goes to the later export. |
| Month-end numbers | Built from the above | **Built:** `snp_first_appointments_monthly` records each month's numbers whenever a build changes them, so the preliminary number at the close and the final one at the next close are both kept, as reported. In production a build runs at each close. |

## The snapshots

The file snapshots date each version by the delivery's extract moment (`extract_at`), not by when dbt
ran, so the same deliveries always give the same history. A file snapshot only runs after its staging
checks pass, and it refuses a changed delivery that doesn't come with a later `extract_at`. The monthly
snapshot is dated by the build that recorded it, because a change of definition changes the numbers
without any new delivery. It waits for the file snapshots, and a build with `as_of` records nothing.
It's the one table that can't be rebuilt from the files, so production needs it backed up. Here every
snapshot lives in the local database file, and deleting the file starts the history again.

## Running it

Nobody runs `dbt build` by hand. Three things start it:

- **A new file landing.** The upload triggers the run, through an event from the storage bucket or a
  file sensor in the scheduler. Airflow, Dagster or a dbt Cloud job would all do. The run saves the file
  in its dated folder, then runs `dbt build`, which takes the snapshots and processes only what's new.
  If a test fails, dbt skips everything that depends on it, the run is marked failed and the owner gets
  an alert.
- **A daily schedule.** This is a backup run in case a trigger gets missed. Source freshness checks on
  `_loaded_at` and the CRM's `updated_at` catch a feed that stops, and the known-issue tests alert a
  named owner when a problem grows.
- **A code change.** Continuous integration runs on every pull request in GitHub Actions. It installs
  the pinned packages, runs `dbt deps`, then runs `dbt build` in a separate CI schema on a copy of the
  data. A pull request can only be merged when every test passes. Once the data is in a warehouse, CI
  can build just the changed models and what depends on them, with dbt's `state:modified+` selector.

Because the history keeps every version with the time it was valid, the state at any past moment can
still be rebuilt with `as_of`.
