# How it's built

The project uses the usual dbt layers. Staging cleans each raw file, intermediate does the hard logic,
the marts hold the tables people should use, and the reports explain the numbers. Snapshots keep the
history that a new delivery of the files would otherwise overwrite.

| Layer | Models | What it does |
|---|---|---|
| Sources | The 5 CSV files, read as text | Every column described as delivered, including the incremental CRM export's renamed column |
| Staging | `stg_ehr__clients`, `stg_ehr__appointment_versions`, `stg_ehr__appointment_types`, `stg_crm__contact_versions` | One model per file: types cast, phones and emails cleaned, every known problem flagged, and no row dropped |
| Intermediate | `int_appointments__history`, `int_appointments__current`, `int_crm_contacts__current`, `int_clients__crm_contacts`, `int_clients__persons` | Each appointment's history and its state at any moment, the two CRM exports combined, and accounts grouped into people |
| Marts | `dim_clients`, `fct_appointments`, `fct_initial_assessments`, `first_appointments_monthly` | One row per account, appointment and initial assessment, each with the flags a definition needs, and the monthly numbers |
| Reports | `baseline_finance_clients`, `baseline_marketing_contacts`, `rpt_reconciliation` and its three helpers, `rpt_definition_options`, `rpt_monthly_comparison`, `rpt_data_quality` | Both original queries rebuilt as written, the bridges, every definition option, every month compared, and the list of data problems |
| Snapshots | `snp_ehr_clients`, `snp_ehr_appointment_types`, `snp_first_appointments_monthly` | The history of the two files a new delivery overwrites, and each month's numbers every time a build changes them |

Staging and intermediate models are views, and marts and reports are tables. The marts and reports
hold ids only, never names, birth dates or contact details. Snapshots are tables that stay from one
build to the next, in the `main_snapshots` schema. `snp_ehr_clients` keeps the raw file's history,
personal details included, so it needs the same access limits as the raw file.

## Tests

`dbt build` runs 201 data tests and 7 unit tests:

- keys that are unique and never empty, values from their allowed lists, and every reference resolved
- a test for each rule the numbers rest on: one current state per appointment, the baselines still
  giving 369 and 234, the bridges adding up and ending at the monthly number, and the tables in the
  write-ups matching the models, among others
- a threshold at today's size for each known data problem, which warns now and fails if the problem
  grows (these are the 15 warnings)
- the snapshots: one current version per record, versions that end after they start, and current
  versions that match the latest data
- unit tests on small made-up cases: late rows, person matching, the new-client rule and month
  boundaries

I've seen every one of the 71 custom tests fail. `validation/prove_tests_can_fail.py` breaks something
for each one on a copy of the project and checks that the test catches it. On top of the tests, an
independent recount from the raw files matched the monthly numbers in every month, both with every row
and at Finance's close, and every table came out the same with the database session set to UTC, Tokyo
and Los Angeles time.
