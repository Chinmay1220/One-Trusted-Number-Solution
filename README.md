<h1 align="center">One trusted number: Solution</h1>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/title-light.svg">
  <img src="assets/title-light.svg" alt="One trusted number. Finance's query gives 369 and Marketing's query gives 234. Both go into dbt on DuckDB with 22 models and 201 data tests and 7 unit tests. Out comes the trusted number 394 unique clients." width="100%">
</picture>

<br>
<br>

Finance and Marketing both report "first appointments" for September 2026, but Finance's query gives
369 and Marketing's gives 234. I rebuilt the number in dbt on DuckDB, traced every difference between
the two queries, and picked one definition that works for both teams. The answer: **394 clients had a
completed initial assessment in September 2026**, 374 of them were new and 20 were returning.

## Contents

- [The sources](#the-sources)
- [How it's set up](#how-its-set-up)
- [How I solved it](#how-i-solved-it)
- [The numbers](#the-numbers)
  - [Finance: from 369 to 394](#finance-from-369-to-394)
  - [Marketing: from 234 to 394](#marketing-from-234-to-394)
  - [September at a glance](#september-at-a-glance)
- [Decisions](#decisions)
- [Loading the feeds incrementally in production](#loading-the-feeds-incrementally-in-production)
- [How I used AI tools](#how-i-used-ai-tools)
- [Deliverables](#deliverables)
- [Getting started](#getting-started)

<br>

<a id="the-sources"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-01-sources-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-01-sources-light.svg">
  <img src="assets/header-01-sources-light.svg" alt="The sources" width="100%">
</picture>

The brief comes with five data files and the two teams' queries. I never edit any of them: every fix
happens in dbt, on top of the raw files.

| File | What it holds | Rows |
|---|---|---|
| `ehr_clients.csv` | Client accounts in the EHR, the clinic's patient records system | 42,856 |
| `ehr_appointments.csv` | A load log of appointments, with a new row every time one changes | 182,903 rows for 93,961 appointments |
| `ehr_appointment_types.csv` | The appointment types. Types 101 and 102 are initial assessments | 8 |
| `crm_contacts_full_2026-09-14.csv` | Marketing's CRM contacts, a full export taken on Sep 14 | 52,983 |
| `crm_contacts_incremental_2026-09-15_2026-10-31.csv` | CRM contacts created or changed after that | 7,916 |

The two queries:

- **Finance** ([finance_first_appointments.sql](queries/finance_first_appointments.sql)) counts EHR
  accounts with a completed initial assessment in September, using the data as it stood at its
  month-end close on Oct 3. It gives **369**.
- **Marketing** ([marketing_first_appointments.sql](queries/marketing_first_appointments.sql)) counts
  CRM contacts whose first one-to-one visit of any type was in September. It gives **234**.

The data has problems that trip up both queries. The biggest ones:

- the incremental CRM export renamed the column that holds each contact's EHR client id
  (`ehr_client_id` became `ehr_patient_id`)
- some appointments have an old row that loaded after a newer one, which hides their real status
- some clients have more than one EHR account: 42,856 accounts belong to 42,248 unique clients
- visit results keep being recorded after the month-end close, so each month's number rose 3 to 8% in
  the month after its close

All 41 problems are listed in [docs/data_issues.md](docs/data_issues.md).

<br>

<a id="how-its-set-up"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-02-setup-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-02-setup-light.svg">
  <img src="assets/header-02-setup-light.svg" alt="How it's set up" width="100%">
</picture>

```mermaid
flowchart LR
    raw["5 raw CSV files"] --> stg["Staging: 4 models"]
    stg --> inter["Intermediate: 5 models"]
    inter --> marts["Marts: 4 models"]
    marts --> rpt["Reports: 9 models"]
    raw -->|original queries rebuilt| rpt
    raw --> snp["Snapshots: 3"]
    marts --> snp
```

- **Staging** cleans each file: proper types and timestamps, one format for phone numbers and emails,
  and the renamed CRM column read under its old name `ehr_client_id`. It flags problems instead of
  dropping rows. Only exact copies of rows are removed.
- **Intermediate** does the hard parts: each appointment's real state, even when its rows load out of
  order, each CRM contact's latest version, and duplicate accounts grouped so each client counts once.
- **Marts** are the tables to count from. `first_appointments_monthly` has the numbers for every month.
- **Reports** explain the number: both original queries rebuilt as written, a bridge from each team's
  number to 394, and what each definition choice would do to it.
- **Snapshots** keep the history that a new delivery of the files would overwrite.

Each folder has its own README that goes through every model in it:

- [staging](models/staging/README.md)
- [intermediate](models/intermediate/README.md)
- [marts](models/marts/README.md)
- [reports](models/reports/README.md)
- [snapshots](snapshots/README.md)

<br>

<a id="how-i-solved-it"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-03-how-i-solved-it-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-03-how-i-solved-it-light.svg">
  <img src="assets/header-03-how-i-solved-it-light.svg" alt="How I solved it" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/steps-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/steps-light.svg">
  <img src="assets/steps-light.svg" alt="How I solved it in seven steps. 1. I profiled the five files. 2. I took both queries apart. 3. I built the layers one at a time. 4. I chose one definition. 5. I built a bridge from each number to 394. 6. I tested it. 7. I added snapshots and tried a fresh clone." width="100%">
</picture>

<details>
<summary><b>Read the steps as text</b></summary>

1. **Profiled the five files** and found 41 data problems, 20 of which can change the number.
2. **Took both queries apart** one filter at a time, and rebuilt them in dbt exactly as written, so
   they still give 369 and 234.
3. **Built the layers above,** one at a time, checking each one before starting the next.
4. **Chose one definition,** and worked out what every other option would do to September.
5. **Built a bridge from each team's number to 394,** one change at a time, with every client each
   change adds or removes listed by id.
6. **Tested it.** 201 data tests and 7 unit tests run on every build, a script proves each test
   catches what it's meant to catch, and a recount straight from the raw files matches every month.
7. **Added snapshots** to keep the history, and checked that this README works from a fresh clone on
   Windows and Ubuntu.

</details>

<br>

<a id="the-numbers"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-04-numbers-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-04-numbers-light.svg">
  <img src="assets/header-04-numbers-light.svg" alt="The numbers" width="100%">
</picture>

Finance's query counts EHR accounts, and Marketing's counts CRM contacts. The trusted number counts
unique clients, so a client with two accounts or two contacts counts once.

| | Finance | Marketing |
|---|---|---|
| Original query | 369 (EHR accounts) | 234 (CRM contacts) |
| Bugs fixed | +7 | +133 |
| Definition choices | 0 | +27 |
| Changes after Finance's close | +18 | n/a |
| **Trusted number** | **394 (unique clients)** | **394 (unique clients)** |

### Finance: from 369 to 394

Finance's query is close. Its gap is three small bugs, plus changes after its close. The count is of
EHR accounts until it switches to unique clients. In September the switch changes nothing, because no
two of these accounts belong to the same client.

| What changed | Change | Count after |
|---|---|---|
| Finance's query, pulled at the close on Oct 3 | - | 369 (EHR accounts) |
| Months counted in New York time, not UTC | 8 added, 1 removed | 376 |
| Completed visits hidden by rows that loaded out of order | 2 added | 378 |
| Test accounts left out | 2 removed | 376 |
| Unique clients instead of accounts, and deleted accounts left out | no change | 376 (unique clients) |
| **Trusted number at Finance's close (Oct 3)** | - | **376** |
| Visits documented after the close | 22 added, 3 removed | 395 |
| An account deleted after the close | 1 removed | 394 |
| **Trusted number now** | - | **394** |

The account in the last step has its deletion time stamped at exactly the extract moment, so it may
really have been deleted before the close. Then the split would be 375 at the close and +19 after it,
instead of 376 and +18. The data can't tell which. 394 is the same either way.

### Marketing: from 234 to 394

Most of Marketing's gap is one bug: the renamed CRM column. The query combines the two exports by
column name. So every row from the incremental export ends up with an empty `ehr_client_id` and gets
dropped. That alone hides 109 contacts. The rest is two smaller bugs and five definition choices. The
count is of CRM contacts until it switches to unique clients.

| What changed | Change | Count after |
|---|---|---|
| Marketing's query, using every row in the files | - | 234 (CRM contacts) |
| Both CRM exports read correctly so every contact keeps its EHR client id | 109 added | 343 |
| A status hidden by rows that loaded out of order | 1 added | 344 |
| Deleted appointments not counted as visits | 26 added, 3 removed | 367 |
| **After the bug fixes** | - | **367** |
| Unique clients instead of contacts | 8 fewer, since 8 clients had two contacts each | 359 (unique clients) |
| First visit on any of the client's accounts | 1 added, 4 removed | 356 |
| Deleted accounts left out | 1 removed | 355 |
| No CRM contact needed | 21 added | 376 |
| Initial assessments in the month, not first-ever visits | 18 added | 394 |
| **Trusted number** | - | **394** |

### September at a glance

| September 2026 | Number |
|---|---|
| **1AC: unique clients with a completed initial assessment** | **394** |
| New clients | 374 |
| Returning clients | 20 |
| 1AB: unique clients with an initial assessment booked | 587 |
| Initial assessments still awaiting a status | 43 |
| 1AC as it stood at Finance's close (Oct 3) | 376 |
| Finance's query (EHR accounts) | 369 |
| Marketing's query (CRM contacts) | 234 |

394 is the latest number, from the Nov 1 extract, and it's still preliminary. A month only becomes
final at the next month's close. With every month closing on the 3rd, as I assumed, September
becomes final on Nov 3, two days after the extract. A fresh extract taken at or after that close, and
a rebuild, will give the final number. [docs/reconciliation.md](docs/reconciliation.md) goes through
every step, and `rpt_reconciliation_changes` lists every client each step adds or removes.

<br>

<a id="decisions"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-05-decisions-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-05-decisions-light.svg">
  <img src="assets/header-05-decisions-light.svg" alt="Decisions" width="100%">
</picture>

- **Months are in New York time,** as the brief's glossary says.
- **An appointment's state is the furthest stage it reached** (booked, then a status, then deleted),
  not the row that loaded last.
- **Unique clients, not accounts.** Accounts with the same name and birth date that share a phone or
  an email belong to one client.
- **Returning clients count,** and they're shown separately.
- **Some records are left out:** test and staff accounts, deleted accounts and deleted appointments.
  Each one keeps a flag saying why.
- **An assessment with no status yet isn't counted as completed.** How many are still waiting is shown
  with every month.
- **No CRM contact is needed.** Visits are recorded in the EHR.
- **The extract was taken on Nov 1, 2026 at 06:00 UTC.** Finance closed on Oct 3 at 12:00 UTC, and I
  assumed every month closes on the 3rd at that time, until Finance confirms its close calendar. A
  month's number is preliminary at its close and final at the next one.

[docs/definition.md](docs/definition.md) explains each decision and what the other options would give.

<br>

<a id="loading-the-feeds-incrementally-in-production"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-06-production-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-06-production-light.svg">
  <img src="assets/header-06-production-light.svg" alt="Loading the feeds incrementally in production" width="100%">
</picture>

Right now every build reads the whole files, which is fine at this size. In production I'd keep every
delivery exactly as it arrived, in dated folders, and handle each feed by how it arrives:

- **Appointments** come as a log of changes, so each run would only read the rows that arrived since
  the last one, and update just the appointments they touch.
- **CRM contacts** come as a full export and then exports of changes. Every export would be mapped to
  one fixed set of columns, so a renamed column stops the load instead of leaving the EHR client ids
  empty, and each contact would keep its latest version.
- **Clients and appointment types** have one row per account or type, so I'd expect each delivery to
  be a full copy. They'd be rebuilt each time, with the snapshots keeping their history. Both
  snapshots are already built.
- **The grouping of accounts into clients, and the monthly numbers,** would be rebuilt in full on every
  run. They're small, and a new account can show that two clients are really one. A third snapshot
  keeps the number reported at each close.

**Automating it.** Nobody should have to run `dbt build` by hand. In production it would run on its own:

- **When a new file lands:** the upload itself starts the run. It saves the file in its dated folder
  first and then runs `dbt build`. If a test fails the run stops and someone gets an alert.
- **Every day on a schedule:** a backup run in case a trigger gets missed. A freshness check warns when
  a feed stops arriving.
- **When the code changes:** every pull request builds the project on a copy of the data and runs
  every test. That's continuous integration. I'd run it with GitHub Actions. A change only gets merged
  when everything passes.

[docs/production.md](docs/production.md) has the details.

<br>

<a id="how-i-used-ai-tools"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-07-ai-tools-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-07-ai-tools-light.svg">
  <img src="assets/header-07-ai-tools-light.svg" alt="How I used AI tools" width="100%">
</picture>

I used Claude Code in VS Code. The plan and the design of the dbt models are mine. I brainstormed ideas
with Claude along the way and asked it to write the code.

- **Understanding the data:** I had Claude profile the files and the queries, and went through the
  findings one file at a time until each problem made sense to me.
- **Design and decisions:** I planned the approach and designed the models, brainstorming the options
  and trade-offs with Claude. The final calls are mine, including the ones where I pushed back, like
  whether deleted appointments should count.
- **Code:** Claude wrote the code for my design, one step at a time. I went over each step and had it
  look for issues before committing.
- **Checking:** Claude got numbers wrong more than once, so I had it check every number against the
  models, and a test now fails the build if the docs and the models disagree.
- **The data:** it's synthetic. With real patient data, I'd only use an AI tool that's been approved
  for that.

<br>

<a id="deliverables"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-08-deliverables-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-08-deliverables-light.svg">
  <img src="assets/header-08-deliverables-light.svg" alt="Deliverables" width="100%">
</picture>

| What the brief asks for | Where it is |
|---|---|
| **1. dbt staging and mart models, with tests.** | [models/](models/), [tests/](tests/), [macros/](macros/), [seeds/](seeds/) and [snapshots/](snapshots/), explained in [docs/how_it_is_built.md](docs/how_it_is_built.md) |
| **2. A reconciliation of the two numbers below, and the definition I would use.** | [docs/reconciliation.md](docs/reconciliation.md) for the reconciliation and [docs/definition.md](docs/definition.md) for the definition |
| **3. A half-page note to the finance lead explaining the gap.** | [docs/note_to_finance_lead.md](docs/note_to_finance_lead.md) |
| **4. A short list of what I'd do next.** | [docs/next_steps.md](docs/next_steps.md) |
| **5. A README covering how to run my project and the decisions I made, including how I used AI tools.** | This README |
| **I don't need incremental materializations, but I explain in my README how I would handle these feeds incrementally in production.** | [In this README](#loading-the-feeds-incrementally-in-production), with more in [docs/production.md](docs/production.md) |

Also in `docs/`: [data_issues.md](docs/data_issues.md), the known problems in the files, and
[brief.md](docs/brief.md), the original brief, word for word. If you're reviewing, I'd start with the
note to the finance lead, then the reconciliation and the definition.

<br>

<a id="getting-started"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-09-getting-started-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-09-getting-started-light.svg">
  <img src="assets/header-09-getting-started-light.svg" alt="Getting started" width="100%">
</picture>

You'll need Python 3.11 or later and git. DuckDB comes with the Python packages, so there's no database
server or cloud account to set up.

**Step 1. Check your Python version.** It should say 3.11 or later.

On Windows (PowerShell):

```powershell
python --version
```

On macOS or Linux:

```bash
python3 --version
```

**Step 2. Clone the repo and go into its folder.**

```
git clone https://github.com/Chinmay1220/One-Trusted-Number-Solution.git
cd One-Trusted-Number-Solution
```

**Step 3. Create a virtual environment,** so the project's packages stay separate from the rest of
your machine.

On Windows:

```powershell
python -m venv .venv
```

On macOS or Linux:

```bash
python3 -m venv .venv
```

**Step 4. Activate it.**

On Windows:

```powershell
.venv\Scripts\activate
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

**Step 5. Install the Python packages:** dbt, its DuckDB adapter, DuckDB and DuckDB's command-line
tool, at the versions I pinned.

```
pip install -r requirements.txt
```

**Step 6. Install the dbt package the project uses** (dbt_utils).

```
dbt deps
```

**Step 7. Build everything and run the tests.**

```
dbt build
```

It builds every model and snapshot into `one_trusted_number.duckdb` and runs all the tests. It should
finish with no errors and 15 warnings. Each warning is a known data problem at its current size.

**Step 8. See the numbers.**

```
duckdb one_trusted_number.duckdb -line -c "select * from first_appointments_monthly where month = '2026-09-01'"
duckdb one_trusted_number.duckdb -c "select bridge, step_order, step, added, removed, count_after from rpt_reconciliation order by bridge, step_order"
```

The first shows September's numbers, one per line. The second shows both bridges, step by step.

<details>
<summary><b>If something gets in the way</b></summary>

- On a Mac, the `python3` that comes with Apple's developer tools may be older than 3.11. If it is,
  install Python from python.org or Homebrew.
- On Windows, clone into a short path, under about 90 characters. dbt writes some files 160 characters
  deep inside the repo, and once a full path goes past 260 characters, a standard Windows setup can't
  delete the folder from PowerShell. The build itself still works.
- If PowerShell won't run the activation script, run `Set-ExecutionPolicy -Scope Process RemoteSigned`
  and activate again. It only applies to that window.

</details>

<details>
<summary><b>More things you can run</b></summary>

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

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bridge-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/bridge-light.svg">
  <img src="assets/bridge-light.svg" alt="How 369 EHR accounts and 234 CRM contacts both become 394 unique clients. Finance: 369 plus 7 from bug fixes plus 18 from changes after its close. Marketing: 234 plus 133 from bug fixes plus 27 from definition choices." width="100%">
</picture>
