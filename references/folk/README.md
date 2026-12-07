# folk

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `folk`
**Upstream base URL:** `api.folk.app`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.folk.app/v1/people`
- Gateway: `api.maton.ai/folk/v1/people`

The connection holds a folk API key, created in folk under Settings → API → Create API key; keys start with `FOLK`. The gateway sends it as a Bearer token and strips a trailing slash, which folk rejects with `422`. A key belongs to one workspace and acts as the user who created it. The connection's metadata holds the user's `user_id`, `name`, and `email`, read from `v1/users/me`.

Paths start with `v1/`. Responses wrap their result in `data`; lists put their records in `data.items`, with a `pagination` object for the next page.

### Users

#### Get the Current User

```bash
maton api '/folk/v1/users/me'
```

**Response:**
```json
{"data": {"id": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "fullName": "Alex Lee", "email": "you@example.com"}}
```

`GET v1/users` lists the workspace's users in the same shape; `v1/users/{user_id}` returns one.

### People

#### List People

```bash
maton api '/folk/v1/people?limit=20'
maton api '/folk/v1/people?filter%5Bemails%5D%5Beq%5D=sam@example.com'
```

**Query parameters:**
- `limit` - Up to 100
- `cursor` - From `pagination.nextLink`, for the next page
- `filter[{field}][{operator}]` - Filter, with the brackets URL-encoded: `eq`, `not_eq`, `like`, `not_like`, `empty`, and `not_empty`, plus `gt` and `lt` on dates and numbers. Fields include `fullName`, `emails`, `jobTitle`, `groups`, `companies`, `createdAt`, and `customFieldValues.{group_id}.{field name}`
- `combinator` - `and` (default) or `or`

**Response:**
```json
{
  "data": {
    "items": [
      {
        "id": "per_6700d9b6-7d9f-4501-8dfc-19903a4c83bb",
        "firstName": "Sam",
        "lastName": "Park",
        "fullName": "Sam Park",
        "description": "",
        "jobTitle": "CTO",
        "birthday": null,
        "emails": ["sam@example.com"],
        "phones": ["+15555550101"],
        "urls": [],
        "addresses": [],
        "companies": [{"id": "com_334bd2b9-458e-4092-8882-88b39b3877d6", "name": "Acme"}],
        "groups": [{"id": "grp_b784e3b7-89ea-46a4-8c75-80c04621c759", "name": "Leads"}],
        "customFieldValues": {"grp_b784e3b7-89ea-46a4-8c75-80c04621c759": {"Status": "Lead", "Deal value": "8000", "Channel": "Website"}},
        "interactionMetadata": {"workspace": {"approximateCount": 3, "lastInteractedAt": "2026-12-03T00:55:46.158Z"}},
        "createdAt": "2026-12-04T00:55:45.852Z",
        "createdBy": {"id": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "fullName": "Alex Lee", "email": "you@example.com"}
      }
    ],
    "pagination": {"nextLink": "https://api.folk.app/v1/people?limit=20&cursor=eyJvZmZzZXQiOjJ9"}
  }
}
```

`nextLink` points at `api.folk.app`; pass its `cursor` to the same gateway path instead of calling it. An empty `pagination` means the last page. `GET v1/people/{person_id}` returns one person.

#### Search People

```bash
maton api '/folk/v1/people/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"combinator": "or", "filter": {"fullName": {"like": "Sam"}, "emails": {"like": "acme"}}, "limit": 20}
JSON
```

A read despite the `POST`, returning the same shape as the list. `filter` maps each field to `{operator: value}` with the operators above. There is no free-text `query`: an unknown key is ignored and returns everyone.

#### Create a Person

```bash
maton api '/folk/v1/people' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"firstName": "Sam", "lastName": "Park", "jobTitle": "CTO", "emails": ["sam@example.com"], "groups": [{"id": "{group_id}"}], "customFieldValues": {"{group_id}": {"Status": "Lead"}}}
JSON
```

**Note:** `{group_id}` stands for a real value; fill it in before sending the request.

Returns the person. folk links a company from the email's domain (here a new company `Example Domain` for `example.com`) unless `companies` is sent; delete that company too if it was only a test. Custom fields belong to a group, so the person must be in that group, and field names come from [Group Custom Fields](#group-custom-fields).

#### Update or Delete a Person

```bash
maton api '/folk/v1/people/{person_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"jobTitle": "VP Engineering"}
JSON
maton api '/folk/v1/people/{person_id}' -X DELETE
```

**Note:** `{person_id}` stands for a real value; fill it in before sending the request.

`PATCH` changes only the fields sent, but a list field (`emails`, `phones`, `urls`, `companies`, `groups`) replaces the whole list. `DELETE` returns `{"data": {"id": "per_..."}}` and also removes the person's logged interactions.

#### Batch Create, Update, or Delete

```bash
maton api '/folk/v1/people/batch/delete' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"records": [{"id": "{person_id}"}]}
JSON
```

**Note:** `{person_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"data": {"results": [{"status": "succeeded", "data": {"id": "per_60aef673-78c2-48f9-9281-2fcd448c2e91"}}]}}
```

`batch/create` and `batch/update` take `records` with the same fields as single creates and updates (plus `id` for updates); each record gets its own `status`.

### Companies

```bash
maton api '/folk/v1/companies?limit=20'
maton api '/folk/v1/companies/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"filter": {"name": {"like": "Acme"}}}
JSON
```

**Response:**
```json
{
  "data": {
    "items": [
      {"id": "com_334bd2b9-458e-4092-8882-88b39b3877d6", "name": "Acme", "description": "", "industry": null, "employeeRange": null, "fundingRaised": null, "emails": ["contact@acme.example"], "phones": [], "urls": ["https://www.acme.example"], "addresses": [], "groups": [{"id": "grp_b784e3b7-89ea-46a4-8c75-80c04621c759", "name": "Leads"}], "customFieldValues": {}}
    ],
    "pagination": {}
  }
}
```

Companies take the same filters, `POST`, `PATCH`, `DELETE`, and `batch/*` endpoints as people under `v1/companies`.

### Groups

#### List Groups

```bash
maton api '/folk/v1/groups'
```

**Response:**
```json
{"data": {"items": [{"id": "grp_b784e3b7-89ea-46a4-8c75-80c04621c759", "name": "Leads", "visibility": "public", "emoji": "🤑", "createdBy": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8"}], "pagination": {}}}
```

`POST v1/groups` creates a group and `PATCH v1/groups/{group_id}` renames one. Contacts join a group through their own `groups` field.

#### Group Members

```bash
maton api '/folk/v1/groups/{group_id}/members'
```

**Note:** `{group_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"data": {"items": [{"id": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "fullName": "Alex Lee", "email": "you@example.com", "role": "owner"}], "pagination": {}}}
```

Members are the workspace users who can see the group, not its contacts. `POST`, `PATCH`, and `DELETE .../members/{user_id}` share the group or change a member's role.

#### Group Custom Fields

```bash
maton api '/folk/v1/groups/{group_id}/custom-fields/person'
```

**Note:** `{group_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "data": {
    "items": [
      {"name": "Status", "type": "singleSelect", "options": [{"id": "gcfo_257c42f4-1818-4f23-bfd7-311228a4b750", "label": "Lead", "color": "#5738ff"}, {"id": "gcfo_86948cf7-dcbb-4110-b703-2d76767c9aab", "label": "Qualified", "color": "#4a90e2"}]},
      {"name": "Closed date", "type": "dateField"},
      {"name": "Deal value", "type": "numericField", "config": {"format": "currency", "currency": "USD"}}
    ]
  }
}
```

The last path segment is `person`, `company`, or a custom object type. A select field takes the option's `label`. `POST` on the same path creates a field and `PATCH .../{field_name}` changes one.

#### Custom Objects

```bash
maton api '/folk/v1/groups/{group_id}/{object_type}?limit=20'
```

**Note:** `{group_id}` and `{object_type}` stand for real values; fill each of them in before sending the request.

Objects such as deals live in a group under their type's name. A group without that type returns `404` "The group has no object type." Objects have `GET .../{object_id}`, `POST`, `PATCH`, `DELETE`, `search`, and `batch/*` like people.

### Contact Notes

#### List Notes

```bash
maton api '/folk/v1/notes?limit=20'
```

**Response:**
```json
{
  "data": {
    "items": [
      {
        "id": "nte_4f27690c-1b0d-4d72-8bf4-870a19501f83",
        "entity": {"id": "per_6700d9b6-7d9f-4501-8dfc-19903a4c83bb", "entityType": "person", "fullName": "Sam Park"},
        "content": "Evaluating us against two other tools; follow up next week.",
        "visibility": "public",
        "author": {"type": "user", "id": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "fullName": "Alex Lee", "email": "you@example.com", "deleted": false},
        "parentNote": null,
        "createdAt": "2026-12-04T00:55:46.145Z"
      }
    ],
    "pagination": {}
  }
}
```

#### Create, Update, or Delete a Note

```bash
maton api '/folk/v1/notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"entity": {"id": "{person_id}"}, "visibility": "public", "content": "Met at the conference; interested in the team plan."}
JSON
maton api '/folk/v1/notes/{note_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"content": "Met at the conference; wants the team plan."}
JSON
maton api '/folk/v1/notes/{note_id}' -X DELETE
```

**Note:** `{person_id}` and `{note_id}` stand for real values; fill each of them in before sending the request.

`entity.id` is a person, company, or object ID. `visibility` is `public` (the whole workspace) or `private`. Create and update return the note; delete returns its `id`.

### Tasks

```bash
maton api '/folk/v1/tasks?limit=20'
maton api '/folk/v1/tasks' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Send proposal", "dueAt": "2026-12-10", "entity": {"id": "{person_id}"}}
JSON
maton api '/folk/v1/tasks/{task_id}/mark-as-done' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"completedAt": "2026-12-06T18:50:00Z"}
JSON
```

**Note:** `{person_id}` and `{task_id}` stand for real values; fill each of them in before sending the request.

**Response** (create):
```json
{
  "data": {
    "id": "tsk_0f8c9bf1-c0ef-460f-b679-494104860bb8",
    "title": "Send proposal",
    "description": null,
    "entity": {"id": "per_60aef673-78c2-48f9-9281-2fcd448c2e91", "entityType": "person", "fullName": "Sam Park"},
    "dueAt": "2026-12-10",
    "dueTime": null,
    "completedAt": null,
    "isPublic": true,
    "assignedUsers": [{"id": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "fullName": "Alex Lee", "email": "you@example.com"}],
    "recurrenceFrequency": null
  }
}
```

`entity` is required; `dueAt` is a date (`YYYY-MM-DD`). `mark-as-done` needs `completedAt`; `mark-as-todo` reopens a task. `PATCH` and `DELETE v1/tasks/{task_id}` update and delete one. Reminders (`v1/reminders`) are deprecated and will be removed on 2027-02-13; use tasks.

### Interactions

```bash
maton api '/folk/v1/interactions?entity.id={person_id}&timeframe=past'
maton api '/folk/v1/interactions' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"entity": {"id": "{person_id}"}, "type": "call", "title": "Intro call", "content": "Walked through pricing.", "dateTime": "2026-12-05T15:00:00Z"}
JSON
```

**Note:** `{person_id}` stands for a real value; fill it in before sending the request.

**Response** (list):
```json
{
  "data": {
    "items": [
      {
        "id": "lit_0a17e513-db89-4c88-a37c-a0056ce6d382",
        "interactionType": "logged",
        "type": "call",
        "title": "Intro call",
        "content": "Walked through pricing.",
        "dateTime": "2026-12-05T15:00:00+00:00",
        "from": {"type": "user", "value": "usr_a051c624-db64-4de2-b0ce-ac965989c2c8", "name": "Alex Lee"},
        "to": {"type": "person", "value": "per_60aef673-78c2-48f9-9281-2fcd448c2e91", "name": "Sam Park"},
        "privacyLevel": "sharedFull"
      }
    ],
    "pagination": {}
  }
}
```

Listing needs `entity.id` (a person or company) and `timeframe` (`past` or `upcoming`); `v1/interactions/past` and `.../upcoming` are the same lists. Interactions include synced emails and meetings as well as logged ones. `PATCH` and `DELETE v1/interactions/{interaction_id}` also take `?entity.id=`.

### Views and Dashboards

```bash
maton api '/folk/v1/views'
maton api '/folk/v1/dashboards'
```

**Response** (`views`):
```json
{
  "data": {
    "items": [
      {"id": "viw_5d57e1e7-d3e6-4cea-91bd-d98a8bf32894", "groupId": "grp_b784e3b7-89ea-46a4-8c75-80c04621c759", "name": "Pipeline", "entityType": "person", "type": "kanban", "groupBy": "customFieldValues.grp_b784e3b7-89ea-46a4-8c75-80c04621c759.Status", "filter": null, "visibleFields": ["companies", "jobTitle"]}
    ]
  }
}
```

Dashboards come back as `{"id": "dsh_...", "name": "Leads dashboard", "groupId": "grp_...", "entityType": "person", "chartCount": 6}`; `v1/dashboards/{dashboard_id}/charts/{chart_id}` returns one chart. Both have `POST`, `PATCH`, and `DELETE`.

### Campaigns

```bash
maton api '/folk/v1/campaigns'
maton api '/folk/v1/campaigns/{campaign_id}/messages'
maton api '/folk/v1/message-senders'
```

**Note:** `{campaign_id}` stands for a real value; fill it in before sending the request.

Campaigns are email sequences sent from a connected mailbox (`message-senders`). `POST v1/campaigns/{campaign_id}/launch` sends to every recipient, `.../stop` stops it, and `.../review`, `.../draft`, and `.../cancel-schedule` move it between states; messages and recipients can be edited before launch.

### Credits and Enrichment

```bash
maton api '/folk/v1/credits'
```

**Response:**
```json
{
  "data": {
    "items": [
      {"feature": "person_enrichment", "scope": "workspace", "used": 0, "limit": 50, "periodStart": "2026-12-04T00:55:44.370Z", "periodEnd": "2027-01-04T00:55:44.370Z"},
      {"feature": "messages", "scope": "user", "used": 0, "limit": 1000, "periodStart": "2026-12-04T00:55:44.370Z", "periodEnd": "2027-01-04T00:55:44.370Z"}
    ]
  }
}
```

`POST v1/person-enrichments` enriches people and spends `person_enrichment` credits; `GET v1/person-enrichments/{enrichment_id}` shows the result.

### Webhooks

```bash
maton api '/folk/v1/webhooks'
```

`POST v1/webhooks` with a `url` and the events to send delivers contact changes to that URL, so create one only for a URL the user controls. `PATCH` and `DELETE v1/webhooks/{webhook_id}` change or remove it.

### Notes

- **Errors:** `400` or `422` an invalid request (`{"error": {"code": "...", "message": "...", "requestId": "..."}}`, with `details.issues` on a `422`), `401` a wrong or deleted key, `404` not found, `429` rate limited.
- **Rate limits:** 600 requests a minute per key, with bursts of up to 20 requests every 2 seconds; `x-ratelimit-limit`, `x-ratelimit-remaining`, and `x-ratelimit-reset` headers show where a key stands.
- **IDs** are strings with a type prefix, such as `per_` for people, `com_` for companies, `grp_` for groups, and `usr_` for users.

### Resources

- [folk API documentation](https://developer.folk.app/)
- [folk connection guide](https://www.maton.ai/docs/connections/folk)
- [Maton CLI Manual](https://cli.maton.ai/manual)
