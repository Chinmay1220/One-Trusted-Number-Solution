# CRM staging model

This folder has one model. It reads both of Marketing's CRM exports and stacks them.

- [`stg_crm__contact_versions.sql`](stg_crm__contact_versions.sql)

The incremental export renamed one column. It's the column that holds the contact's EHR client id.
The full export calls it `ehr_client_id` and the incremental one calls it `ehr_patient_id`. This model
reads both as `ehr_client_id` so no contact loses its EHR client id.

[`_crm__sources.yml`](_crm__sources.yml) tells dbt where the two files are.
[`_crm__models.yml`](_crm__models.yml) has the columns and their tests.

More detail is in the [staging README](../README.md) one folder up.
