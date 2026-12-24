# Analyses

dbt calls a SQL file in this folder an analysis. dbt never runs it on its own and never saves it as a
table. It's a query I run by hand to check something.

## [`check_first_appointments_from_scratch.sql`](check_first_appointments_from_scratch.sql)

This counts the report month again straight from the raw files. It doesn't use any of the models or
macros. I wrote the logic a second time from scratch. So if a model had a bug the two counts wouldn't
match.

It gives three numbers for the month:

- the clients with a completed initial assessment
- how many of them are new clients
- the clients with an initial assessment booked

They should match that month's row in `first_appointments_monthly`.

To run it:

1. Build the project with `dbt build`.
2. Compile it with `dbt compile --select check_first_appointments_from_scratch`. If the build used
   `--vars` then add the same ones here.
3. Run the compiled file from the repo folder:

```
duckdb one_trusted_number.duckdb -f target/compiled/one_trusted_number/analyses/check_first_appointments_from_scratch.sql
```
