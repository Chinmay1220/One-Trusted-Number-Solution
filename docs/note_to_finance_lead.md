# Note to the finance lead: September's first appointments

**In the latest data, from the Nov 1 extract, September 2026 had 394 first appointments completed
(1AC): people with a completed initial assessment, by month in New York time. It's still
preliminary.** Your query gave 369 at the month-end close. Three small bugs account for 7 of the gap,
and the other 18 is what changed after the close.

| September 2026 | First appointments |
|---|---|
| Your query, pulled at close on Oct 3 | 369 |
| Bugs in the query fixed | +7 |
| Trusted number at your close | 376 |
| Changes after your close | +18 |
| **Latest number, from the Nov 1 extract** | **394** |

**The bugs.** The query cuts months in UTC, not New York time, which moved 8 assessments from the
evening of Sept 30 into October and 1 from the evening of Aug 31 into September. For 2 clients it read
an old booking record that the EHR loaded after the visit was marked completed. And it counted 2 test
accounts.

**After the close.** 22 assessments were marked completed after Oct 3, 3 were changed to Cancelled
and 1 account was deleted. Its deletion time is stamped at the extract moment, though, so it may have
been before your close: then it was 375 at your close and +19 after. 394 is the same either way. Over
the past year, every month's number rose 3–8% after its close, then moved by 4 at most.

**Marketing's 234** is mostly one bug: the CRM's incremental export renamed its link to the EHR, so
their query misses every client linked or created after the Sept 14 full export, 109 contacts. With all
its bugs fixed and the same definition, it gives 394 too.

**What I recommend**

- Make 1AC the headline number.
- Publish it as preliminary at close and final at the next month's close, with the assessments still
  awaiting a status beside it (63 at September's close). Please confirm your close calendar: with a
  close on the 3rd, as I assumed, September is final on Nov 3, after these files end, so 394 may still
  move by a few.
- Agree with Marketing whether returning clients count: 20 of September's 394 were returning clients.

[reconciliation.md](reconciliation.md) has every step, and [definition.md](definition.md) every choice.
