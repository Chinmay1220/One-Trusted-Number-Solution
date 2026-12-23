# What I'd do next

1. **Get the definition signed off** by the finance and marketing leads, especially whether returning
   clients count and when a month becomes final. [definition.md](definition.md) has every choice.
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
