# Reports

These models explain the number and check it. You don't count from them.

A model is a SQL file. Each name below is one of those files. Click it to see the code. dbt runs the
file and saves the result in the database under the same name without the .sql at the end.

## The baselines

[`baseline_finance_clients.sql`](baseline/baseline_finance_clients.sql) and
[`baseline_marketing_contacts.sql`](baseline/baseline_marketing_contacts.sql) are the two teams'
queries. I rebuilt them in dbt and kept their logic exactly the same. They read the raw files on purpose
just like the queries do. There's one row for each account or contact a query counts. So the row count
is that team's number. Each bridge starts from one of these.

## The reconciliation

The bridge goes from each team's number to the trusted number. Each step is one difference. The bug
fixes come first. Then the definition choices. Then for Finance only the things that changed after its
close.

- [`rpt_reconciliation_steps.sql`](reconciliation/rpt_reconciliation_steps.sql) lists the steps in
  order. It says what each step changes and what kind of change it is. It also says what it counts.
- [`rpt_reconciliation_populations.sql`](reconciliation/rpt_reconciliation_populations.sql) shows who
  is counted after each step. Depending on the step that's CRM contacts or EHR accounts or unique
  clients.
- [`rpt_reconciliation_changes.sql`](reconciliation/rpt_reconciliation_changes.sql) shows who each step
  adds or removes by id.
- [`rpt_reconciliation.sql`](reconciliation/rpt_reconciliation.sql) is the bridge itself. For each step
  you see how many it adds and removes and the count after it.

## The rest

- [`rpt_definition_options.sql`](rpt_definition_options.sql) shows what the report month's number would
  be under each other choice in the definition. The report month is September unless you change it. It
  changes one choice at a time. So you can see what each choice is worth.
- [`rpt_monthly_comparison.sql`](rpt_monthly_comparison.sql) runs every month through both teams'
  queries and through my definition. It shows my number at the close and at the next close and with
  every row. You can see if September's gap is normal and how much a month moves after its close.
- [`rpt_data_quality.sql`](rpt_data_quality.sql) has one row for each known problem in the five files.
  It says how many records each one hits and whether it can change the number. It also says how the
  models handle it and what to fix at the source. And it names the tests that watch it. It reads the raw
  appointments file too. That's how it counts the exact copies staging removes.

The columns and their tests are in the YAML files [_reports__models.yml](_reports__models.yml) and
[baseline/_baseline__models.yml](baseline/_baseline__models.yml) and
[reconciliation/_reconciliation__models.yml](reconciliation/_reconciliation__models.yml).
[docs/reconciliation.md](../../docs/reconciliation.md) walks through both bridges step by step.
