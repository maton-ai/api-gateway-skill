# Missive

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `missive`
**Upstream base URL:** `public.missiveapp.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `public.missiveapp.com/v1/users`
- Gateway: `api.maton.ai/missive/v1/users`

The connection holds a Missive personal API token, created in Missive under Preferences → API → Create a new token; tokens start with `missive_pat-` and need an organization on the Productive plan. The gateway sends it as a Bearer token. The connection's metadata holds the token user's `user_id`, `email`, and `name`, read from the `v1/users` entry marked `"me": true`.

Paths start with `v1/`. Responses put their records under a key named after the resource (`users`, `conversations`, `messages`, …).

### Users, Organizations, and Teams

```bash
maton api '/missive/v1/users'
maton api '/missive/v1/organizations'
maton api '/missive/v1/teams'
```

**Response:**
```json
{
  "users": [
    {"id": "a41a00fd-0000-4d7e-9a51-2d7e4f1b8c90", "me": true, "name": "Alex Lee", "email": "you@example.com", "avatar_url": "https://…"}
  ]
}
```

These lists, like contact books, contact groups, shared labels, and responses, take `limit` (default 50, up to 200) and `offset`. Organization, team, and shared label IDs are also shown in Missive under Settings → API → Resource IDs.

### Conversations

```bash
maton api '/missive/v1/conversations?inbox=true&limit=25'
maton api '/missive/v1/conversations?team_inbox={team_id}'
maton api '/missive/v1/conversations/{conversation_id}/messages'
```

**Response:**
```json
{
  "conversations": [
    {
      "id": "6d3c9b1c-0000-4a28-8ea6-ea91340b67cc",
      "subject": null,
      "latest_message_subject": "Question about the order",
      "organization": {"id": "{organization_id}", "name": "Acme"},
      "assignees": [],
      "messages_count": 2,
      "authors": [{"name": "Sam Park", "address": "sam@example.com"}],
      "shared_labels": [],
      "last_activity_at": 1764547200
    }
  ]
}
```

Listing needs a mailbox filter: one of `inbox`, `all`, `assigned`, `closed`, `snoozed`, `flagged`, `trashed`, `junked`, `drafts`, `shared_label`, `team_inbox`, `team_closed`, or `team_all`. Results are newest first; for the next page, pass `until` set to the oldest `last_activity_at` returned. A page may hold more than `limit`. Messages, comments, drafts, and posts in a conversation page the same way with `until` (their `delivered_at` or `created_at`), up to 10 at a time. `GET v1/messages/{id}` returns a message with its body; several IDs can be comma-separated. `PATCH v1/conversations/{id}` closes, reopens, assigns, labels, or moves a conversation.

### Drafts and Posts

```bash
maton api '/missive/v1/drafts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"drafts": {"subject": "Hello", "body": "Thanks for reaching out.", "to_fields": [{"address": "sam@example.com"}], "from_field": {"address": "you@example.com"}}}
JSON
```

Without `"send": true` the draft waits in Missive for the user to review. Add `"conversation": "{conversation_id}"` to reply in a thread. `POST v1/posts` adds a post (an integration note) to a conversation.

### Contacts, Responses, Tasks

- **Contacts:** `GET v1/contact_books`, then `v1/contacts?contact_book={contact_book_id}` (with `order`, `modified_since`, `limit`, `offset`); `POST v1/contacts` and `PATCH v1/contacts/{id}` create and update them.
- **Canned responses:** `v1/responses`, with `POST`, `PATCH`, and `DELETE`.
- **Tasks:** `GET v1/tasks` (with `organization`, `state`, and `until`), `POST v1/tasks`, `PATCH v1/tasks/{id}`.
- **Analytics:** `POST v1/analytics/reports` starts a report and returns its ID; fetch `v1/analytics/reports/{id}` after about 5 seconds, retrying until it's ready.

### Notes

- **Requests:** `POST` and `PATCH` need `Content-Type: application/json`, and their body wraps records under the resource name (`{"drafts": {...}}`). A `201` may have no body.
- **Errors:** `400` an invalid request, `401` a wrong or revoked token, `403` a resource the user can't reach, `404` not found, `429` rate limited.
- **Rate limits:** 5 concurrent requests, 300 a minute, and 900 every 15 minutes per token.

### Resources

- [Missive API documentation](https://missiveapp.com/docs/developers/rest-api)
- [Missive connection guide](https://www.maton.ai/docs/connections/missive)
- [Maton CLI Manual](https://cli.maton.ai/manual)
