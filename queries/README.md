# Queries

These are the two queries the teams were using. I never change them.

- [`finance_first_appointments.sql`](finance_first_appointments.sql) is Finance's query. It counts EHR
  accounts with a completed initial assessment in September. It uses the data as it stood at Finance's
  month-end close on Oct 3. It gives 369.
- [`marketing_first_appointments.sql`](marketing_first_appointments.sql) is Marketing's query. It
  counts CRM contacts whose first one-to-one visit of any type was in September. It gives 234.

You can run them as they are from the repo folder. They read the raw files in [data](../data).

```
duckdb -f queries/finance_first_appointments.sql
duckdb -f queries/marketing_first_appointments.sql
```

The models in [models/reports/baseline](../models/reports/baseline) rebuild both queries in dbt. A test
checks they still give 369 and 234.
