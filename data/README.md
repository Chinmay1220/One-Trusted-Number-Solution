# Data

These are the five raw files that came with the brief. I never change them. Every fix happens in dbt
on top of them.

- [`ehr_clients.csv`](ehr_clients.csv) has the client accounts from the EHR. That's the clinic's
  patient records system.
- [`ehr_appointments.csv`](ehr_appointments.csv) is a load log of appointments. An appointment gets a
  new row every time it changes.
- [`ehr_appointment_types.csv`](ehr_appointment_types.csv) lists the appointment types. Types 101 and
  102 are the initial assessments.
- [`crm_contacts_full_2026-09-14.csv`](crm_contacts_full_2026-09-14.csv) is a full export of
  Marketing's CRM contacts from Sep 14.
- [`crm_contacts_incremental_2026-09-15_2026-10-31.csv`](crm_contacts_incremental_2026-09-15_2026-10-31.csv)
  has the CRM contacts that were created or changed after that.

The staging models read these files. Where each file is read from is set in the source YAML files in
[models/staging](../models/staging).

The size of each file is in the [main README](../README.md#the-sources). The problems I found in them
are in [docs/data_issues.md](../docs/data_issues.md).
