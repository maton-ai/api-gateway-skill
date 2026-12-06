# Amplitude access policy

An access policy limits which endpoints Amplitude connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/amplitude#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Amplitude: its 40 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create amplitude --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/2/composition"},
    {"method": "GET", "path": "api/2/deletions/users"},
    {"method": "GET", "path": "api/2/events/list"},
    {"method": "GET", "path": "api/2/events/segmentation"},
    {"method": "GET", "path": "api/2/export"},
    {"method": "GET", "path": "api/2/funnels"},
    {"method": "GET", "path": "api/2/lookup_table"},
    {"method": "GET", "path": "api/2/lookup_table/{id}"},
    {"method": "GET", "path": "api/2/realtime"},
    {"method": "GET", "path": "api/2/retention"},
    {"method": "GET", "path": "api/2/revenue/ltv"},
    {"method": "GET", "path": "api/2/sessions/average"},
    {"method": "GET", "path": "api/2/sessions/length"},
    {"method": "GET", "path": "api/2/sessions/peruser"},
    {"method": "GET", "path": "api/2/taxonomy/category"},
    {"method": "GET", "path": "api/2/taxonomy/category/{id}"},
    {"method": "GET", "path": "api/2/taxonomy/event"},
    {"method": "GET", "path": "api/2/taxonomy/event-property"},
    {"method": "GET", "path": "api/2/taxonomy/event-property/{id}"},
    {"method": "GET", "path": "api/2/taxonomy/event/{id}"},
    {"method": "GET", "path": "api/2/taxonomy/group-property"},
    {"method": "GET", "path": "api/2/taxonomy/group-property/{id}"},
    {"method": "GET", "path": "api/2/taxonomy/user-property"},
    {"method": "GET", "path": "api/2/taxonomy/user-property/{id}"},
    {"method": "GET", "path": "api/2/useractivity"},
    {"method": "GET", "path": "api/2/users"},
    {"method": "GET", "path": "api/2/usersearch"},
    {"method": "GET", "path": "api/3/annotation-categories"},
    {"method": "GET", "path": "api/3/annotation-categories/{id}"},
    {"method": "GET", "path": "api/3/annotations"},
    {"method": "GET", "path": "api/3/annotations/{id}"},
    {"method": "GET", "path": "api/3/chart/{id}/csv"},
    {"method": "GET", "path": "api/3/chart/{id}/query"},
    {"method": "GET", "path": "api/3/cohorts"},
    {"method": "GET", "path": "api/3/cohorts/usage"},
    {"method": "GET", "path": "api/3/lookup_table"},
    {"method": "GET", "path": "api/3/lookup_table/{id}"},
    {"method": "GET", "path": "api/3/lookup_table/{id}/csv"},
    {"method": "GET", "path": "api/5/cohorts/request-status/{id}"},
    {"method": "GET", "path": "api/5/cohorts/request/{id}/file"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/amplitude#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Amplitude endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | 2/httpapi | write | ingestion | Send events (HTTP V2 API). JSON body; the connection adds api_key. |
| GET | api/2/composition | read | dashboard | Get user composition by a property. |
| GET | api/2/deletions/users | read | user privacy | List user deletion jobs. |
| POST | api/2/deletions/users | write | user privacy | Request deletion of users' data. |
| DELETE | api/2/deletions/users/{id}/{id} | write | user privacy | Remove a user from a pending deletion job. |
| GET | api/2/events/list | read | dashboard | List events with this week's totals. |
| GET | api/2/events/segmentation | read | dashboard | Get event segmentation data. |
| GET | api/2/export | read | export | Export raw event data for a time range. |
| GET | api/2/funnels | read | dashboard | Get funnel conversion data. |
| GET | api/2/lookup_table | read | lookup tables | List lookup tables (v1, deprecated). |
| GET | api/2/lookup_table/{id} | read | lookup tables | Retrieve a lookup table (v1, deprecated). |
| POST | api/2/lookup_table/{id} | write | lookup tables | Create a lookup table (v1, deprecated). |
| PATCH | api/2/lookup_table/{id} | write | lookup tables | Update a lookup table (v1, deprecated). |
| DELETE | api/2/lookup_table/{id} | write | lookup tables | Delete a lookup table (v1, deprecated). |
| GET | api/2/realtime | read | dashboard | Get real-time active users. |
| POST | api/2/release | write | releases | Create a release. |
| GET | api/2/retention | read | dashboard | Get retention data. |
| GET | api/2/revenue/ltv | read | dashboard | Get revenue lifetime value. |
| GET | api/2/sessions/average | read | dashboard | Get average session length. |
| GET | api/2/sessions/length | read | dashboard | Get the session length distribution. |
| GET | api/2/sessions/peruser | read | dashboard | Get average sessions per user. |
| GET | api/2/taxonomy/category | read | taxonomy | List event categories. |
| POST | api/2/taxonomy/category | write | taxonomy | Create an event category. |
| GET | api/2/taxonomy/category/{id} | read | taxonomy | Retrieve an event category. |
| PUT | api/2/taxonomy/category/{id} | write | taxonomy | Update an event category. |
| DELETE | api/2/taxonomy/category/{id} | write | taxonomy | Delete an event category. |
| GET | api/2/taxonomy/event | read | taxonomy | List event types. |
| POST | api/2/taxonomy/event | write | taxonomy | Create an event type. |
| GET | api/2/taxonomy/event-property | read | taxonomy | List event propertys. |
| POST | api/2/taxonomy/event-property | write | taxonomy | Create an event property. |
| GET | api/2/taxonomy/event-property/{id} | read | taxonomy | Retrieve an event property. |
| PUT | api/2/taxonomy/event-property/{id} | write | taxonomy | Update an event property. |
| DELETE | api/2/taxonomy/event-property/{id} | write | taxonomy | Delete an event property. |
| POST | api/2/taxonomy/event-property/{id}/restore | write | taxonomy | Restore a deleted event property. |
| GET | api/2/taxonomy/event/{id} | read | taxonomy | Retrieve an event type. |
| PUT | api/2/taxonomy/event/{id} | write | taxonomy | Update an event type. |
| DELETE | api/2/taxonomy/event/{id} | write | taxonomy | Delete an event type. |
| POST | api/2/taxonomy/event/{id}/restore | write | taxonomy | Restore a deleted event type. |
| GET | api/2/taxonomy/group-property | read | taxonomy | List group propertys. |
| POST | api/2/taxonomy/group-property | write | taxonomy | Create a group property. |
| GET | api/2/taxonomy/group-property/{id} | read | taxonomy | Retrieve a group property. |
| PUT | api/2/taxonomy/group-property/{id} | write | taxonomy | Update a group property. |
| DELETE | api/2/taxonomy/group-property/{id} | write | taxonomy | Delete a group property. |
| GET | api/2/taxonomy/user-property | read | taxonomy | List user propertys. |
| POST | api/2/taxonomy/user-property | write | taxonomy | Create an user property. |
| GET | api/2/taxonomy/user-property/{id} | read | taxonomy | Retrieve an user property. |
| PUT | api/2/taxonomy/user-property/{id} | write | taxonomy | Update an user property. |
| DELETE | api/2/taxonomy/user-property/{id} | write | taxonomy | Delete an user property. |
| POST | api/2/taxonomy/user-property/{id}/restore | write | taxonomy | Restore a deleted user property. |
| GET | api/2/useractivity | read | dashboard | Get a user's summary and recent events. |
| GET | api/2/users | read | dashboard | Get active or new user counts. |
| GET | api/2/usersearch | read | dashboard | Search users by user ID, device ID or Amplitude ID. |
| GET | api/3/annotation-categories | read | annotations | List annotation categories. |
| POST | api/3/annotation-categories | write | annotations | Create an annotation category. |
| PUT | api/3/annotation-categories/bulk/{id} | write | annotations | Move annotations to a category in bulk. |
| GET | api/3/annotation-categories/{id} | read | annotations | Retrieve an annotation category. |
| PUT | api/3/annotation-categories/{id} | write | annotations | Update an annotation category. |
| DELETE | api/3/annotation-categories/{id} | write | annotations | Delete an annotation category. |
| GET | api/3/annotations | read | annotations | List chart annotations. |
| POST | api/3/annotations | write | annotations | Create a chart annotation. |
| GET | api/3/annotations/{id} | read | annotations | Retrieve a chart annotation. |
| PUT | api/3/annotations/{id} | write | annotations | Update a chart annotation. |
| DELETE | api/3/annotations/{id} | write | annotations | Delete a chart annotation. |
| GET | api/3/chart/{id}/csv | read | dashboard | Download a saved chart's results as CSV. |
| GET | api/3/chart/{id}/query | read | dashboard | Get the results of a saved chart. |
| GET | api/3/cohorts | read | cohorts | List behavioral cohorts. |
| POST | api/3/cohorts/membership | write | cohorts | Add or remove cohort members. |
| POST | api/3/cohorts/upload | write | cohorts | Upload a cohort. |
| GET | api/3/cohorts/usage | read | cohorts | Get cohort download usage. |
| GET | api/3/lookup_table | read | lookup tables | List lookup tables. |
| GET | api/3/lookup_table/{id} | read | lookup tables | Retrieve a lookup table. |
| POST | api/3/lookup_table/{id} | write | lookup tables | Create a lookup table. |
| PATCH | api/3/lookup_table/{id} | write | lookup tables | Update a lookup table. |
| DELETE | api/3/lookup_table/{id} | write | lookup tables | Delete a lookup table. |
| GET | api/3/lookup_table/{id}/csv | read | lookup tables | Download a lookup table as CSV. |
| GET | api/5/cohorts/request-status/{id} | read | cohorts | Check a cohort download request. |
| GET | api/5/cohorts/request/{id} | write | cohorts | Request a cohort's members for download. Kept out of read: it starts a cohort export job. |
| GET | api/5/cohorts/request/{id}/file | read | cohorts | Download a cohort's members. |
| POST | attribution | write | ingestion | Send attribution events from an ad network. Form body; the connection adds api_key. |
| POST | batch | write | ingestion | Send events in bulk (Batch Event Upload). JSON body; the connection adds api_key. |
| POST | groupidentify | write | ingestion | Set group properties. Form body; the connection adds api_key. |
| POST | identify | write | ingestion | Set user properties without sending an event. Form body; the connection adds api_key. |
