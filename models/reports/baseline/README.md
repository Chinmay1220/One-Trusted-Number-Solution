# Baselines

These two models are the teams' original queries rebuilt in dbt exactly as written. They read the raw
files on purpose and not my staging models. That way they make the same mistakes the originals make.

- [`baseline_finance_clients.sql`](baseline_finance_clients.sql) is Finance's query. It has one row
  for each EHR account it counts.
- [`baseline_marketing_contacts.sql`](baseline_marketing_contacts.sql) is Marketing's query. It has
  one row for each CRM contact it counts.

So the row counts are the teams' numbers. A
[test](../../../tests/assert_baselines_reproduce_original_queries.sql) checks they're still 369 and
234. Both bridges start from here.

[`_baseline__models.yml`](_baseline__models.yml) has the columns and their tests. There's more in the
[reports README](../README.md#the-baselines).
