# CRM staging model

This folder has one model. It reads both of Marketing's CRM exports and stacks them.

- [`stg_crm__contact_versions.sql`](stg_crm__contact_versions.sql)

The incremental export renamed one column. The link to the EHR is `ehr_client_id` in the full export
and `ehr_patient_id` in the incremental one. This model reads both as the same column so no link gets
lost.

[`_crm__sources.yml`](_crm__sources.yml) tells dbt where the two files are.
[`_crm__models.yml`](_crm__models.yml) has the columns and their tests.

More detail is in the [staging README](../README.md) one folder up.
