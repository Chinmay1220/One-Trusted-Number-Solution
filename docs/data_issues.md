# Known data issues

`rpt_data_quality` lists 41 problems in the files. For each one it gives the size, whether it can
change the number, how the models handle it, the fix to ask for at the source, and the tests that watch
it. These are the ones that can change the number:

| Issue | Affected | How the models handle it |
|---|---|---|
| One person with several EHR accounts | 606 people | Grouped into people |
| Possible duplicate accounts waiting for a decision | 4 pairs of accounts | Kept apart until decided in the seed |
| Test accounts in the production EHR | 20 accounts | Left out |
| Other internal accounts (clinic.internal emails) | 75 accounts | Left out |
| Deleted accounts | 294 accounts | Left out from the moment of deletion |
| Booking row loaded after the appointment's status | 246 appointments | The furthest stage counts, not the latest row |
| Status row loaded after the appointment's deletion | 3 appointments | The same rule |
| Rows loaded after the extract | 2,438 versions | Kept; `as_of` can leave them out |
| Past appointment never given a status | 2,786 appointments | Not completed until a status arrives |
| Past initial assessment never given a status | 589 initial assessments | Shown each month as awaiting a status |
| Status changed after it was set | 220 appointments | The state at `as_of` is used; `rpt_monthly_comparison` shows how much each month moved |
| Deleted appointment still marked Occurred | 479 appointments | Left out |
| Returning-client assessment (type 102) with no earlier visit | 67 initial assessments | Counted, as returning |
| Type 101 assessment after an earlier visit | 70 initial assessments | Counted, as returning |
| Person with more than one completed initial assessment | 212 people | Counted once a month |
| Two types share the initial_assessment category | 2 types | Both count; type 102 is flagged as returning |
| Incremental export calls the EHR link ehr_patient_id | 7,916 rows | Renamed in staging; another rename fails the build |
| Client with no live CRM contact | 2,429 accounts | Counted: no contact is needed |
| Sharp month-to-month drop in completed initial assessments | 1 month | Checked: June 2026 is a real dip in intake |

One more, a person matched to more than three accounts, is watched but hasn't happened. The other 21
can't change the number. Some examples: phone numbers written in many formats, 23,428 accounts with no
timezone, 913 exact duplicate rows in the appointments file, and archive dates stamped at the extract
moment.

To see the whole list after a build:

```
duckdb one_trusted_number.duckdb -c "select issue_order, source_file, issue, affected, unit, can_change_the_number from rpt_data_quality order by issue_order"
```
