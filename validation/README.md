# Validation

A test with a mistake in it can pass forever and check nothing. You'd never notice because a pass looks
the same either way. This folder is how I know my tests can actually fail.

[`prove_tests_can_fail.py`](prove_tests_can_fail.py) breaks one thing at a time on purpose. Then it
runs the test that should catch it. For example it changes the README to say 21 returning clients
instead of 20. The docs test has to fail.

First it checks that every test passes on an untouched copy. Then it makes the breaks one by one. At
the end it checks that no custom test was left without a break.

It works on a copy in `validation/.run/`. Git ignores that folder. So the repo and the database never
change.

dbt doesn't need this script and `dbt build` never runs it. It's an extra check I run myself.

To run it do a plain `dbt build` first. Then with the virtual environment active run this from the
repo folder:

```
python validation/prove_tests_can_fail.py
```

Add `--list` to see every break without running anything. Add `--only` and some names to run just
those breaks.
