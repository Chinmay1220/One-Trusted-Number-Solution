# Marts

These are the final tables. This is what you count from. They only hold ids. Names and birth dates and
contact details stay back in staging.

A model is a SQL file. Each heading below is one of those files. Click it to see the code. dbt
runs the file and saves the result in the database under the same name without the .sql at the
end.

Two numbers from the brief come up a lot. 1AC is how many clients had an initial assessment that was
completed. It's counted on the day the appointment starts. 1AB is how many clients had one booked. It's
counted on the day it was booked.

Every mart uses `as_of`. That's a setting you can pass to `dbt build` to see the data as it was at some
point in the past. It's empty by default so every row gets used.

## [`dim_clients.sql`](dim_clients.sql)

One row per EHR account. It shows which client the account belongs to. It shows its status and its CRM
contacts too. It also says if the account is left out of the numbers and why. Test accounts and staff
accounts and deleted accounts are left out.

## [`fct_appointments.sql`](fct_appointments.sql)

One row per appointment in its current state. It has the type and the client.

## [`fct_initial_assessments.sql`](fct_initial_assessments.sql)

One row per initial assessment. That means types 101 and 102 in any status.

The definition lives in three flags here:

- Does it count toward 1AC? Yes if it was completed and not deleted and the account isn't left out.
- Does it count toward 1AB? Yes if it wasn't deleted and the account isn't left out. A booking still
  counts if it got cancelled later.
- Is the client new? Yes if it's type 101 and the client had no completed visit of any kind before it.
  That covers all of the client's accounts.

The other flags let you try the other choices in the definition.

## [`first_appointments_monthly.sql`](first_appointments_monthly.sql)

One row per month in New York time. This is where the headline number comes from.

For each month you get:

- 1AC split into new and returning clients
- 1AB
- how many initial assessments are still waiting for a status
- how many completed assessments each exclusion took out
- whether the month is complete
- the `as_of` the build used

## Unit tests

The unit tests are in the YAML file [_marts__unit_tests.yml](_marts__unit_tests.yml). Each one gives a
model a few made-up rows and checks what comes back. They never read or change the real data. If one
fails dbt skips the model and everything built on it.

There are three here. Each one starts with the test's name in that file.

- `initial_assessments_count_and_new_client_rules` tests
  [`fct_initial_assessments.sql`](fct_initial_assessments.sql). A completed assessment counts toward
  1AC unless the account is a test or staff or deleted account. A deleted appointment doesn't count
  either. A No-Show still counts as booked for 1AB. A client is new only if it's type 101 and they had
  no completed visit of any kind before it. That includes any visit on their other accounts. Even a
  group session. So a client's second assessment isn't new. And type 102 is never new.
- `monthly_counts_people_once_on_the_right_dates` tests
  [`first_appointments_monthly.sql`](first_appointments_monthly.sql). 1AC goes in the month of the
  start and 1AB in the month of the booking. A client with assessments on two accounts in the same month
  counts once. Assessments that are left out don't count but they still get reported. An assessment
  still waiting for a status gets reported and counts as booked. A month with nothing in it still shows
  up. A month that hadn't ended by the extract is marked as not complete.
- `clients_crm_contacts_and_deletions_as_of_close` tests [`dim_clients.sql`](dim_clients.sql) with
  `as_of` set to Finance's close. An account with two CRM contacts keeps both but stays one account. A
  deleted contact doesn't count. A contact on one of a client's accounts covers the whole client. An
  account deleted after the close is still active at the close. One deleted before the close is left
  out. Test and staff accounts are left out and the reason is kept.

The intermediate folder has four more. That's seven in all.

The columns and their tests are in the YAML file [_marts__models.yml](_marts__models.yml).
[docs/definition.md](../../docs/definition.md) explains each choice in the definition.
