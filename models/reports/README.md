# Reports

These models explain and check the number. They aren't meant to count from.

## Baselines (`baseline/`)

- **`baseline_finance_clients`** and **`baseline_marketing_contacts`**: the two teams' original
  queries, rebuilt in dbt with their logic unchanged. They read the raw files directly, on purpose,
  just like the queries. There's one row per account or contact counted, so their row counts are the
  teams' numbers, and each one is where its team's bridge starts.

## Reconciliation (`reconciliation/`)

The bridge from each team's number to the trusted number, one step per difference. Bug fixes come
first, then definition choices, then, for Finance, what changed after its close.

- **`rpt_reconciliation_steps`**: the steps of both bridges in order: what each one changes, what kind
  of change it is, and what it counts.
- **`rpt_reconciliation_populations`**: who is counted after each step, whether that's CRM contacts,
  EHR accounts or unique clients.
- **`rpt_reconciliation_changes`**: who each step adds or removes, by id.
- **`rpt_reconciliation`**: the two bridges, with how many each step adds and removes and the count
  after it.

## The rest

- **`rpt_definition_options`**: the report month's number under each of the other definition choices,
  changing one choice at a time, so you can see what each choice is worth.
- **`rpt_monthly_comparison`**: every month under both original queries and under my definition, at the
  month's close, at the next close and with every row. It shows whether September's gap is typical and
  how much each month moves after its close.
- **`rpt_data_quality`**: one row per known problem in the five files. For each, it gives how many
  records it affects, whether it can change the number, how the models handle it, the fix to ask for at
  the source, and the tests that watch it. It also reads the raw appointments file, to count the exact
  copies that staging removes.

Every column, and the tests on it, is described in [_reports__models.yml](_reports__models.yml),
[baseline/_baseline__models.yml](baseline/_baseline__models.yml) and
[reconciliation/_reconciliation__models.yml](reconciliation/_reconciliation__models.yml).
[docs/reconciliation.md](../../docs/reconciliation.md) goes through both bridges step by step.
