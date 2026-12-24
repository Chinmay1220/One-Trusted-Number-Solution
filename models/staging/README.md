# Staging models

This is the first layer. Each raw file gets one model here. The two CRM exports share one.

A model is a SQL file. Each heading below is one of those files. Click it to see the code. dbt
runs the file and saves the result in the database under the same name without the .sql at the
end.

Staging cleans the data and nothing more. It turns dates into real dates and every timestamp into an
exact point in time. If a timestamp comes in a format I don't expect the build stops. I'd rather it fail
than quietly leave a blank.

I don't drop rows here. If a row has a problem I flag it and keep it. The only rows I remove are exact
copies in the appointments file. They don't add anything.

## [`stg_ehr__clients.sql`](ehr/stg_ehr__clients.sql)

This one reads the raw file `ehr_clients.csv`. You get one row per EHR account.

I clean up the emails and put every phone number in the same format. If a number has an extension I
split it off. Then I flag the accounts that need care:

- test accounts
- staff accounts with a clinic.internal email
- deleted or archived accounts
- accounts created after the extract
- accounts with no timezone or one outside North America

## [`stg_ehr__appointment_versions.sql`](ehr/stg_ehr__appointment_versions.sql)

This one reads the raw file `ehr_appointments.csv`. That file is a load log. It gets a new row every
time an appointment changes. So here you get one row per version of an appointment.

I remove the exact copies. I work out the start date and the booking date in New York time because the
brief asks for that. Then I flag deleted appointments and rows that loaded after the extract. I also
flag start times that were saved with a time offset from outside the US.

## [`stg_ehr__appointment_types.sql`](ehr/stg_ehr__appointment_types.sql)

This one reads the raw file `ehr_appointment_types.csv`. You get one row per appointment type.

Types 101 and 102 are the initial assessments and I flag both. Type 102 is the one for returning
clients so it gets its own flag too.

## [`stg_crm__contact_versions.sql`](crm/stg_crm__contact_versions.sql)

This one reads both raw CRM exports and stacks them. You get one row per contact for each export.

The incremental export renamed one column. It's the column that holds the contact's EHR client id.
The full export calls it `ehr_client_id` and the incremental one calls it `ehr_patient_id`. I list the
columns by name so I can read the new name as the old one. That way no contact loses its EHR client
id. If a column gets renamed again the build stops.

The emails and phone numbers come as JSON lists. I pull them out and lowercase the emails. Then I flag
contacts that are deleted or have a clinic.internal email. I also flag contacts with no EHR client id
and contacts with no email or phone.

The columns and their tests are in the YAML files [ehr/_ehr__models.yml](ehr/_ehr__models.yml) and
[crm/_crm__models.yml](crm/_crm__models.yml). The raw files are set up in the YAML files
[ehr/_ehr__sources.yml](ehr/_ehr__sources.yml) and [crm/_crm__sources.yml](crm/_crm__sources.yml).
