# Marts

The final tables, the ones to count from. They hold ids only: names, birth dates, emails and phone
numbers stay in staging.

Two numbers from the brief's glossary come up below. 1AC is the number of unique clients with a
completed initial assessment, counted on the appointment's start date. 1AB is the number with an
initial assessment booked, counted on the booking date.

Every mart reflects `as_of`, a setting you can pass to `dbt build` to see the data as it stood at a
past moment. It's empty by default, so every row in the files is used.

- **`dim_clients`**: one row per EHR account, with the unique client it belongs to, its status, its CRM
  contacts, and whether it's left out of the numbers and why. Test, staff and deleted accounts are left
  out.
- **`fct_appointments`**: one row per appointment in its current state, with its type and its client.
- **`fct_initial_assessments`**: one row per initial assessment (types 101 and 102), in any status.
  The definition lives in three flags:
  - whether it counts toward 1AC: completed and not deleted, on an account that isn't left out
  - whether it counts toward 1AB: not deleted, on such an account, even if it was later cancelled
  - whether the client is new: type 101, with no completed visit of any type before it, on any of the
    client's accounts

  The other flags let you try the other definition choices as filters.
- **`first_appointments_monthly`**: one row per month in New York time. It has 1AC split into new and
  returning clients, 1AB, how many initial assessments are still waiting for a status, how many
  completed assessments each exclusion removed, whether the month is complete, and the `as_of` the
  build used. The headline number in the main README comes from this table.

Every column, and the tests on it, is described in [_marts__models.yml](_marts__models.yml), with unit
tests in [_marts__unit_tests.yml](_marts__unit_tests.yml). [docs/definition.md](../../docs/definition.md)
explains each choice in the definition.
