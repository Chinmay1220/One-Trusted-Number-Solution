# Intermediate models

The steps between the clean files and the final tables: each appointment's real state, the CRM's
current contacts, and which accounts belong to the same client.

Some of these models depend on `as_of`, a setting you can pass to `dbt build` to see the data as it
stood at a past moment. It's empty by default, so every row in the files is used.

- **`int_appointments__history`**: every version of every appointment, with the period each one was
  current. Each version records a stage: booked, given a status, or deleted. Versions load minutes to
  hours after the event, so an earlier stage's row can arrive after a later one, like a booking row
  after the status, or a status after the deletion. That row is kept and flagged, but it never becomes
  current, so it can't hide the real state.
- **`int_appointments__current`**: one row per appointment, in the state it was in at the `as_of`
  moment. By default that's after every row has loaded.
- **`int_crm_contacts__current`**: one row per CRM contact, with its latest version across the full and
  incremental exports.
- **`int_clients__crm_contacts`**: one row per current CRM contact that links to an EHR account, with
  the client behind that account. It flags links to accounts that are missing or deleted.
- **`int_clients__persons`**: one row per EHR account, with the unique client it belongs to.
  - Two accounts are the same client when the first name, last name and birth date match and they
    share a phone number or an email.
  - Test accounts are never matched.
  - Pairs that match only on name and birth date aren't merged. They wait for a decision in
    [seeds/person_match_overrides.csv](../../seeds/person_match_overrides.csv), a small file kept in
    the repo, where each pair is marked as the same person, different people, or pending.
  - Each client's id is the lowest account id in its group, which is its earliest account.

Every column, and the tests on it, is described in [_int__models.yml](_int__models.yml). The unit
tests in [_int__unit_tests.yml](_int__unit_tests.yml) check the trickiest logic on small made-up cases.
