# Docs

These are the write-ups. Most of the deliverables from the brief are here.

- [`brief.md`](brief.md) is the original brief word for word.
- [`definition.md`](definition.md) is the definition I recommend. It goes through every choice behind
  it and what each one does to the number.
- [`reconciliation.md`](reconciliation.md) goes step by step from each team's number to the trusted
  one.
- [`note_to_finance_lead.md`](note_to_finance_lead.md) is the half-page note to the finance lead.
- [`next_steps.md`](next_steps.md) is what I'd do next.
- [`data_issues.md`](data_issues.md) lists the known problems in the files and how I handle each one.
- [`production.md`](production.md) is how I'd load the feeds incrementally in production. The main
  README has a shorter version.
- [`how_it_is_built.md`](how_it_is_built.md) is how the dbt project fits together.

A test checks the tables of numbers in four of these files against the models on every build. It's
[`assert_write_ups_quote_the_models.sql`](../tests/assert_write_ups_quote_the_models.sql). If a number
goes stale the build fails and points to the row.
