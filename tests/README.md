# Tests

These are my custom tests. Each one is a SQL query that looks for rows that break a rule. If it finds
even one row the build fails. They all run with every `dbt build`.

The simple tests aren't here. Things like "never empty" or "unique" are one line each in the YAML file
next to each model.

-  [`assert_appointment_details_never_change.sql`](assert_appointment_details_never_change.sql) checks
  that an appointment's details like its client and start time are the same in every version.
-  [`assert_appointment_is_group_matches_type.sql`](assert_appointment_is_group_matches_type.sql) checks
  that an appointment's group flag matches the one on its type. Marketing's query relies on it.
- 
  [`assert_appointment_late_arrivals_are_old_snapshots.sql`](assert_appointment_late_arrivals_are_old_snapshots.sql)
  checks that every row that loads late is just an old copy. It's never a real change like a restored
  appointment.
- 
  [`assert_appointment_status_changes_load_in_order.sql`](assert_appointment_status_changes_load_in_order.sql)
  checks that statuses load in the order they were set.
-  [`assert_baselines_reproduce_original_queries.sql`](assert_baselines_reproduce_original_queries.sql)
  checks that the rebuilt queries still give 369 and 234.
- 
  [`assert_current_appointments_reflect_furthest_stage.sql`](assert_current_appointments_reflect_furthest_stage.sql)
  checks that each appointment's current state is the furthest stage it got to. An old row can't hide a
  result or undo a deletion.
- 
  [`assert_data_quality_report_covers_known_issue_tests.sql`](assert_data_quality_report_covers_known_issue_tests.sql)
  checks that every test that can warn is explained in `rpt_data_quality`. So every warning in a build
  has a reason written down.
-  [`assert_definition_options_match_monthly_mart.sql`](assert_definition_options_match_monthly_mart.sql)
  checks that the table of definition choices agrees with the monthly numbers.
- 
  [`assert_every_loaded_appointment_has_a_current_row.sql`](assert_every_loaded_appointment_has_a_current_row.sql)
  checks that no appointment goes missing when its current state is worked out.
- 
  [`assert_initial_assessments_cover_every_assessment.sql`](assert_initial_assessments_cover_every_assessment.sql)
  checks that every initial assessment makes it into `fct_initial_assessments` and nothing else does.
-  [`assert_monthly_comparison_agrees_with_models.sql`](assert_monthly_comparison_agrees_with_models.sql)
  checks that the month-by-month comparison agrees with the models.
-  [`assert_phone_numbers_normalize.sql`](assert_phone_numbers_normalize.sql) checks that phone numbers
  in every format come out as +1 and 10 digits. Extensions get split off.
-  [`assert_reconciliation_bridges_hold.sql`](assert_reconciliation_bridges_hold.sql) checks that both
  bridges add up step by step and end at the trusted number.
-  [`assert_report_dates_use_new_york_time.sql`](assert_report_dates_use_new_york_time.sql) checks that
  timestamps land on the right New York date and month whatever offset they were saved with.
-  [`assert_snapshots_match_the_latest_delivery.sql`](assert_snapshots_match_the_latest_delivery.sql)
  checks that after a build each snapshot's current rows match the latest data.
-  [`assert_unmerged_pairs_stay_separate_people.sql`](assert_unmerged_pairs_stay_separate_people.sql)
  checks that pairs marked pending or different people never end up as one client.
-  [`assert_write_ups_quote_the_models.sql`](assert_write_ups_quote_the_models.sql) checks that every
  table of numbers in the README and four of the docs matches the models.

The [validation script](../validation) breaks each of these on purpose to make sure it can fail.
