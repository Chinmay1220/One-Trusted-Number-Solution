# Models

This is where the models live. A model is a SQL file. dbt runs each one and saves the result in the
database under the same name.

There are four layers. Each one builds on the one before it.

1. [staging](staging) cleans the raw files. The two CRM exports share a model and every other file gets
   its own.
2. [intermediate](intermediate) works out the real state of each appointment. It groups the accounts
   that belong to the same person. It matches each CRM contact to its client through the EHR client id
   on the contact.
3. [marts](marts) has the final tables. The monthly numbers come from here.
4. [reports](reports) explains the number and checks it. It rebuilds both original queries. It builds
   a bridge from each team's number to the trusted one.

Each folder has its own README that goes through every model in it.
