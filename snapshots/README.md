# Snapshots

A snapshot keeps the old versions of rows that a source overwrites. The clients and appointment types
files come as a full copy each time, so a new delivery would wipe out what they used to say. The
snapshots keep that history. They run as part of `dbt build` and are stored in the `main_snapshots`
schema of `one_trusted_number.duckdb`.

- **`snp_ehr_clients`**: every version of every EHR account, built from the raw file with every column
  compared. A version is dated by the extract moment of the delivery it first appeared in, so loading
  the same deliveries always gives the same history. An account dropped from a later delivery gets a
  final version marked deleted. It holds personal data, so it needs the same access limits as the raw
  file.
- **`snp_ehr_appointment_types`**: the same for the appointment types.
- **`snp_first_appointments_monthly`**: each month's numbers as each build recorded them. A month gets a
  new version whenever its numbers change, so the preliminary number at a close and the final one at
  the next close are both kept, even if the definition changes later. A build with `as_of` (a setting
  that rebuilds the data as it stood at a past moment) records nothing.

The two file snapshots can be rebuilt by loading the same deliveries again, in order. The monthly one
can't be rebuilt from the files, so the database needs a backup. The settings and tests are in
[_snapshots.yml](_snapshots.yml).
