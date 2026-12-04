# folk access policy

An access policy limits which endpoints folk connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/folk#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for folk: its 42 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create folk --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/campaigns"},
    {"method": "GET", "path": "v1/campaigns/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/messages"},
    {"method": "GET", "path": "v1/campaigns/{id}/messages/{id}"},
    {"method": "GET", "path": "v1/campaigns/{id}/variables"},
    {"method": "GET", "path": "v1/message-senders"},
    {"method": "GET", "path": "v1/companies"},
    {"method": "POST", "path": "v1/companies/search"},
    {"method": "GET", "path": "v1/companies/{id}"},
    {"method": "GET", "path": "v1/credits"},
    {"method": "GET", "path": "v1/groups/{id}/{id}"},
    {"method": "POST", "path": "v1/groups/{id}/{id}/search"},
    {"method": "GET", "path": "v1/groups/{id}/{id}/{id}"},
    {"method": "GET", "path": "v1/dashboards"},
    {"method": "GET", "path": "v1/dashboards/{id}"},
    {"method": "GET", "path": "v1/dashboards/{id}/charts/{id}"},
    {"method": "GET", "path": "v1/groups/{id}/custom-fields/{id}"},
    {"method": "GET", "path": "v1/groups/{id}/custom-fields/{id}/{id}"},
    {"method": "GET", "path": "v1/groups/{id}/members"},
    {"method": "GET", "path": "v1/groups"},
    {"method": "GET", "path": "v1/interactions"},
    {"method": "GET", "path": "v1/interactions/past"},
    {"method": "GET", "path": "v1/interactions/upcoming"},
    {"method": "GET", "path": "v1/interactions/{id}"},
    {"method": "GET", "path": "v1/notes"},
    {"method": "GET", "path": "v1/notes/{id}"},
    {"method": "GET", "path": "v1/people"},
    {"method": "POST", "path": "v1/people/search"},
    {"method": "GET", "path": "v1/people/{id}"},
    {"method": "GET", "path": "v1/person-enrichments"},
    {"method": "GET", "path": "v1/person-enrichments/{id}"},
    {"method": "GET", "path": "v1/reminders"},
    {"method": "GET", "path": "v1/reminders/{id}"},
    {"method": "GET", "path": "v1/tasks"},
    {"method": "GET", "path": "v1/tasks/{id}"},
    {"method": "GET", "path": "v1/users"},
    {"method": "GET", "path": "v1/users/me"},
    {"method": "GET", "path": "v1/users/{id}"},
    {"method": "GET", "path": "v1/views"},
    {"method": "GET", "path": "v1/views/{id}"},
    {"method": "GET", "path": "v1/webhooks"},
    {"method": "GET", "path": "v1/webhooks/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The folk endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/campaigns | read | campaigns | List campaigns. |
| POST | v1/campaigns | write | campaigns | Create a campaign. |
| GET | v1/campaigns/{id} | read | campaigns | Get a campaign. |
| PATCH | v1/campaigns/{id} | write | campaigns | Update a campaign. |
| DELETE | v1/campaigns/{id} | write | campaigns | Delete a campaign. |
| POST | v1/campaigns/{id}/cancel-schedule | write | campaigns | Cancel the schedule of a campaign. |
| POST | v1/campaigns/{id}/draft | write | campaigns | Put a campaign back to draft. |
| POST | v1/campaigns/{id}/launch | write | campaigns | Launch a campaign. |
| GET | v1/campaigns/{id}/messages | read | campaigns | List the messages of a campaign. |
| POST | v1/campaigns/{id}/messages/batch/update | write | campaigns | Update messages of a campaign in batch. |
| GET | v1/campaigns/{id}/messages/{id} | read | campaigns | Get a message of a campaign. |
| PATCH | v1/campaigns/{id}/messages/{id} | write | campaigns | Update a message of a campaign. |
| DELETE | v1/campaigns/{id}/recipients/{id} | write | campaigns | Remove a recipient from a campaign. |
| POST | v1/campaigns/{id}/review | write | campaigns | Review a campaign. |
| POST | v1/campaigns/{id}/stop | write | campaigns | Stop a campaign. |
| GET | v1/campaigns/{id}/variables | read | campaigns | List the variables of a campaign. |
| GET | v1/message-senders | read | campaigns | List message senders. |
| GET | v1/companies | read | companies | List companies. |
| POST | v1/companies | write | companies | Create a company. |
| POST | v1/companies/batch/create | write | companies | Create companies in batch. |
| POST | v1/companies/batch/delete | write | companies | Delete companies in batch. |
| POST | v1/companies/batch/update | write | companies | Update companies in batch. |
| POST | v1/companies/search | read | companies | Search for companies. |
| GET | v1/companies/{id} | read | companies | Get a company. |
| PATCH | v1/companies/{id} | write | companies | Update a company. |
| DELETE | v1/companies/{id} | write | companies | Delete a company. |
| GET | v1/credits | read | credits | Get credits. |
| GET | v1/groups/{id}/{id} | read | custom objects | List objects. |
| POST | v1/groups/{id}/{id} | write | custom objects | Create an object. |
| POST | v1/groups/{id}/{id}/batch/create | write | custom objects | Create objects in batch. |
| POST | v1/groups/{id}/{id}/batch/delete | write | custom objects | Delete objects in batch. |
| POST | v1/groups/{id}/{id}/batch/update | write | custom objects | Update objects in batch. |
| POST | v1/groups/{id}/{id}/search | read | custom objects | Search objects. |
| GET | v1/groups/{id}/{id}/{id} | read | custom objects | Get an object. |
| PATCH | v1/groups/{id}/{id}/{id} | write | custom objects | Update an object. |
| DELETE | v1/groups/{id}/{id}/{id} | write | custom objects | Delete an object. |
| GET | v1/dashboards | read | dashboards | List dashboards. |
| POST | v1/dashboards | write | dashboards | Create a dashboard. |
| GET | v1/dashboards/{id} | read | dashboards | Get a dashboard. |
| PATCH | v1/dashboards/{id} | write | dashboards | Update a dashboard. |
| DELETE | v1/dashboards/{id} | write | dashboards | Delete a dashboard. |
| POST | v1/dashboards/{id}/charts | write | dashboards | Create a chart. |
| GET | v1/dashboards/{id}/charts/{id} | read | dashboards | Get a chart. |
| PATCH | v1/dashboards/{id}/charts/{id} | write | dashboards | Update a chart. |
| DELETE | v1/dashboards/{id}/charts/{id} | write | dashboards | Delete a chart. |
| GET | v1/groups/{id}/custom-fields/{id} | read | group custom fields | List group custom fields. |
| POST | v1/groups/{id}/custom-fields/{id} | write | group custom fields | Create a group custom field. |
| GET | v1/groups/{id}/custom-fields/{id}/{id} | read | group custom fields | Get a group custom field. |
| PATCH | v1/groups/{id}/custom-fields/{id}/{id} | write | group custom fields | Update a group custom field. |
| GET | v1/groups/{id}/members | read | group members | List group members. |
| POST | v1/groups/{id}/members | write | group members | Add a group member. |
| PATCH | v1/groups/{id}/members/{id} | write | group members | Update a group member. |
| DELETE | v1/groups/{id}/members/{id} | write | group members | Remove a group member. |
| GET | v1/groups | read | groups | List groups. |
| POST | v1/groups | write | groups | Create a group. |
| PATCH | v1/groups/{id} | write | groups | Update a group. |
| GET | v1/interactions | read | interactions | List interactions. |
| POST | v1/interactions | write | interactions | Create an interaction. |
| GET | v1/interactions/past | read | interactions | List past interactions. |
| GET | v1/interactions/upcoming | read | interactions | List upcoming interactions. |
| GET | v1/interactions/{id} | read | interactions | Get a past or upcoming interaction. |
| PATCH | v1/interactions/{id} | write | interactions | Update an interaction. |
| DELETE | v1/interactions/{id} | write | interactions | Delete an interaction. |
| GET | v1/notes | read | notes | List notes. |
| POST | v1/notes | write | notes | Create a note. |
| GET | v1/notes/{id} | read | notes | Get a note. |
| PATCH | v1/notes/{id} | write | notes | Update a note. |
| DELETE | v1/notes/{id} | write | notes | Delete a note. |
| GET | v1/people | read | people | List people. |
| POST | v1/people | write | people | Create a person. |
| POST | v1/people/batch/create | write | people | Create people in batch. |
| POST | v1/people/batch/delete | write | people | Delete people in batch. |
| POST | v1/people/batch/update | write | people | Update people in batch. |
| POST | v1/people/search | read | people | Search for people. |
| GET | v1/people/{id} | read | people | Get a person. |
| PATCH | v1/people/{id} | write | people | Update a person. |
| DELETE | v1/people/{id} | write | people | Delete a person. |
| GET | v1/person-enrichments | read | person enrichments | List enrichments of people. |
| POST | v1/person-enrichments | write | person enrichments | Enrich people. |
| GET | v1/person-enrichments/{id} | read | person enrichments | Get an enrichment of people. |
| GET | v1/reminders | read | reminders | List reminders. |
| POST | v1/reminders | write | reminders | Create a reminder. |
| GET | v1/reminders/{id} | read | reminders | Get a reminder. |
| PATCH | v1/reminders/{id} | write | reminders | Update a reminder. |
| DELETE | v1/reminders/{id} | write | reminders | Delete a reminder. |
| GET | v1/tasks | read | tasks | List tasks. |
| POST | v1/tasks | write | tasks | Create a task. |
| GET | v1/tasks/{id} | read | tasks | Get a task. |
| PATCH | v1/tasks/{id} | write | tasks | Update a task. |
| DELETE | v1/tasks/{id} | write | tasks | Delete a task. |
| POST | v1/tasks/{id}/mark-as-done | write | tasks | Mark a task as done. |
| POST | v1/tasks/{id}/mark-as-todo | write | tasks | Mark a task as to do. |
| GET | v1/users | read | users | List users. |
| GET | v1/users/me | read | users | Get the current user. |
| GET | v1/users/{id} | read | users | Get a user. |
| GET | v1/views | read | views | List views. |
| POST | v1/views | write | views | Create a view. |
| GET | v1/views/{id} | read | views | Get a view. |
| PATCH | v1/views/{id} | write | views | Update a view. |
| DELETE | v1/views/{id} | write | views | Delete a view. |
| GET | v1/webhooks | read | webhooks | List webhooks. |
| POST | v1/webhooks | write | webhooks | Create a webhook. |
| GET | v1/webhooks/{id} | read | webhooks | Get a webhook. |
| PATCH | v1/webhooks/{id} | write | webhooks | Update a webhook. |
| DELETE | v1/webhooks/{id} | write | webhooks | Delete a webhook. |
