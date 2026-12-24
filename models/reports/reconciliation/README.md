# Reconciliation

These four models build the two bridges. One goes from Finance's 369 to the trusted number. The other
goes from Marketing's 234.

- [`rpt_reconciliation_steps.sql`](rpt_reconciliation_steps.sql) lists the steps of both bridges in
  order.
- [`rpt_reconciliation_populations.sql`](rpt_reconciliation_populations.sql) has who is counted after
  each step.
- [`rpt_reconciliation_changes.sql`](rpt_reconciliation_changes.sql) has who each step adds or
  removes.
- [`rpt_reconciliation.sql`](rpt_reconciliation.sql) puts it all together. It has the count after each
  step.

A [test](../../../tests/assert_reconciliation_bridges_hold.sql) checks that every step adds up and that
both bridges end at the same number.

[`_reconciliation__models.yml`](_reconciliation__models.yml) has the columns and their tests. The
written version is [docs/reconciliation.md](../../../docs/reconciliation.md). There's more in the
[reports README](../README.md#the-reconciliation).
