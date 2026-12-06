# Mem0 access policy

An access policy limits which endpoints Mem0 connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/mem0#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Mem0: its 36 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create mem0 --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/orgs/organizations/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/members/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/activity/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/config/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/memory/{id}/sources/"},
    {"method": "POST", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/preview/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/runs/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/runs/{id}/memories/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/dream/stats/"},
    {"method": "GET", "path": "api/v1/orgs/organizations/{id}/projects/{id}/members/"},
    {"method": "GET", "path": "api/v1/webhooks/projects/{id}/"},
    {"method": "GET", "path": "v1/entities/"},
    {"method": "GET", "path": "v1/entities/filters/"},
    {"method": "GET", "path": "v1/event/{id}/"},
    {"method": "GET", "path": "v1/events/"},
    {"method": "POST", "path": "v1/exports/get/"},
    {"method": "GET", "path": "v1/memories/"},
    {"method": "GET", "path": "v1/memories/events/"},
    {"method": "POST", "path": "v1/memories/search/"},
    {"method": "GET", "path": "v1/memories/{id}/"},
    {"method": "GET", "path": "v1/memories/{id}/history/"},
    {"method": "GET", "path": "v1/memories/{id}/{id}/"},
    {"method": "GET", "path": "v1/ping/"},
    {"method": "GET", "path": "v1/stats/"},
    {"method": "POST", "path": "v1/summary/"},
    {"method": "GET", "path": "v2/entities/{id}/{id}/"},
    {"method": "GET", "path": "v2/entities/{id}/{id}/profile/"},
    {"method": "POST", "path": "v2/memories/"},
    {"method": "POST", "path": "v2/memories/search/"},
    {"method": "GET", "path": "v2/profiles/jobs/{id}/"},
    {"method": "GET", "path": "v2/profiles/settings/"},
    {"method": "POST", "path": "v3/memories/"},
    {"method": "POST", "path": "v3/memories/search/"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/mem0#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Mem0 endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v1/orgs/organizations/ | read | organizations | List organizations. |
| POST | api/v1/orgs/organizations/ | write | organizations | Create an organization. |
| GET | api/v1/orgs/organizations/{id}/ | read | organizations | Retrieve an organization. |
| DELETE | api/v1/orgs/organizations/{id}/ | write | organizations | Delete an organization. |
| GET | api/v1/orgs/organizations/{id}/members/ | read | organizations | List an organization's members. |
| POST | api/v1/orgs/organizations/{id}/members/ | write | organizations | Add a member to an organization. |
| PUT | api/v1/orgs/organizations/{id}/members/ | write | organizations | Update an organization member's role. |
| DELETE | api/v1/orgs/organizations/{id}/members/ | write | organizations | Remove a member from the organization. |
| GET | api/v1/orgs/organizations/{id}/projects/ | read | projects | List an organization's projects. |
| POST | api/v1/orgs/organizations/{id}/projects/ | write | projects | Create a project. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/ | read | projects | Retrieve a project. |
| PATCH | api/v1/orgs/organizations/{id}/projects/{id}/ | write | projects | Update a project. |
| DELETE | api/v1/orgs/organizations/{id}/projects/{id}/ | write | projects | Delete a project. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/activity/ | read | dream | Retrieve Dream activity. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/config/ | read | dream | Retrieve the Dream configuration. |
| PATCH | api/v1/orgs/organizations/{id}/projects/{id}/dream/config/ | write | dream | Update the Dream configuration. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/memory/{id}/sources/ | read | dream | List the sources of a synthesized memory. |
| POST | api/v1/orgs/organizations/{id}/projects/{id}/dream/preview/ | read | dream | Preview which memories a Dream run would cover. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/runs/ | read | dream | List Dream synthesis runs. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/runs/{id}/memories/ | read | dream | List the memories in a Dream run. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/dream/stats/ | read | dream | Retrieve Dream statistics. |
| GET | api/v1/orgs/organizations/{id}/projects/{id}/members/ | read | projects | List a project's members. |
| POST | api/v1/orgs/organizations/{id}/projects/{id}/members/ | write | projects | Add a member to a project. |
| PUT | api/v1/orgs/organizations/{id}/projects/{id}/members/ | write | projects | Update a project member's role. |
| DELETE | api/v1/orgs/organizations/{id}/projects/{id}/members/ | write | projects | Remove a member from a project. |
| GET | api/v1/webhooks/projects/{id}/ | read | webhooks | List a project's webhooks. |
| POST | api/v1/webhooks/projects/{id}/ | write | webhooks | Create a webhook. |
| PUT | api/v1/webhooks/{id}/ | write | webhooks | Update a webhook. |
| DELETE | api/v1/webhooks/{id}/ | write | webhooks | Delete a webhook. |
| POST | v1/agents/ | write | agents | Create an agent entity. |
| POST | v1/apps/ | write | apps | Create an app entity. |
| PUT | v1/batch/ | write | memories | Update up to 1,000 memories in one call. |
| DELETE | v1/batch/ | write | memories | Delete up to 1,000 memories in one call. |
| GET | v1/entities/ | read | entities | List users, agents, apps and runs that have memories. |
| GET | v1/entities/filters/ | read | entities | List the values available for entity filters. |
| DELETE | v1/entities/{id}/{id}/ | write | entities | Delete an entity and its memories. |
| GET | v1/event/{id}/ | read | events | Retrieve an event. |
| GET | v1/events/ | read | events | List events for the project. |
| POST | v1/exports/ | write | exports | Create an export job from a schema. |
| POST | v1/exports/get/ | read | exports | Retrieve an export's data. |
| POST | v1/feedback/ | write | feedback | Submit feedback on a memory. |
| GET | v1/memories/ | read | memories | List memories for a user, agent, app or run. |
| POST | v1/memories/ | write | memories | Add memories from messages. |
| DELETE | v1/memories/ | write | memories | Delete all memories for a user, agent, app or run. |
| GET | v1/memories/events/ | read | memories | List memory events. |
| POST | v1/memories/search/ | read | memories | Search memories. |
| GET | v1/memories/{id}/ | read | memories | Retrieve a memory. |
| PUT | v1/memories/{id}/ | write | memories | Update a memory. |
| DELETE | v1/memories/{id}/ | write | memories | Delete a memory. |
| GET | v1/memories/{id}/history/ | read | memories | Retrieve a memory's change history. |
| GET | v1/memories/{id}/{id}/ | read | memories | List memories for an entity. |
| GET | v1/ping/ | read | stats | Check the API key and return its organization and project. |
| POST | v1/runs/ | write | runs | Create a run entity. |
| GET | v1/stats/ | read | stats | Retrieve memory statistics. |
| POST | v1/summary/ | read | memories | Summarize memories that match filters. |
| POST | v1/users/ | write | users | Create a user entity. |
| GET | v2/entities/{id}/{id}/ | read | entities | Retrieve an entity. |
| DELETE | v2/entities/{id}/{id}/ | write | entities | Delete an entity and its memories. |
| GET | v2/entities/{id}/{id}/profile/ | read | profiles | Retrieve an entity's profile. |
| POST | v2/memories/ | read | memories | List memories that match filters. |
| POST | v2/memories/search/ | read | memories | Search memories with filters. |
| POST | v2/profiles/jobs/ | write | profiles | Start a profile generation job. |
| GET | v2/profiles/jobs/{id}/ | read | profiles | Retrieve a profile generation job. |
| GET | v2/profiles/settings/ | read | profiles | Retrieve profile settings. |
| POST | v2/profiles/settings/ | write | profiles | Update profile settings. |
| POST | v3/memories/ | read | memories | List memories that match filters (paginated). |
| POST | v3/memories/add/ | write | memories | Add memories from messages. |
| POST | v3/memories/search/ | read | memories | Search memories. |
