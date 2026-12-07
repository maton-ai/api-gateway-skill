# Intercom

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `intercom`
**Upstream base URL:** `api.intercom.io`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.intercom.io/contacts`
- Gateway: `api.maton.ai/intercom/contacts`

European and Australian workspaces use `api.eu.intercom.io` and `api.au.intercom.io`; the connection's region picks the host, so the gateway path is the same.

The connection holds the API token of an app in the user's Intercom workspace, from the Developer Hub under Configure → Authentication. The gateway sends it as a Bearer token. The token acts as the teammate who installed the app, within that teammate's permissions. The connection's metadata holds the teammate's `admin_id`, `email`, and `name`, the workspace's `workspace_id` and `workspace_name`, and the `region` host.

Intercom answers with the API version set on the app; pass an `Intercom-Version` header (for example `-H 'Intercom-Version: 2.14'`) to pin one.

### Workspace and Teammates

#### Get the Token's Teammate

```bash
maton api '/intercom/me'
```

**Response:**
```json
{
  "type": "admin",
  "id": "1234567",
  "email": "you@example.com",
  "name": "Alex Lee",
  "email_verified": true,
  "has_inbox_seat": true,
  "app": {"type": "app", "id_code": "abc123de", "name": "Acme", "region": "US", "timezone": "America/Los_Angeles"}
}
```

`app.id_code` is the workspace ID. `has_inbox_seat` matters for conversation actions: a teammate without an Inbox seat gets `403` "This admin does not have Inbox access permissions" on assignment.

#### List Teammates and Teams

```bash
maton api '/intercom/admins'
maton api '/intercom/teams'
```

**Response** (`admins`):
```json
{
  "type": "admin.list",
  "admins": [
    {"type": "admin", "id": "1234567", "name": "Alex Lee", "email": "you@example.com", "away_mode_enabled": false, "has_inbox_seat": true, "team_ids": []}
  ]
}
```

Teammate IDs are what `admin_id` and `assignee_id` expect in conversation calls. `GET admins/{admin_id}` returns one teammate; `PUT admins/{admin_id}/away` sets away mode.

### Contacts

#### List Contacts

```bash
maton api '/intercom/contacts?per_page=50'
```

**Response:**
```json
{
  "type": "list",
  "data": [
    {
      "type": "contact",
      "id": "6b15472569fe5001fea14c65",
      "external_id": "user-123",
      "role": "user",
      "email": "sam@example.com",
      "name": "Sam Park",
      "phone": null,
      "created_at": 1796556581,
      "last_seen_at": null,
      "custom_attributes": {}
    }
  ],
  "total_count": 1,
  "pages": {"type": "pages", "page": 1, "per_page": 50, "total_pages": 1, "next": {"starting_after": "WzE3OTY1NTY1ODEwMDAsIjZiMTU..."}}
}
```

`role` is `user` (identified) or `lead` (anonymous). Pass `pages.next.starting_after` back as `starting_after` for the next page.

#### Search Contacts

```bash
maton api '/intercom/contacts/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": {"field": "email", "operator": "=", "value": "sam@example.com"}}
JSON
```

A read despite the `POST`; returns the same shape as the list. Operators include `=`, `!=`, `IN`, `NIN`, `>`, `<`, `~` (contains), `!~`, `^` (starts with), and `$` (ends with). Combine conditions with `{"operator": "AND", "value": [...]}` or `"OR"`, and page with `"pagination": {"per_page": 50, "starting_after": "..."}`. Searchable fields include `email`, `name`, `external_id`, `role`, `created_at`, `last_seen_at`, and `custom_attributes.{name}`.

#### Create, Update, or Delete a Contact

```bash
maton api '/intercom/contacts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"role": "user", "external_id": "user-123", "email": "sam@example.com", "name": "Sam Park"}
JSON
maton api '/intercom/contacts/{contact_id}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "Sam Park", "custom_attributes": {"plan": "pro"}}
JSON
maton api '/intercom/contacts/{contact_id}' -X DELETE
```

**Note:** `{contact_id}` stands for a real value; fill it in before sending the request.

**Response** (delete):
```json
{"id": "6b15472569fe5001fea14c65", "external_id": "user-123", "type": "contact", "deleted": true}
```

A `user` needs `email` or `external_id`; a duplicate returns `409`. Custom attributes must exist first (see [Data Attributes](#data-attributes)). `POST contacts/{contact_id}/archive` hides a contact without deleting it, and `POST contacts/merge` folds a lead into a user.

#### Contact Notes, Tags, and Companies

```bash
maton api '/intercom/contacts/{contact_id}/notes'
maton api '/intercom/contacts/{contact_id}/notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"body": "Prefers email."}
JSON
maton api '/intercom/contacts/{contact_id}/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"id": "17343331"}
JSON
maton api '/intercom/contacts/{contact_id}/companies' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"id": "6b15472cd0b67d92fba041c7"}
JSON
```

**Note:** `{contact_id}` stands for a real value; fill it in before sending the request.

**Response** (note):
```json
{"type": "note", "id": "267208347", "created_at": 1796556591, "contact": {"type": "contact", "id": "6b15472569fe5001fea14c65"}, "author": {"type": "admin", "id": "1234567", "name": "Alex Lee"}, "body": "<p>Prefers email.</p>"}
```

Notes are internal to the team. `DELETE contacts/{contact_id}/tags/{tag_id}` and `.../companies/{company_id}` detach a tag or company.

### Companies

```bash
maton api '/intercom/companies?per_page=50'
maton api '/intercom/companies?company_id={company_id}'
maton api '/intercom/companies' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"company_id": "acme-001", "name": "Acme", "plan": "pro", "monthly_spend": 500}
JSON
```

**Note:** `{company_id}` stands for a real value; fill it in before sending the request.

**Response** (create):
```json
{
  "type": "company",
  "id": "6b15472cd0b67d92fba041c7",
  "company_id": "acme-001",
  "name": "Acme",
  "plan": {"type": "plan", "id": "924782", "name": "pro"},
  "monthly_spend": 500,
  "user_count": 0,
  "tags": {"type": "tag.list", "tags": []},
  "custom_attributes": {"creation_source": "api"}
}
```

`company_id` is your own identifier; `id` is Intercom's. `POST companies` with an existing `company_id` updates that company. `GET companies/{id}/contacts` lists its contacts, `DELETE companies/{id}` deletes it, and `POST companies/list` and `companies/scroll` page through large sets.

### Conversations

#### List and Get Conversations

```bash
maton api '/intercom/conversations?per_page=20'
maton api '/intercom/conversations/{conversation_id}'
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

**Response** (get, trimmed):
```json
{
  "type": "conversation",
  "id": "215477181987367",
  "state": "open",
  "open": true,
  "read": true,
  "created_at": 1796556613,
  "waiting_since": 1796556614,
  "admin_assignee_id": null,
  "team_assignee_id": null,
  "source": {"type": "conversation", "delivered_as": "customer_initiated", "body": "<p>Hi, the export button does nothing.</p>", "author": {"type": "user", "id": "6b15472569fe5001fea14c65", "name": "Sam Park"}},
  "contacts": {"type": "contact.list", "contacts": [{"type": "contact", "id": "6b15472569fe5001fea14c65"}]},
  "tags": {"type": "tag.list", "tags": []},
  "conversation_parts": {"type": "conversation_part.list", "conversation_parts": [], "total_count": 0}
}
```

`state` is `open`, `closed`, or `snoozed`. `conversation_parts` holds every reply, note, and action after the first message (up to 500); `display_as=plaintext` returns bodies without HTML.

#### Search Conversations

```bash
maton api '/intercom/conversations/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": {"operator": "AND", "value": [{"field": "state", "operator": "=", "value": "open"}, {"field": "updated_at", "operator": ">", "value": 1796500000}]}, "pagination": {"per_page": 20}}
JSON
```

A read despite the `POST`. Fields include `state`, `open`, `read`, `admin_assignee_id`, `team_assignee_id`, `contact_ids`, `tag_ids`, `created_at`, `updated_at`, `source.author.email`, and `source.body`. Dates are Unix timestamps.

#### Reply or Add a Note

```bash
maton api '/intercom/conversations/{conversation_id}/reply' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"message_type": "note", "type": "admin", "admin_id": "1234567", "body": "Reproduced on Chrome."}
JSON
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

Returns the updated conversation. `"message_type": "note"` adds an internal note only teammates see; `"comment"` replies to the customer, who receives it in the Messenger or by email, so show the user the text first. `attachment_urls` adds files.

#### Assign, Snooze, Close, or Reopen

```bash
maton api '/intercom/conversations/{conversation_id}/parts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"message_type": "close", "type": "admin", "admin_id": "1234567", "body": "Fixed in 2.3."}
JSON
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

`message_type` is `close`, `open`, `snoozed` (with `snoozed_until`, a Unix timestamp), or `assignment` (with `assignee_id`, a teammate or team ID). `POST conversations/{conversation_id}/tags` with `id` and `admin_id` tags it.

#### Start a Conversation

```bash
maton api '/intercom/conversations' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"from": {"type": "user", "id": "6b15472569fe5001fea14c65"}, "body": "Hi, the export button does nothing."}
JSON
```

**Response:**
```json
{"type": "user_message", "id": "4161425626", "created_at": 1796556613, "body": "Hi, the export button does nothing.", "message_type": "inapp", "conversation_id": "215477181987367"}
```

Creates a conversation as if the contact wrote in. To message a contact from a teammate, `POST messages` sends an in-app message or an email, so confirm the recipient and content with the user first.

### Tickets

```bash
maton api '/intercom/ticket_types'
maton api '/intercom/tickets/search' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": {"field": "open", "operator": "=", "value": true}}
JSON
maton api '/intercom/tickets/{ticket_id}'
```

**Note:** `{ticket_id}` stands for a real value; fill it in before sending the request.

**Response** (`ticket_types`, trimmed):
```json
{
  "type": "list",
  "data": [
    {"type": "ticket_type", "id": "2999849", "name": "Tickets", "archived": false, "is_internal": false, "ticket_type_attributes": {"type": "list", "data": [{"name": "_default_title_", "data_type": "string", "required_to_create": false}]}}
  ]
}
```

`POST tickets` creates one with `ticket_type_id`, `contacts`, and `ticket_attributes` (keys from the ticket type's attributes, such as `_default_title_` and `_default_description_`). `PUT tickets/{ticket_id}` changes its state or attributes, and `POST tickets/{ticket_id}/reply` replies or adds a note like a conversation.

### Tags

```bash
maton api '/intercom/tags'
maton api '/intercom/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "vip"}
JSON
```

**Response** (create):
```json
{"type": "tag", "id": "17343331", "name": "vip"}
```

`DELETE tags/{tag_id}` deletes a tag. Tags attach to contacts, companies, conversations, and tickets through their own `.../tags` paths.

### Data Attributes

```bash
maton api '/intercom/data_attributes?model=contact'
maton api '/intercom/data_attributes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "plan", "model": "contact", "data_type": "string", "description": "Billing plan"}
JSON
```

**Response** (list, one entry):
```json
{"type": "data_attribute", "name": "role", "full_name": "role", "label": "Contact role", "data_type": "string", "api_writable": true, "custom": false, "archived": false, "model": "contact"}
```

`model` is `contact`, `company`, or `conversation`. A custom attribute must exist before a contact or company can set it in `custom_attributes`.

### Events

```bash
maton api '/intercom/events' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"event_name": "exported-report", "created_at": 1796556700, "id": "6b15472569fe5001fea14c65", "metadata": {"format": "csv"}}
JSON
maton api '/intercom/events?type=user&intercom_user_id={contact_id}'
```

**Note:** `{contact_id}` stands for a real value; fill it in before sending the request.

Recording an event returns `202` with no body; `user_id` or `email` can identify the contact instead of `id`. Events feed segments and messaging rules, so record them only for the contact the user names.

### Help Center

```bash
maton api '/intercom/articles?per_page=20'
maton api '/intercom/articles/{article_id}'
maton api '/intercom/help_center/collections'
```

**Note:** `{article_id}` stands for a real value; fill it in before sending the request.

**Response** (`articles`):
```json
{
  "type": "list",
  "total_count": 1,
  "data": [
    {"id": "13628476", "type": "article", "title": "Getting started", "description": "Set up your workspace.", "state": "published", "author_id": 1234567, "parent_id": null, "url": "https://help.acme.example.com/en/articles/13628476"}
  ]
}
```

`state` is `published` or `draft`. `POST articles` creates one with `title`, `body` (HTML), `author_id`, and `state`; publishing makes it public on the Help Center.

### More Endpoints

The connection reaches the rest of the Intercom API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/intercom#permissions. They include segments, subscription types, visitors, news items, content snippets and internal articles, macros, office hours, calls, custom object instances, data exports, and Fin agent settings.

### Notes

- **Pagination:** lists return `pages.next.starting_after`; pass it as `starting_after` for the next page. `per_page` goes up to 150.
- **Errors:** `401` a wrong token or one used on the wrong region's host, `403` a token without permission for the call, `404` not found, `409` a conflict such as a duplicate contact, `422` invalid input, `429` rate limited.
- **Rate limits:** 10,000 requests a minute per app and 25,000 per workspace. Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.

### Resources

- [Intercom API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io)
- [Intercom connection guide](https://www.maton.ai/docs/connections/intercom)
- [Maton CLI Manual](https://cli.maton.ai/manual)
