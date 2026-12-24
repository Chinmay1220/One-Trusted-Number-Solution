# Staging models

Staging is the first layer. There's one model for each raw file in `data/`, and the two CRM exports
share one. Each model cleans its file: proper types, timestamps as exact moments, and one format for
emails and phone numbers. Problems are flagged, not dropped. The only rows removed are exact copies in
the appointments log, since they carry no information.

A timestamp in an unexpected format stops the build instead of quietly turning into a blank.

## EHR (`ehr/`)

- **`stg_ehr__clients`**, from `ehr_clients.csv`: one row per EHR account.
  - Birth dates become dates, and the created, updated, archived and deleted times become exact
    moments.
  - Emails are lowercased and trimmed. Phone numbers are put in one format, +1 and ten digits, with any
    extension split off.
  - It flags test accounts, staff accounts (clinic.internal emails), deleted and archived accounts,
    accounts created after the extract, and missing or unusual timezones.
- **`stg_ehr__appointment_versions`**, from `ehr_appointments.csv`: one row per loaded version of an
  appointment. The file is a load log, with a new row every time an appointment changes.
  - Exact copies of rows are removed.
  - The start, booking, status and deletion times become exact moments, and each start and booking
    date is worked out in New York time, as the brief asks.
  - It flags deleted appointments, rows loaded after the extract, and start times recorded with a
    non-US offset.
- **`stg_ehr__appointment_types`**, from `ehr_appointment_types.csv`: one row per appointment type. It
  flags the initial assessment types, 101 and 102, and flags 102 separately as the assessment for
  returning clients.

## CRM (`crm/`)

- **`stg_crm__contact_versions`**, from both CRM exports: one row per contact per export.
  - The two exports are stacked using a fixed list of columns. The incremental export calls the link
    to the EHR `ehr_patient_id` instead of `ehr_client_id`, so it's read as `ehr_client_id` here and no
    link is lost. If a column is renamed again, the build stops.
  - Emails and phone numbers are pulled out of their JSON lists, and emails are lowercased.
  - It flags deleted contacts, contacts with clinic.internal emails, contacts with no EHR link, and
    contacts with no email or phone.

Every column, and the tests on it, is described in [ehr/_ehr__models.yml](ehr/_ehr__models.yml) and
[crm/_crm__models.yml](crm/_crm__models.yml). The raw files are declared in
[ehr/_ehr__sources.yml](ehr/_ehr__sources.yml) and [crm/_crm__sources.yml](crm/_crm__sources.yml).
