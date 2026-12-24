# Intermediate models

This layer sits between the clean files and the final tables. It works out three things. What state
each appointment is really in. What each CRM contact looks like now. And which accounts belong to the
same client.

A model is a SQL file. Each heading below is one of those files. Click it to see the code. dbt
runs the file and saves the result in the database under the same name without the .sql at the
end.

Some of these models use `as_of`. That's a setting you can pass to `dbt build` to see the data as it was
at some point in the past. It's empty by default so every row gets used.

## [`int_appointments__history.sql`](int_appointments__history.sql)

This has every version of every appointment and when each one was current.

Each version records one stage. The appointment was booked or it got a status or it was deleted. Rows
land minutes to hours after the event. So sometimes an older stage shows up after a newer one. A
booking row can land after the status. A status can land after the deletion. When that happens I keep
the late row and flag it. But it never becomes the current version. So it can't hide what really
happened.

## [`int_appointments__current.sql`](int_appointments__current.sql)

One row per appointment in its real state at the `as_of` moment. By default that's after every row has
loaded.

## [`int_crm_contacts__current.sql`](int_crm_contacts__current.sql)

One row per CRM contact. It's the latest version across the full and the incremental export.

## [`int_clients__crm_contacts.sql`](int_clients__crm_contacts.sql)

One row per current CRM contact that has an EHR client id. It shows the EHR account that id points to
and the client behind it. It flags contacts whose id points to an account that's missing or deleted.

## [`int_clients__persons.sql`](int_clients__persons.sql)

One row per EHR account with the client it belongs to. Some people have two or three accounts. Counting
accounts would count them more than once.

Two accounts belong to the same client when the first name and last name and birth date all match. They
also have to share a phone number or an email. Test accounts never get matched.

Some pairs match on name and birth date only. I don't merge those on my own. They wait for a decision in
[seeds/person_match_overrides.csv](../../seeds/person_match_overrides.csv). That's a small CSV file in
the repo. Each pair gets marked as the same person or different people or still pending.

Each client's id is the lowest account id in the group. That's their earliest account.

## Unit tests

The unit tests are in the YAML file [_int__unit_tests.yml](_int__unit_tests.yml). A unit test gives a
model a few made-up rows. It says what the model should give back. dbt checks the answer every time it
builds. It never reads or changes the real data. If the answer is wrong dbt skips the model and
everything built on it.

There are four here. Each one starts with the test's name in that file.

- `history_late_arrivals_never_become_current` tests
  [`int_appointments__history.sql`](int_appointments__history.sql). It has a booking row that lands
  after the status. It has a status row that lands after the deletion. Neither one may become current.
  It also has a No-Show that gets corrected to Occurred later. The correction has to win.
- `current_state_at_finance_close_uses_only_what_had_loaded` tests
  [`int_appointments__current.sql`](int_appointments__current.sql) with `as_of` set to Finance's close
  on Oct 3. A status that loaded after the close can't be known yet. An appointment that first loaded
  after the close can't be there at all. Late rows still can't hide a status or undo a deletion.
- `current_state_with_every_row_shows_later_statuses` runs the same made-up history through
  [`int_appointments__current.sql`](int_appointments__current.sql) with no cut-off. Now the later
  statuses count and the later appointment shows up. The late rows still never win.
- `persons_match_on_name_birth_date_and_a_shared_contact` tests
  [`int_clients__persons.sql`](int_clients__persons.sql). Same name and birth date plus a shared phone
  or email makes one client. Three accounts are one client too when one of them matches each of the
  other two. Name and birth date alone aren't enough. A different birth date never matches. Upper or
  lower case doesn't matter. Test accounts never match. It also checks the seed file. A pair marked as
  the same person gets merged. A pair marked as different people stays apart. The real seed file only
  has pending pairs right now. So this test is the only thing that checks those two cases.

The marts folder has three more. That's seven in all.

The columns and their tests are in the YAML file [_int__models.yml](_int__models.yml).
