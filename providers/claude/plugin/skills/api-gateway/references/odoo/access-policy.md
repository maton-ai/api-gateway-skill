# Odoo access policy

An access policy limits which endpoints Odoo connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/odoo#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Odoo: its 17 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create odoo --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "doc-bearer/index.json"},
    {"method": "GET", "path": "doc-bearer/{model}"},
    {"method": "POST", "path": "json/2/res.users/context_get"},
    {"method": "POST", "path": "json/2/{model}/search_read"},
    {"method": "POST", "path": "json/2/{model}/search"},
    {"method": "POST", "path": "json/2/{model}/search_count"},
    {"method": "POST", "path": "json/2/{model}/read"},
    {"method": "POST", "path": "json/2/{model}/web_search_read"},
    {"method": "POST", "path": "json/2/{model}/web_read"},
    {"method": "POST", "path": "json/2/{model}/read_group"},
    {"method": "POST", "path": "json/2/{model}/formatted_read_group"},
    {"method": "POST", "path": "json/2/{model}/name_search"},
    {"method": "POST", "path": "json/2/{model}/fields_get"},
    {"method": "POST", "path": "json/2/{model}/default_get"},
    {"method": "POST", "path": "json/2/{model}/get_views"},
    {"method": "POST", "path": "json/2/{model}/get_metadata"},
    {"method": "POST", "path": "json/2/{model}/has_access"}
  ],
  "deny": []
}
```

## Endpoints

The Odoo endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | doc-bearer/index.json | read | docs | List the installed modules and models the API can reach. |
| GET | doc-bearer/{model} | read | docs | Get a model’s fields and methods, with example calls (e.g. doc-bearer/res.partner.json). |
| POST | json/2/res.users/context_get | read | users | Get the connected user’s context: language, time zone and company. |
| POST | json/2/{model}/search_read | read | records | Search records and read their fields. |
| POST | json/2/{model}/search | read | records | Search records and return their IDs. |
| POST | json/2/{model}/search_count | read | records | Count the records that match a domain. |
| POST | json/2/{model}/read | read | records | Read fields of records by ID. |
| POST | json/2/{model}/web_search_read | read | records | Search records and read fields by specification, as the web client does. |
| POST | json/2/{model}/web_read | read | records | Read fields of records by specification, as the web client does. |
| POST | json/2/{model}/read_group | read | records | Group records and aggregate their fields. |
| POST | json/2/{model}/formatted_read_group | read | records | Group records and aggregate their fields, formatted as the web client shows them. |
| POST | json/2/{model}/name_search | read | records | Search records by display name. |
| POST | json/2/{model}/fields_get | read | records | Describe a model’s fields. |
| POST | json/2/{model}/default_get | read | records | Get the default values for a new record. |
| POST | json/2/{model}/get_views | read | records | Get a model’s view definitions. |
| POST | json/2/{model}/get_metadata | read | records | Get when and by whom records were created and last changed. |
| POST | json/2/{model}/has_access | read | records | Check whether the connected user may read, create, write or delete records of a model. |
| POST | json/2/{model}/create | write | records | Create records. |
| POST | json/2/{model}/write | write | records | Update records. |
| POST | json/2/{model}/unlink | write | records | Delete records. |
| POST | json/2/{model}/copy | write | records | Duplicate records. |
| POST | json/2/{model}/name_create | write | records | Create a record from just its display name. |
| POST | json/2/{model}/message_post | write | records | Post a message or note in a record’s chatter. |
| POST | json/2/{model}/{method} | write | methods | Call any other model method, such as workflow actions like action_confirm or button_validate. |
