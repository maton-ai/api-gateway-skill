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

### Ping

```bash
maton api '/mem0/v1/ping/'
```

**Response:**
```json
{"status": "ok", "org_id": "org_abc123", "project_id": "proj_abc123", "user_email": "you@example.com"}
```

### Add Memories

```bash
maton api '/mem0/v1/memories/' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"messages": [{"role": "user", "content": "I'm vegetarian and allergic to peanuts."}], "user_id": "user-123"}
JSON
```

Mem0 extracts memories in the background, so the response is a queued event; they show up in lists a few seconds later. `GET v1/event/{event_id}/` reports progress.

### List and Search

```bash
maton api '/mem0/v1/memories/?user_id=user-123'
maton api '/mem0/v2/memories/search/' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "What can this user eat?", "filters": {"user_id": "user-123"}}
JSON
```

**Response** (`v1/memories/`):
```json
[{"id": "2f0fbe1d-0000-0000-0000-000000000000", "memory": "Is vegetarian and allergic to peanuts", "user_id": "user-123", "categories": ["food"], "created_at": "2026-12-05T10:00:00Z"}]
```

Lists need one of `user_id`, `agent_id`, `app_id`, or `run_id`. `POST v2/memories/` lists by filters, and it and the search endpoints are read-only even though they're `POST`s.

### Update and Delete

```bash
maton api '/mem0/v1/memories/{memory_id}/' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"text": "Is vegan and allergic to peanuts"}
JSON
maton api '/mem0/v1/memories/{memory_id}/' -X DELETE
```

`GET v1/memories/{memory_id}/history/` shows how a memory changed.

### Notes

- **Quota:** on the free plan, list and search calls count against 1,000 a month. Responses carry `x-quota-limit`, `x-quota-remaining`, and `x-quota-reset`.
- **Errors:** `400` a missing filter or bad body (v1 returns a JSON array of messages, v2 `{"error": ...}`), `401` a wrong key, `404` not found.

### Resources

- [Mem0 API reference](https://docs.mem0.ai/api-reference)
- [Mem0 connection guide](https://www.maton.ai/docs/connections/mem0)
- [Maton CLI Manual](https://cli.maton.ai/manual)
