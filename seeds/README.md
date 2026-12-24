# Seeds

A seed is a small CSV file kept in the repo. dbt loads it as a table on every build. I use one for
decisions a person makes by hand.

[`person_match_overrides.csv`](person_match_overrides.csv) lists pairs of EHR accounts that might be
the same person. Right now it has the pairs that match on name and birth date but share no phone or
email. The matching rule can't decide those on its own.

Each pair gets one decision:

- `same_person` joins the two accounts into one client.
- `different_people` keeps them apart.
- `pending` means nobody has checked yet. The two stay separate until someone does.

All the pairs are pending right now. The build shows a warning until they're decided. When someone
checks a pair they change the decision in the file and run `dbt build` again.

The file has ids only and never names. [`_seeds.yml`](_seeds.yml) describes it and tests it.
