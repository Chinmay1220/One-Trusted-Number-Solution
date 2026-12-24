# What I'd do next

1. **Explain the data challenges to the finance and marketing leads.** Show them why their two numbers
   differ: the renamed CRM column, rows that load out of order, clients with more than one account and
   visit results that keep arriving after Finance's month-end close. Then go through the choices that
   change the number, especially whether returning clients count and when a month becomes final.
   [definition.md](definition.md) has every choice and what it does to the number. I'd also ask
   Finance for its close calendar, since I assumed every month closes on the 3rd, like September. If
   there's no fixed close day, I'd propose a 4-week wait after the month ends as a fallback. In the past
   year no month moved by more than 4 after 4 weeks, and I'd keep tracking any later changes.
2. **Fix the problems at their source, with the people who own them:**
   - CRM team: keep `ehr_client_id` in every export under an agreed contract, and give every client a
     linked contact.
   - EHR team: load each appointment's changes in the order they happened, require a status within a
     set time after each visit, flag test and staff accounts, and stop stamping archive dates at the
     extract.
3. **Settle the 4 possible duplicate pairs** with someone who can check the records.
4. **Put it into production:** the landing and archive folders, incremental loads, a scheduled build, a
   kept and backed-up database for the snapshots, and alerts that reach a named owner.
   [production.md](production.md) has the details.
5. **Rebuild Marketing's report on this model:** the 374 new clients, joined to their CRM contacts where
   they have one, so lead reporting starts from the same count.
6. **Give both teams one dashboard instead of their own queries.** It reads
   `first_appointments_monthly`, so Finance and Marketing see the same number built the same way. It
   shows each month's completed first appointments (1AC) split into new and returning clients, the
   booked ones (1AB), the assessments still waiting for a status and how up to date the data is. It
   only shows totals, so Marketing never needs access to patient records. Analysts get read-only access
   to the marts instead of the raw files. I'd register the dashboard in dbt as an exposure, so a model
   change shows which dashboard it affects.
