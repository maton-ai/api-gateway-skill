# Mem0

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `mem0`
**Upstream base URL:** `api.mem0.ai`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.mem0.ai/v1/memories/`
- Gateway: `api.maton.ai/mem0/v1/memories/`

Every Mem0 path ends in `/`; the gateway adds it if you leave it off.

The connection holds a Mem0 API key, from the API Keys page of the Mem0 dashboard. The gateway sends it as `Authorization: Token <key>`. The key belongs to one organization and project, so calls don't need `org_id` or `project_id`. The connection's metadata holds the `org_id`, `project_id`, and the account `email`.

### Account

#### Check the Key

```bash
maton api '/mem0/v1/ping/'
```

**Response:**
```json
{"status": "ok", "org_id": "org_abc123", "project_id": "proj_abc123", "user_email": "you@example.com"}
```

#### Usage Statistics

```bash
maton api '/mem0/v1/stats/'
```

**Response:**
```json
{
  "total_memories": 4,
  "total_add_events": 8,
  "total_retrieval_events": 6,
  "total_api_retrieval_events": 42,
  "total_retrieval_events_limit": 1000,
  "total_users_with_memories": 1,
  "total_agents_with_memories": 0,
  "total_runs_with_memories": 0
}
```

`total_retrieval_events_limit` is the plan's monthly list-and-search quota.

### Memories

#### Add Memories

```bash
maton api '/mem0/v1/memories/' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"messages": [{"role": "user", "content": "I'm vegetarian and allergic to peanuts."}], "user_id": "user-123", "metadata": {"source": "chat"}}
JSON
```

**Response:**
```json
[{"message": "Memory processing has been queued for background execution", "status": "PENDING", "event_id": "f443f5f0-3368-45af-aae5-1c1689ed1185"}]
```

Mem0 reads the messages and extracts memories in the background; they appear in lists a few seconds later, and `GET v1/event/{event_id}/` shows the result. Scope memories with one or more of `user_id`, `agent_id`, `app_id`, and `run_id`; `metadata` is stored with each memory and can be filtered on. `"infer": false` stores the message text as is instead of extracting, at once, and returns `{"results": [{"id": "...", "event": "ADD", "memory": "..."}]}`. `POST v3/memories/add/` takes the same body and returns `{"event_id": "...", "status": "PENDING"}`. `"async_mode": false` is deprecated.

#### List Memories

```bash
maton api '/mem0/v1/memories/?user_id=user-123'
```

**Response:**
```json
[
  {
    "id": "17d8401d-e1f9-4a19-a50f-ffa220562c56",
    "memory": "User follows a vegetarian diet",
    "user_id": "user-123",
    "metadata": {"source": "chat", "attributed_to": "user"},
    "categories": ["food", "health"],
    "created_at": "2026-12-06T03:49:21-08:00",
    "updated_at": "2026-12-06T03:49:28-08:00",
    "expiration_date": null,
    "lifecycle_state": "active"
  }
]
```

A list needs one of `user_id`, `agent_id`, `app_id`, or `run_id`; without one Mem0 returns `400`.

#### List Memories by Filters

```bash
maton api '/mem0/v3/memories/' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"filters": {"AND": [{"user_id": "user-123"}, {"categories": {"contains": "food"}}]}, "page": 1, "page_size": 50}
JSON
```

**Response:**
```json
{"count": 4, "next": null, "previous": null, "results": [{"id": "17d8401d-e1f9-4a19-a50f-ffa220562c56", "memory": "User follows a vegetarian diet", "user_id": "user-123", "categories": ["food", "health"]}]}
```

A read despite the `POST`. `filters` combines conditions with `AND`, `OR`, and `NOT` over `user_id`, `agent_id`, `app_id`, `run_id`, `categories`, `metadata`, and `created_at`/`updated_at` (with `gte`, `lte`, and similar operators). `POST v2/memories/` takes the same filters and returns a plain list without paging; an empty `filters` returns `400`.

#### Search Memories

```bash
maton api '/mem0/v3/memories/search/' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "What can this user eat?", "filters": {"user_id": "user-123"}, "top_k": 5}
JSON
```

**Response:**
```json
{
  "results": [
    {
      "id": "17d8401d-e1f9-4a19-a50f-ffa220562c56",
      "memory": "User follows a vegetarian diet",
      "user_id": "user-123",
      "score": 0.1763,
      "score_breakdown": {"semantic": 0.4408, "bm25": 0.0, "entity": 0.0},
      "categories": ["food", "health"]
    }
  ]
}
```

A read despite the `POST`, ranked by relevance. `POST v2/memories/search/` takes the same body and returns a plain list with `score`; `threshold` drops weaker matches.

#### Get, Update, or Delete a Memory

```bash
maton api '/mem0/v1/memories/{memory_id}/'
maton api '/mem0/v1/memories/{memory_id}/' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"text": "Is vegan and allergic to peanuts"}
JSON
maton api '/mem0/v1/memories/{memory_id}/' -X DELETE
```

**Note:** `{memory_id}` stands for a real value; fill it in before sending the request.

`PUT` replaces the memory's text (and `metadata` if sent) and returns the updated memory. `DELETE` removes it permanently.

#### Memory History

```bash
maton api '/mem0/v1/memories/{memory_id}/history/'
```

**Note:** `{memory_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
[
  {
    "id": "4dcbf6c0-2f18-4e15-90d2-6e9b3be87dfd",
    "memory_id": "9ec7aee7-672d-44aa-aff2-c61ce8630e92",
    "event": "UPDATE",
    "old_memory": "User prefers window seats on flights",
    "new_memory": "Prefers aisle seats on flights",
    "input": [{"role": "user", "content": "I prefer window seats on flights."}],
    "user_id": "user-123",
    "created_at": "2026-12-06T03:49:23-08:00"
  }
]
```

`event` is `ADD`, `UPDATE`, or `DELETE`; `input` holds the messages that produced the change.

#### Batch Update or Delete

```bash
maton api '/mem0/v1/batch/' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"memories": [{"memory_id": "17d8401d-e1f9-4a19-a50f-ffa220562c56", "text": "Is vegan"}]}
JSON
maton api '/mem0/v1/batch/' -X DELETE -H 'Content-Type: application/json' --input - <<'JSON'
{"memories": [{"memory_id": "17d8401d-e1f9-4a19-a50f-ffa220562c56"}, {"memory_id": "9ec7aee7-672d-44aa-aff2-c61ce8630e92"}]}
JSON
```

**Response** (delete):
```json
{"message": "Successfully deleted 2 memories"}
```

Up to 1,000 memories per call.

#### Delete All of an Entity's Memories

```bash
maton api '/mem0/v1/memories/?user_id=user-123' -X DELETE
```

**Response:**
```json
{"message": "Delete in progress. This may take some time.", "event_id": "d9b86dbb-6583-4248-8aea-e466bf672df2"}
```

Removes every memory of that `user_id` (or `agent_id`, `app_id`, `run_id`) in the background, permanently.

### Entities

```bash
maton api '/mem0/v1/entities/'
maton api '/mem0/v2/entities/user/{user_id}/'
maton api '/mem0/v2/entities/user/{user_id}/' -X DELETE
```

**Note:** `{user_id}` stands for a real value; fill it in before sending the request.

**Response** (`v1/entities/`):
```json
{
  "count": 1,
  "next": null,
  "results": [
    {"id": "12628144", "name": "user-123", "type": "user", "metadata": null, "created_at": "2026-12-06T03:49:21-08:00"}
  ],
  "total_users": 1,
  "total_agents": 0,
  "total_apps": 0,
  "total_runs": 0
}
```

Entities are the users, agents, apps, and runs that have memories; the type in the path is `user`, `agent`, `app`, or `run`. Deleting an entity removes it and all its memories in the background.

### Events

```bash
maton api '/mem0/v1/events/?page_size=20'
maton api '/mem0/v1/event/{event_id}/'
```

**Note:** `{event_id}` stands for a real value; fill it in before sending the request.

**Response** (one event):
```json
{
  "id": "93004c2e-8721-40da-a2c5-4e40fd4f49f8",
  "event_type": "ADD",
  "status": "SUCCEEDED",
  "payload": {"user_id": "user-123", "messages": [{"role": "user", "content": "My dog is named Biscuit."}]},
  "results": [{"id": "64298b97-0b29-47e0-8eaf-50d51ab81421", "event": "ADD", "data": {"memory": "User has a dog named Biscuit"}, "user_id": "user-123"}],
  "completed_at": "2026-12-06T11:50:11.740179+00:00"
}
```

Events record each add, update, search, and delete, with what it produced. The list pages with `page` and `page_size`; `next` is a full Mem0 URL, so call its path and query through the gateway.

### Organizations, Projects, and Webhooks

```bash
maton api '/mem0/api/v1/orgs/organizations/'
maton api '/mem0/api/v1/orgs/organizations/{org_id}/projects/'
maton api '/mem0/api/v1/webhooks/projects/{project_id}/'
```

**Note:** `{org_id}` and `{project_id}` stand for real values; fill each of them in before sending the request.

**Response** (organizations):
```json
[{"org_id": "org_abc123", "name": "acme-org", "is_default": true, "owner_pricing_plan": "FREE", "user_role": "OWNER", "members": [{"username": "alexlee", "role": "OWNER"}]}]
```

Projects carry their custom categories and instructions. `POST api/v1/webhooks/projects/{project_id}/` with `url`, `name`, and `event_types` (such as `memory_add`, `memory_update`, `memory_delete`) sends memory events to that URL, so create one only for a URL the user controls. Member endpoints add or remove people from an organization or project.

### More Endpoints

The connection reaches the rest of the Mem0 API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/mem0#permissions. They include memory summaries (`POST v1/summary/`), exports (`POST v1/exports/` and `v1/exports/get/`), entity profiles, feedback, and Dream synthesis runs.

### Notes

- **Quota:** on the free plan, list and search calls count against 1,000 a month. Responses carry `x-quota-limit`, `x-quota-remaining`, and `x-quota-reset`.
- **Errors:** `400` a missing filter or bad body (v1 returns a JSON array of messages, v2 `{"error": ...}`), `401` a wrong key, `404` not found.

### Resources

- [Mem0 API reference](https://docs.mem0.ai/api-reference)
- [Mem0 connection guide](https://www.maton.ai/docs/connections/mem0)
- [Maton CLI Manual](https://cli.maton.ai/manual)
