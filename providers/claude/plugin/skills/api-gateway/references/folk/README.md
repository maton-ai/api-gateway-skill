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

```bash
maton api '/folk/v1/users/me'
maton api '/folk/v1/users'
```

**Response:**
```json
{
  "data": {"id": "usr_9f1c2a7e", "fullName": "Alex Lee", "email": "you@example.com"}
}
```

### People

#### List People

```bash
maton api '/folk/v1/people?limit=20'
```

**Response:**
```json
{
  "data": {
    "items": [
      {
        "id": "per_3b8d0c41",
        "firstName": "Sam",
        "lastName": "Park",
        "fullName": "Sam Park",
        "jobTitle": "CTO",
        "emails": ["sam@example.com"],
        "phones": [],
        "companies": [{"id": "com_5e2a9b10", "name": "Acme"}],
        "groups": [{"id": "grp_7c4f1d22", "name": "Customers"}],
        "customFieldValues": {}
      }
    ],
    "pagination": {"nextLink": "…/v1/people?limit=20&cursor=abc123"}
  }
}
```

`limit` is up to 100. For the next page, pass the `cursor` from `pagination.nextLink` to the same gateway path; `nextLink` itself points at `api.folk.app`, so don't call it directly. No `nextLink` means the last page. `GET v1/people/{person_id}` returns one person. To filter, add `filter[{field}][{operator}]={value}` query parameters, such as `filter[emails][eq]=sam@example.com` (URL-encode the brackets), combined with `combinator=and` (default) or `or`.

#### Create or Update a Person

```bash
maton api '/folk/v1/people' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"firstName": "Sam", "lastName": "Park", "jobTitle": "CTO", "emails": ["sam@example.com"], "companies": [{"name": "Acme"}], "groups": [{"id": "{group_id}"}]}
JSON
maton api '/folk/v1/people/{person_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"jobTitle": "VP Engineering"}
JSON
```

`PATCH` changes only the fields sent, but a list field (`emails`, `phones`, `companies`, `groups`) replaces the whole list. Custom fields are per group: `"customFieldValues": {"{group_id}": {"Stage": "Lead"}}`, with field names from `v1/groups/{group_id}/custom-fields/person`. `DELETE v1/people/{person_id}` deletes the person; `v1/people/batch/create`, `.../batch/update`, and `.../batch/delete` act on many at once.

### Companies and Groups

```bash
maton api '/folk/v1/companies?limit=20'
maton api '/folk/v1/groups'
maton api '/folk/v1/groups/{group_id}/members'
```

Companies work like people (filters, `POST`, `PATCH`, `DELETE`, and batch endpoints under `v1/companies`). Groups organize contacts and carry their own custom fields; `v1/groups/{group_id}/{object_type}` lists a group's custom objects, such as deals.

### Notes, Tasks, and Interactions

```bash
maton api '/folk/v1/notes?limit=20'
maton api '/folk/v1/notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"entity": {"id": "{person_id}"}, "visibility": "public", "content": "Met at the conference; interested in the team plan."}
JSON
maton api '/folk/v1/tasks?limit=20'
maton api '/folk/v1/interactions?limit=20'
```

A note belongs to a person, company, or object (`entity.id`); `visibility` is `public` (the whole workspace) or `private`. `PATCH` and `DELETE v1/notes/{note_id}` update and delete one. Tasks have `POST v1/tasks`, `PATCH`, `DELETE`, and `.../mark-as-done` and `.../mark-as-todo`. Interactions (meetings, calls, messages logged on a contact) are under `v1/interactions`, with `.../past` and `.../upcoming`. Reminders (`v1/reminders`) are deprecated and will be removed on 2027-02-13; use tasks.

### Campaigns, Views, and Webhooks

- **Campaigns:** `GET v1/campaigns`, `v1/campaigns/{campaign_id}`, `.../messages`, `.../variables`, and `v1/message-senders`; `POST v1/campaigns/{campaign_id}/launch` sends it.
- **Views and dashboards:** `v1/views` and `v1/dashboards` (with `.../charts`).
- **Webhooks:** `GET v1/webhooks`; `POST v1/webhooks` sends contact events to its URL.
- **Credits:** `GET v1/credits` returns the workspace's enrichment credits; `v1/person-enrichments` lists and starts enrichments.

### Notes

- **Errors:** `400` or `422` an invalid request (`{"error": {"code": "...", "message": "...", "requestId": "..."}}`, with `details.issues` on a `422`), `401` a wrong or deleted key, `404` not found, `429` rate limited.
- **Rate limits:** 600 requests a minute per key, with bursts of up to 20 requests every 2 seconds; `x-ratelimit-limit`, `x-ratelimit-remaining`, and `x-ratelimit-reset` headers show where a key stands.
- **IDs** are strings with a type prefix, such as `per_` for people, `com_` for companies, `grp_` for groups, and `usr_` for users.

### Resources

- [folk API documentation](https://developer.folk.app/)
- [folk connection guide](https://www.maton.ai/docs/connections/folk)
- [Maton CLI Manual](https://cli.maton.ai/manual)
