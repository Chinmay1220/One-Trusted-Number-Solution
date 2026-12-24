# EHR staging models

These three models clean the three EHR files.

- [`stg_ehr__clients.sql`](stg_ehr__clients.sql) reads the client accounts.
- [`stg_ehr__appointment_versions.sql`](stg_ehr__appointment_versions.sql) reads the appointment load
  log. You get one row per version of an appointment.
- [`stg_ehr__appointment_types.sql`](stg_ehr__appointment_types.sql) reads the appointment types.

[`_ehr__sources.yml`](_ehr__sources.yml) tells dbt where the raw files are.
[`_ehr__models.yml`](_ehr__models.yml) has the columns and their tests.

What each model does in detail is in the [staging README](../README.md) one folder up.
