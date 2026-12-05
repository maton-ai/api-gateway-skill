# Miro

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `miro`
**Upstream base URL:** `api.miro.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.miro.com/v2/boards`
- Gateway: `api.maton.ai/miro/v2/boards`

`maton connection create miro` connects with OAuth. On Miro's consent screen the user picks the team to install into, and the connection reaches the boards of that team. Scopes come from the Miro app itself rather than the connection: `boards:read` and `boards:write` cover the REST API. The connection's metadata holds the user's `user_id` and `name` and the team's `team_id` and `team_name` (Miro's REST API doesn't return the user's email), and `granted_scopes`.

REST paths start with `v2/`. Board IDs end in `=` (`uXjVExample=`); pass them as they are.

### Token Context

```bash
maton api '/miro/v1/oauth-token'
```

**Response:**
```json
{"type": "oauth_token", "scopes": ["boards:read", "boards:write"], "team": {"type": "team", "id": "3458764500000000001", "name": "Acme"}, "user": {"type": "user", "id": "3458764500000000002", "name": "Alex Lee"}}
```

### Boards

```bash
maton api '/miro/v2/boards?limit=20'
maton api '/miro/v2/boards?query=roadmap'
maton api '/miro/v2/boards' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Q3 planning", "description": "Planning board"}
JSON
```

**Response:**
```json
{"data": [{"id": "uXjVExample=", "type": "board", "name": "Q3 planning", "viewLink": "https://miro.com/app/board/uXjVExample=", "createdAt": "2026-12-01T09:00:00Z"}], "total": 1, "size": 1, "offset": 0, "limit": 20}
```

Boards page with `limit` (up to 50) and `offset`. `PATCH v2/boards/{board_id}` renames a board; `DELETE v2/boards/{board_id}` deletes it.

### Items

```bash
maton api '/miro/v2/boards/{board_id}/items?limit=50'
maton api '/miro/v2/boards/{board_id}/items?type=sticky_note&limit=10'
```

Items page with a `cursor` from the previous response; `limit` must be between 10 and 50 (anything lower returns `400`). Filter with `type` (`sticky_note`, `text`, `shape`, `card`, `frame`, `image`, and others).

### Sticky Notes and Shapes

```bash
maton api '/miro/v2/boards/{board_id}/sticky_notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"content": "Ship pricing page", "shape": "square"}, "style": {"fillColor": "light_yellow"}, "position": {"x": 0, "y": 0}}
JSON
```

Each item type has its own endpoints (`sticky_notes`, `texts`, `shapes`, `cards`, `frames`, `connectors`, and so on) with `POST` to create, `PATCH .../{item_id}` to update, and `DELETE .../{item_id}` to delete.

### Notes

- **Errors:** `400` invalid input (including an items `limit` below 10), `401` a revoked authorization, `403` a scope or plan that doesn't allow the call, `404` a missing board or item, `429` rate limited.
- **Rate limits:** Miro gives each user 100,000 credits a minute per app, and each endpoint costs 50 to 2,000 credits. Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
- **Enterprise endpoints** (organizations, projects, audit logs, board export, legal holds) need an Enterprise plan and scopes the Miro app has to request.

### Resources

- [Miro REST API](https://developers.miro.com/reference/api-reference)
- [Miro scopes](https://developers.miro.com/reference/scopes)
- [Maton CLI Manual](https://cli.maton.ai/manual)
