# Snapshots

A snapshot keeps the old versions of rows. The clients file and the appointment types file come as a
full copy every time. So a new delivery would wipe out what they said before. The snapshots hold on to
that history.

Each snapshot is set up in a SQL file. Each heading below is one of those files. Click it to see the
code. dbt runs them as part of `dbt build`. It keeps the history in a table with the same name without
the .sql at the end. Those tables live in the `main_snapshots` schema in `one_trusted_number.duckdb`.

## [`snp_ehr_clients.sql`](snp_ehr_clients.sql)

Every version of every EHR account. It's built from the raw file and compares every column. Each version
is dated by the extract of the delivery it first showed up in. So the same deliveries always give the
same history. If an account drops out of a later delivery it gets a last version marked as deleted.

This one holds personal data. It needs the same access limits as the raw file.

## [`snp_ehr_appointment_types.sql`](snp_ehr_appointment_types.sql)

The same thing for the appointment types.

## [`snp_first_appointments_monthly.sql`](snp_first_appointments_monthly.sql)

Each month's numbers as each build recorded them. A month gets a new version whenever its numbers
change. So you keep the early number from the close and the final one from the next close. That's true
even if the definition changes later.

A build with `as_of` doesn't record anything here. `as_of` is a setting that rebuilds the data as it was
at some point in the past.

The two file snapshots can be rebuilt. You just load the same deliveries again in order. The monthly one
can't be rebuilt from the files. So the database needs a backup. The settings and tests are in the YAML
file [_snapshots.yml](_snapshots.yml).
