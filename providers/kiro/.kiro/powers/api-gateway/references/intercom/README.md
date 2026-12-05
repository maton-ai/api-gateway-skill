# Intercom

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `intercom`
**Upstream base URL:** `api.intercom.io`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.intercom.io/contacts`
- Gateway: `api.maton.ai/intercom/contacts`

European and Australian workspaces use `api.eu.intercom.io` and `api.au.intercom.io`; the connection's region picks the host, so the gateway path is the same.

The connection holds the access token of an app in the user's Intercom workspace, from the Developer Hub under Configure → Authentication. The gateway sends it as a Bearer token. The token acts as the teammate who installed the app, within that teammate's permissions. The connection's metadata holds the teammate's `admin_id`, `email`, and `name`, the workspace's `workspace_id` and `workspace_name`, and the `region` host.

Intercom answers with the API version set on the app; pass an `Intercom-Version` header (for example `-H 'Intercom-Version: 2.14'`) to pin one.

### Me

```bash
maton api '/intercom/me'
```

**Response:**
```json
{"type": "admin", "id": "1234567", "email": "you@example.com", "name": "Alex Lee", "app": {"type": "app", "id_code": "abc123de", "name": "Acme", "region": "US"}}
```

### Contacts

```bash
maton api '/intercom/contacts?per_page=20'
maton api '/intercom/contacts/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": {"field": "email", "operator": "=", "value": "sam@example.com"}}
JSON
maton api '/intercom/contacts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"role": "user", "email": "sam@example.com", "name": "Sam Park"}
JSON
```

`PUT contacts/{contact_id}` updates a contact and `DELETE contacts/{contact_id}` deletes one. Search is read-only even though it's a `POST`; combine filters with `{"operator": "AND", "value": [...]}`.

### Conversations

```bash
maton api '/intercom/conversations?per_page=20'
maton api '/intercom/conversations/{conversation_id}'
maton api '/intercom/conversations/{conversation_id}/reply' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"message_type": "comment", "type": "admin", "admin_id": "{admin_id}", "body": "Thanks, we're looking into it."}
JSON
```

`"message_type": "note"` adds an internal note instead of replying to the customer. `POST conversations/search` finds conversations by state, assignee, or date; `POST conversations/{conversation_id}/parts` closes, snoozes, or assigns.

### Tickets, Articles, and Tags

```bash
maton api '/intercom/tickets/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": {"field": "open", "operator": "=", "value": true}}
JSON
maton api '/intercom/articles'
maton api '/intercom/tags'
```

### Notes

- **Pagination:** lists return `pages.next.starting_after`; pass it as `starting_after` for the next page. `per_page` goes up to 150.
- **Errors:** `401` a wrong token or one used on the wrong region's host, `403` a token without permission for the call, `404` not found, `409` a conflict such as a duplicate contact, `422` invalid input, `429` rate limited.
- **Rate limits:** 10,000 requests a minute per app and 25,000 per workspace. Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.

### Resources

- [Intercom API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io)
- [Intercom connection guide](https://www.maton.ai/docs/connections/intercom)
- [Maton CLI Manual](https://cli.maton.ai/manual)
