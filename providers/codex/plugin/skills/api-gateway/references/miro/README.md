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

### Authorization Context

```bash
maton api '/miro/v1/oauth-token'
```

**Response:**
```json
{
  "type": "oAuthToken",
  "scopes": ["boards:write", "boards:read"],
  "application": {"type": "application", "name": "Maton", "id": "3458764692540720811"},
  "user": {"type": "user", "name": "Alex Lee", "id": "3458764692539719746"},
  "createdBy": {"type": "user", "name": "Alex Lee", "id": "3458764692539719746"},
  "team": {"type": "team", "name": "Acme", "id": "3458764692539919089"},
  "organization": {"type": "organization", "name": "Acme", "id": "3458764692539919084"}
}
```

Shows what the connection's authorization covers: its scopes, the team it was installed into, and the user. It does not return the token itself.

### Boards

#### List Boards

```bash
maton api '/miro/v2/boards?limit=20'
maton api '/miro/v2/boards?query=roadmap&sort=last_modified'
```

**Query parameters:**
- `query` - Board name contains
- `team_id`, `owner` - Narrow to a team or an owner's user ID
- `sort` - `default`, `last_modified`, `last_opened`, `last_created`, or `alphabetically`
- `limit` - Up to 50; `offset` - Boards to skip

**Response:**
```json
{
  "size": 1,
  "offset": 0,
  "limit": 20,
  "total": 1,
  "type": "list",
  "data": [
    {
      "id": "uXjVEGSSXok=",
      "type": "board",
      "name": "Q3 planning",
      "description": "",
      "viewLink": "https://miro.com/app/board/uXjVEGSSXok=",
      "createdAt": "2026-12-05T09:27:32Z",
      "modifiedAt": "2026-12-05T09:27:32Z",
      "lastOpenedAt": "2026-12-05T09:27:35Z",
      "owner": {"id": "3458764692539719746", "type": "user", "name": "Alex Lee"},
      "currentUserMembership": {"id": "3458764692539719746", "type": "board_member", "name": "Alex Lee", "role": "owner"},
      "team": {"id": "3458764692539919089", "type": "team", "name": "Acme"},
      "sharingPolicy": {"access": "private", "teamAccess": "edit", "organizationAccess": "private", "inviteToAccountAndBoardLinkAccess": "editor"}
    }
  ]
}
```

`total` counts matching boards even after one is deleted from the search index, so it can exceed `data`. `GET v2/boards/{board_id}` returns one board.

#### Create, Rename, or Delete a Board

```bash
maton api '/miro/v2/boards' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Q3 planning", "description": "Planning board"}
JSON
maton api '/miro/v2/boards/{board_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Q3 planning (final)"}
JSON
maton api '/miro/v2/boards/{board_id}' -X DELETE
```

**Note:** `{board_id}` stands for a real value; fill it in before sending the request.

Create (`201`) and rename return the board. A new board is private to its owner within the team unless `policy.sharingPolicy` says otherwise. `DELETE` returns `204` and removes the board and everything on it for every member. `PUT v2/boards?copy_from={board_id}` copies a board.

#### Board Members

```bash
maton api '/miro/v2/boards/{board_id}/members'
```

**Note:** `{board_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"size": 1, "offset": 0, "limit": 20, "total": 1, "type": "list", "data": [{"id": "3458764692539719746", "type": "board_member", "name": "Alex Lee", "role": "owner"}]}
```

`role` is `viewer`, `commenter`, `editor`, `coowner`, or `owner`. `POST v2/boards/{board_id}/members` with `emails` and `role` invites people (they get an email), `PATCH .../members/{member_id}` changes a role, and `DELETE` removes a member.

### Items

#### List Items

```bash
maton api '/miro/v2/boards/{board_id}/items?limit=50'
maton api '/miro/v2/boards/{board_id}/items?type=sticky_note&limit=10'
maton api '/miro/v2/boards/{board_id}/items?parent_item_id={frame_id}&limit=10'
```

**Note:** `{board_id}` and `{frame_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "size": 1,
  "limit": 10,
  "total": 1,
  "type": "cursor-list",
  "data": [
    {
      "id": "3458764692636607098",
      "type": "sticky_note",
      "data": {"content": "Ship pricing page", "shape": "square"},
      "style": {"fillColor": "light_yellow", "textAlign": "center", "textAlignVertical": "middle"},
      "geometry": {"width": 199.0, "height": 228.0},
      "position": {"x": 100.0, "y": 100.0, "origin": "center", "relativeTo": "parent_top_left"},
      "parent": {"id": "3458764692636607162"},
      "createdAt": "2026-12-06T22:43:04Z",
      "createdBy": {"id": "3458764692539719746", "type": "user"},
      "modifiedAt": "2026-12-06T22:43:23Z"
    }
  ]
}
```

`limit` must be between 10 and 50; a lower value returns `400` "minimum items page size is 10". When more items remain the response has a `cursor`; pass it back as `cursor=`. `type` filters by `sticky_note`, `text`, `shape`, `card`, `app_card`, `frame`, `image`, `document`, `embed`, and `connector`; `parent_item_id` lists what's inside a frame. `GET .../items/{item_id}` returns one item of any type.

#### Create a Sticky Note

```bash
maton api '/miro/v2/boards/{board_id}/sticky_notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"content": "Ship pricing page", "shape": "square"}, "style": {"fillColor": "light_yellow"}, "position": {"x": 0, "y": 0}}
JSON
```

**Note:** `{board_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"id": "3458764692636607098", "type": "sticky_note", "data": {"content": "Ship pricing page", "shape": "square"}, "style": {"fillColor": "light_yellow", "textAlign": "center", "textAlignVertical": "middle"}, "geometry": {"width": 199.0, "height": 228.0}, "position": {"x": 0.0, "y": 0.0, "origin": "center", "relativeTo": "canvas_center"}, "createdAt": "2026-12-06T22:43:04Z"}
```

`position` is in board units from the canvas center; `parent: {"id": "{frame_id}"}` puts the item in a frame, where `position` is relative to the frame's top-left corner. `shape` is `square` or `rectangle`; `fillColor` is a named color such as `light_yellow`, `green`, or `blue`. `content` takes simple HTML (`<p>`, `<strong>`, `<a>`).

#### Other Item Types

```bash
maton api '/miro/v2/boards/{board_id}/shapes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"content": "Launch", "shape": "round_rectangle"}, "style": {"fillColor": "#d5f692"}, "position": {"x": 400, "y": 0}, "geometry": {"width": 200, "height": 100}}
JSON
maton api '/miro/v2/boards/{board_id}/cards' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"title": "Write release notes", "description": "Due Friday", "dueDate": "2026-12-12T17:00:00Z"}, "position": {"x": 800, "y": 0}}
JSON
maton api '/miro/v2/boards/{board_id}/frames' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"title": "Sprint 12", "format": "custom", "type": "freeform"}, "position": {"x": 400, "y": 600}, "geometry": {"width": 1200, "height": 600}}
JSON
```

**Note:** `{board_id}` stands for a real value; fill it in before sending the request.

Each returns the item (`201`) in the same shape as a sticky note. `texts` take `data.content`; `images` and `documents` take `data.url` (a public URL that Miro copies) and `title`; `embeds` take `data.url` of a video or page; cards take `assigneeId`. Shapes include `rectangle`, `round_rectangle`, `circle`, `triangle`, `rhombus`, `parallelogram`, `star`, and flowchart shapes.

#### Connect Two Items

```bash
maton api '/miro/v2/boards/{board_id}/connectors' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"startItem": {"id": "{item_id}"}, "endItem": {"id": "{other_item_id}"}, "shape": "curved", "captions": [{"content": "blocks"}]}
JSON
```

**Note:** `{board_id}`, `{item_id}`, and `{other_item_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"id": "3458764692636607242", "type": "connector", "shape": "curved", "startItem": {"id": "3458764692636607098"}, "endItem": {"id": "3458764692636607108"}, "captions": [{"content": "blocks", "position": "50%", "textAlignVertical": "middle"}], "style": {"endStrokeCap": "stealth", "strokeColor": "#000000", "strokeWidth": "1.0"}}
```

`shape` is `straight`, `elbowed`, or `curved`. `GET v2/boards/{board_id}/connectors` lists a board's connectors.

#### Update, Move, or Delete an Item

```bash
maton api '/miro/v2/boards/{board_id}/sticky_notes/{item_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"content": "Ship pricing page (in review)"}, "parent": {"id": "{frame_id}"}, "position": {"x": 100, "y": 100}}
JSON
maton api '/miro/v2/boards/{board_id}/cards/{item_id}' -X DELETE
```

**Note:** `{board_id}`, `{item_id}`, and `{frame_id}` stand for real values; fill each of them in before sending the request.

Update through the item's own type path (`sticky_notes`, `shapes`, `cards`, ...); it returns the item. `PATCH .../items/{item_id}` moves any item with `position` or `parent` only. `DELETE` returns `204`.

#### Create Items in Bulk

```bash
maton api '/miro/v2/boards/{board_id}/items/bulk' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
[{"type": "sticky_note", "data": {"content": "Idea A"}, "position": {"x": -400, "y": 0}}, {"type": "sticky_note", "data": {"content": "Idea B"}, "position": {"x": -400, "y": 250}}]
JSON
```

**Note:** `{board_id}` stands for a real value; fill it in before sending the request.

Creates up to 20 items of any types in one call; all are created or none are. The response is `{"type": "bulk-list", "data": [...]}` with each new item.

### Tags and Groups

```bash
maton api '/miro/v2/boards/{board_id}/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Urgent", "fillColor": "red"}
JSON
maton api '/miro/v2/boards/{board_id}/items/{item_id}?tag_id={tag_id}' -X POST
maton api '/miro/v2/boards/{board_id}/groups' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"data": {"items": ["{item_id}", "{other_item_id}"]}}
JSON
```

**Note:** `{board_id}`, `{item_id}`, `{other_item_id}`, and `{tag_id}` stand for real values; fill each of them in before sending the request.

**Response** (tag):
```json
{"id": "3458764692631434742", "type": "tag", "title": "Urgent", "fillColor": "red"}
```

Attaching a tag returns `204`; tags go on sticky notes and cards. `GET v2/boards/{board_id}/tags` lists a board's tags and `.../items/{item_id}/tags` an item's. A group returns `{"id", "type": "group", "data": {"items": [...]}}`; grouped items move together. `DELETE .../groups/{group_id}` ungroups (`delete_items=true` also deletes the items).

### Notes

- **Errors:** `400` invalid input (including an items `limit` below 10), `401` a revoked authorization, `403` a scope or plan that doesn't allow the call, `404` a missing board or item, `429` rate limited.
- **Rate limits:** Miro gives each user 100,000 credits a minute per app, and each endpoint costs 50 to 2,000 credits. Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
- **Enterprise endpoints** (organizations, projects, audit logs, board export, legal holds) need an Enterprise plan and scopes the Miro app has to request.

### Resources

- [Miro REST API](https://developers.miro.com/reference/api-reference)
- [Miro scopes](https://developers.miro.com/reference/scopes)
- [Maton CLI Manual](https://cli.maton.ai/manual)
