# One trusted number: first appointments

Finance and Marketing both report "first appointments" for September 2026, but Finance's query gives
369 and Marketing's gives 234. I rebuilt the number in dbt on DuckDB, traced every difference between
the two queries, and picked one definition that works for both teams. The answer: **394 people had a
completed initial assessment in September 2026**, 374 of them new clients and 20 returning.

## Getting started

You'll need Python 3.11 or later (I've run it on 3.12 and 3.14). DuckDB and its command-line tool come
with the Python packages, so there's no database server or cloud account to set up.

Clone the repo and run these from its folder.

On Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
dbt deps
dbt build
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
dbt deps
dbt build
```

A few things that can get in the way:

- On Ubuntu or Debian, `python3 -m venv` fails until the venv module is installed:
  `sudo apt install python3-venv`.
- Check your version with `python3 --version` (`python --version` on Windows). On a Mac, the `python3`
  that comes with Apple's developer tools may be older than 3.11. If it is, install Python from
  python.org or Homebrew.
- On Windows, clone into a short path, under about 90 characters. dbt writes some files 160 characters
  deep inside the repo, and once a full path goes past 260 characters, a standard Windows setup can't
  delete the folder from PowerShell. The build itself still works.
- If PowerShell won't run the activation script, run `Set-ExecutionPolicy -Scope Process RemoteSigned`
  and activate again. It only applies to that window.

`dbt build` builds every model and snapshot into `one_trusted_number.duckdb` and runs all the tests. It
should finish with no errors and 15 warnings. Each warning is a known data problem at its current size.
They're all listed in `rpt_data_quality`, and each one turns into an error if its problem grows.

To see the numbers:

```
duckdb one_trusted_number.duckdb -line -c "select * from first_appointments_monthly where month = '2026-09-01'"
duckdb one_trusted_number.duckdb -c "select bridge, step_order, step, added, removed, count_after from rpt_reconciliation order by bridge, step_order"
```

`-line` prints one column per line, so nothing gets cut off in a narrow window.

Other things you can run:

- **The original queries:** `duckdb -f queries/finance_first_appointments.sql`, and the same for
  Marketing's. The brief's `duckdb < file` works in bash but not in PowerShell.
- **The data as it stood at a given moment,** for example Finance's close:
  `dbt build --vars "{as_of: '2026-10-03 12:00:00+00'}"`. Run a plain `dbt build` afterwards to go back
  to every row.
- **The history the snapshots keep:**
  `duckdb one_trusted_number.duckdb -c "select month, first_appointments_completed, dbt_valid_from, dbt_valid_to from main_snapshots.snp_first_appointments_monthly order by month desc limit 3"`
- **A check that every custom test can actually fail:** `python validation/prove_tests_can_fail.py`,
  after a plain `dbt build`.
- **The models, columns and lineage in your browser:** `dbt docs generate`, then `dbt docs serve`.
- **A recount of September straight from the raw files,** without any of the models:
  [analyses/check_first_appointments_from_scratch.sql](analyses/check_first_appointments_from_scratch.sql).
  How to run it is at the top of the file.

## The results

| September 2026 | Number |
|---|---|
| Finance's query (EHR accounts) | 369 |
| Marketing's query (CRM contacts) | 234 |
| **1AC: people with a completed initial assessment** | **394** |
| New clients | 374 |
| Returning clients | 20 |
| 1AB: people with an initial assessment booked | 587 |
| Initial assessments still awaiting a status | 43 |
| 1AC as it stood at Finance's close (Oct 3) | 376 |

394 is the latest number, using every row in the files. Under my definition a month only becomes final
at the next month's close, so September's number is final on Nov 3.

### Why 369 and 234 differ

| | Finance | Marketing |
|---|---|---|
| Original query | 369 | 234 |
| Bugs fixed | +7 | +133 |
| Definition choices | 0 | +27 |
| Changes after Finance's close | +18 | n/a |
| **Trusted number** | **394** | **394** |

- **Finance's query is close.** It cuts months in UTC instead of New York time (8 added, 1 removed),
  misses 2 completed visits hidden by rows that loaded out of order, and counts 2 test accounts. With
  those fixed it gives 376, the trusted number at Finance's close. Visits documented after the close add
  19 more people, and an account deleted since then takes away 1.
- **Most of Marketing's gap is one bug.** The incremental CRM export calls its EHR link
  `ehr_patient_id` instead of `ehr_client_id`, so combining the two exports by column name loses every
  link in it: 109 contacts. The query also counts deleted appointments as visits (26 added and 3
  removed once they're left out) and misses 1 hidden status. Then its definition differs in five ways:
  it counts contacts instead of people (−8), looks for a first visit on one account instead of any
  (+1, −4), keeps deleted accounts (−1), needs a CRM contact (+21), and counts first-ever visits instead
  of initial assessments (+18).

[docs/reconciliation.md](docs/reconciliation.md) goes through both bridges one step at a time, and
`rpt_reconciliation_changes` lists every person each step adds or removes, by id.

## What's in this repo

| What the brief asks for | Where it is |
|---|---|
| 1. dbt staging and mart models, with tests | [models/](models/), [tests/](tests/), [macros/](macros/), [seeds/](seeds/) and [snapshots/](snapshots/), explained in [docs/how_it_is_built.md](docs/how_it_is_built.md) |
| 2. A reconciliation of the two numbers | [docs/reconciliation.md](docs/reconciliation.md) |
| 2. The definition I'd use | [docs/definition.md](docs/definition.md) |
| 3. A half-page note to the finance lead | [docs/note_to_finance_lead.md](docs/note_to_finance_lead.md) |
| 4. What I'd do next | [docs/next_steps.md](docs/next_steps.md) |
| 5. How to run it, the decisions I made and how I used AI tools | This README |
| How I'd load the feeds incrementally in production | [docs/production.md](docs/production.md) |

Also in `docs/`: [data_issues.md](docs/data_issues.md), the known problems in the files, and
[brief.md](docs/brief.md), the original brief, word for word.

If you're reviewing, I'd start with the note to the finance lead, then read the reconciliation and the
definition, and then run `dbt build` to check the numbers yourself.

## Decisions and assumptions

- **The extract was taken on 2026-11-01 at 06:00 UTC** (1 am in New York). 2,026 archive dates and 27
  CRM updates carry exactly that time, and no status or deletion is later. Rows loaded after it, up to
  Nov 21, are kept: 19 of them record a status or a deletion from before it.
- **Finance closes on Oct 3 at 12:00 UTC**, the cut-off in Finance's query. I assumed every month
  closes on the 3rd of the next month at that time.
- **Months are in New York time,** as the glossary says. The database session runs in UTC and every New
  York date is converted explicitly, so the numbers don't depend on the machine you run it on.
- **An appointment's state is the furthest stage it reached** (booking, then status, then deletion),
  not its latest row. 246 appointments have a booking row that loaded after their status, and 3 have a
  status row that loaded after their deletion.
- **Accounts with the same name and birth date that share a phone or an email are one person.** That
  turns 42,856 accounts into 42,248 people. Test accounts are never matched. 4 pairs that match only on
  name and birth date stay separate until someone decides them in `seeds/person_match_overrides.csv`;
  merging them wouldn't change September.
- **Some records are left out of every number:** test accounts, other `@clinic.internal` accounts,
  accounts from the moment they're deleted, and deleted appointments. Nothing is thrown away, though.
  Each excluded record keeps a flag saying why.
- **An assessment with no status yet doesn't count as completed.** How many are still waiting is shown
  with every month.
- **Returning clients count.** Type 102 is in the EHR's own `initial_assessment` category, and it's
  reported in the returning split.
- **No CRM contact is needed.** Visits live in the EHR, and 2,429 real client accounts have no live CRM
  contact.
- **Any build can be pinned to a moment with `as_of`.** Rows loaded later are left out, and an account
  archived or deleted later is still active at that moment.

## Project structure

```
.
├── README.md
├── requirements.txt      Python packages
├── dbt_project.yml       dbt settings: folders, variables, which models are views or tables
├── profiles.yml          the DuckDB connection
├── packages.yml          dbt_utils (package-lock.yml pins its version)
├── data/                 the five raw files from the brief, unchanged
├── queries/              Finance's and Marketing's original queries, unchanged
├── models/
│   ├── staging/          one model per raw file: types cast, values cleaned, problems flagged
│   ├── intermediate/     appointment history and state, CRM contacts, people
│   ├── marts/            the trusted tables, including first_appointments_monthly
│   └── reports/          the original queries rebuilt, the bridges, the definition options,
│                         every month compared, and the data-quality list
├── snapshots/            history of the clients and types files, and of the monthly numbers
├── seeds/                decisions on possible duplicate people
├── macros/               shared SQL: timestamps, phone numbers, snapshot guards
├── tests/                tests of rules that span models
├── analyses/             September recounted from the raw files, without the models
├── validation/           a script that breaks each test on purpose to prove it can fail
└── docs/                 the write-ups and the original brief
```

## How I used AI tools

