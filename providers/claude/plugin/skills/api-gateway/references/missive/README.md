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

#### List Users

```bash
maton api '/missive/v1/users'
maton api '/missive/v1/users?organization={organization_id}&limit=200'
```

**Note:** `{organization_id}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `organization` - Only users of this organization
- `limit` - Default 50, up to 200; `offset` - Offset to paginate

**Response:**
```json
{
  "users": [
    {"id": "a41a00fd-453d-49d7-a487-9765c35a3b70", "me": true, "email": "you@example.com", "name": "Alex Lee", "avatar_url": "https://..."}
  ]
}
```

Lists the users of every organization the token's user belongs to. `me: true` marks the token's user and is omitted on everyone else. User status (available, away, out of office) is not in the API.

#### List Organizations

```bash
maton api '/missive/v1/organizations'
```

**Response:**
```json
{"organizations": [{"id": "0d9bab85-a74f-4ece-9142-0f9b9f36ff92", "name": "Acme"}]}
```

Takes `limit` (default 50, up to 200) and `offset`. Most writes that touch users, labels, or teams need this `organization` ID.

#### List Teams

```bash
maton api '/missive/v1/teams?organization={organization_id}'
```

**Note:** `{organization_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "teams": [
    {"id": "d75aecb6-96a2-4b5f-afa6-19d1916052ea", "name": "Sales", "organization": "0d9bab85-a74f-4ece-9142-0f9b9f36ff92", "active_members": ["a41a00fd-453d-49d7-a487-9765c35a3b70"], "observers": [], "team_inbox_enabled": true, "chat_room_enabled": true, "team_mention_behavior": "all_members", "user_reply_behavior": "assign_user", "received_reply_behavior": "show_in_assignee_inbox", "team_sidebar_behavior": "show_team_space"}
  ]
}
```

`organization` is optional; `limit` (default 50, up to 200) and `offset` page the list.

#### Create or Update Teams

```bash
maton api '/missive/v1/teams' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"teams": [{"name": "Support", "organization": "{organization_id}", "active_members": ["{user_id}"]}]}
JSON
maton api '/missive/v1/teams/{team_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"teams": [{"id": "{team_id}", "name": "Customer Support", "emoji": ":zap:"}]}
JSON
```

**Note:** `{organization_id}`, `{user_id}`, and `{team_id}` stand for real values; fill each of them in before sending the request.

Both need a token whose user is an admin or owner of the organization, and both return the full teams. `name` and `organization` are required on create; optional fields are `emoji`, `color`, `active_members`, `observers`, `business_hours`, `inactivity_period`, `team_inbox_enabled`, `chat_room_enabled`, and the `*_behavior` settings. A `PATCH` path can hold several comma-separated IDs, with an object carrying each `id` in the `teams` array.

### Conversations

#### List Conversations

```bash
maton api '/missive/v1/conversations?inbox=true&limit=25'
maton api '/missive/v1/conversations?team_inbox={team_id}'
maton api '/missive/v1/conversations?shared_label={shared_label_id}&until=1764547200'
maton api '/missive/v1/conversations?all=true&email=sam@example.com'
```

**Note:** `{team_id}` and `{shared_label_id}` stand for real values; fill each of them in before sending the request.

**Query parameters:**
- One mailbox filter is required: `inbox`, `all`, `assigned`, `closed`, `snoozed`, `flagged` (Starred), `trashed`, `junked` (Spam), or `drafts` set to `true`; or `shared_label`, `team_inbox`, `team_closed`, or `team_all` set to an ID
- `limit` - Default 25, up to 50
- `until` - Unix time; the `last_activity_at` of the oldest conversation on the previous page
- `organization` - Only conversations shared with this organization (not needed with `shared_label` or `team_*`)
- `email`, `domain` (such as `example.com`), or `contact_organization` (a contact organization or group ID) - Only one of the three per request

**Response:**
```json
{
  "conversations": [
    {
      "id": "6d3c9b1c-7067-4a28-8ea6-ea91340b67cc",
      "created_at": 1654544954,
      "subject": null,
      "latest_message_subject": "Question about the order",
      "organization": {"id": "96cafdc6-ec6a-4439-9b0c-f55a1133b1e7", "name": "Acme"},
      "assignees": [],
      "users": [{"id": "dc3c4104-eced-4206-b532-ef84b331778a", "name": "Alex Lee", "email": "you@example.com", "assigned": false, "closed": false, "archived": false, "flagged": true, "snoozed": false}],
      "authors": [{"name": "Sam Park", "address": "sam@example.com"}],
      "messages_count": 1,
      "drafts_count": 0,
      "tasks_count": 0,
      "shared_labels": [],
      "team": {"id": "f36b7570-078e-408e-9cb8-2b4441ad93c0", "name": "Support", "organization": "96cafdc6-ec6a-4439-9b0c-f55a1133b1e7"},
      "web_url": "https://mail.missiveapp.com/#inbox/conversations/6d3c9b1c-7067-4a28-8ea6-ea91340b67cc",
      "last_activity_at": 1654544954
    }
  ]
}
```

Without a mailbox filter the call fails with `"You need to paginate at least one mailbox"`. Results are newest first; the last page is the one with fewer than `limit` results, or where every conversation has the same `last_activity_at`. A page may hold more than `limit`. Conversations where the token's user is only a guest come back with just `id` and `last_activity_at`.

#### Get Conversations

```bash
maton api '/missive/v1/conversations/{conversation_id}'
maton api '/missive/v1/conversations/{conversation_id},{other_conversation_id}'
```

**Note:** `{conversation_id}` and `{other_conversation_id}` stand for real values; fill each of them in before sending the request.

Returns the same object as the list, inside a `conversations` array. A merged conversation's old ID keeps working, but the response carries the current `id`.

#### List Messages in a Conversation

```bash
maton api '/missive/v1/conversations/{conversation_id}/messages'
maton api '/missive/v1/conversations/{conversation_id}/messages?until=1563806347'
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "messages": [
    {
      "id": "3fa4bcf5-e57e-47a4-9422-de2cce5f802e",
      "subject": "Question about the order",
      "preview": "Hi, I have a question about my order",
      "type": "email",
      "delivered_at": 1563806347,
      "email_message_id": "<0f1ab2d8-cd90-4dd1-a861-ef7e31fb3cdd@example.com>",
      "from_field": {"name": "Sam Park", "address": "sam@example.com"},
      "to_fields": [{"name": "Alex Lee", "address": "you@example.com"}],
      "cc_fields": [],
      "attachments": [{"id": "81eed561-4908-4738-9a9f-2da886b1de43", "filename": "receipt.png", "media_type": "image", "sub_type": "png", "size": 114615, "url": "https://..."}]
    }
  ]
}
```

Drafts are left out and bodies are not included; fetch a message by ID for its `body`. `limit` defaults to and tops out at 10; for the next page pass `until` set to the oldest `delivered_at`. Non-email channels (SMS, WhatsApp, Messenger, custom) put `id`, `name`, and `username` in `from_field` and `to_fields`, and WhatsApp `id`s are Meta business-scoped user IDs rather than phone numbers.

#### List Comments, Drafts, and Posts in a Conversation

```bash
maton api '/missive/v1/conversations/{conversation_id}/comments'
maton api '/missive/v1/conversations/{conversation_id}/drafts'
maton api '/missive/v1/conversations/{conversation_id}/posts'
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

**Response** (`comments`):
```json
{
  "comments": [
    {
      "id": "3fa4bcf5-e57e-47a4-9422-de2cce5f802e",
      "body": "Can you take this one?",
      "created_at": 1563806347,
      "mentions": [{"id": "1ce8117e-ae42-4304-b953-c81656da4bd1", "index": 0, "length": 8}],
      "author": {"id": "dc3c4104-eced-4206-b532-ef84b331778a", "name": "Alex Lee", "email": "you@example.com", "avatar_url": "https://..."}
    }
  ]
}
```

Comments are internal team messages; one tied to a task carries a `task` object. Drafts come back under `drafts` in the message shape with `draft: true` and an `author`; posts come back under `posts` with `username`, `notification`, `text` or `markdown`, and `attachments`. Each takes `limit` (up to 10) and `until`: the oldest `created_at` for comments and posts, the oldest `delivered_at` for drafts.

#### Update Conversations

```bash
maton api '/missive/v1/conversations/{conversation_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"conversations": [{"id": "{conversation_id}", "organization": "{organization_id}", "close": true, "add_shared_labels": ["{shared_label_id}"], "add_assignees": ["{user_id}"]}]}
JSON
```

**Note:** `{conversation_id}`, `{organization_id}`, `{shared_label_id}`, and `{user_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"conversations": [{"id": "6d3c9b1c-7067-4a28-8ea6-ea91340b67cc", "subject": "Refund approved"}]}
```

Changes conversations without leaving a post: `subject`, `color`, `team` (with `force_team` to move one already in a team), `add_users`, `add_assignees`, `remove_assignees`, `add_shared_labels`, `remove_shared_labels`, `add_to_inbox`, `add_to_team_inbox` (needs `team`), `close`, and `reopen`. `organization` is required with any user, assignee, or `add_shared_labels` change. `close`, `reopen`, and the inbox moves apply for everyone with access, and label rules still run. Comma-separate IDs in the path to update several, with exactly one object per ID. The API has no archive action.

#### Merge Conversations

```bash
maton api '/missive/v1/conversations/{conversation_id}/merge' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"target": "{target_conversation_id}", "subject": "Order question"}
JSON
```

**Note:** `{conversation_id}` and `{target_conversation_id}` stand for real values; fill each of them in before sending the request.

Moves every message, comment, and other entry of `{conversation_id}` into `target` and marks the source as replaced; `subject` is optional. The response is the surviving conversation in a `conversations` array, and its `id` can differ from `target` when Missive swaps the two (for example, merging an organization conversation into a private one).

### Messages

#### Get Messages

```bash
maton api '/missive/v1/messages/{message_id}'
maton api '/missive/v1/messages/{message_id},{other_message_id}'
```

**Note:** `{message_id}` and `{other_message_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "messages": {
    "id": "3fa4bcf5-e57e-47a4-9422-de2cce5f802e",
    "subject": "Question about the order",
    "type": "email",
    "delivered_at": 1563806347,
    "body": "<div>Hi, I have a question about my order</div><img style=\"max-width: 100%\" alt=\"receipt.png\" data-missive-attachment-id=\"81eed561-4908-4738-9a9f-2da886b1de43\">",
    "from_field": {"name": "Sam Park", "address": "sam@example.com"},
    "to_fields": [{"name": "Alex Lee", "address": "you@example.com"}],
    "attachments": [{"id": "81eed561-4908-4738-9a9f-2da886b1de43", "filename": "receipt.png", "url": "https://..."}],
    "conversation": {"id": "47a57b76-df42-4d8a-927a-80dbe5d87191", "latest_message_subject": "Question about the order", "organization": {"id": "93e5e5d5-11a2-4c9b-80b8-94f3c08068cf", "name": "Acme"}, "assignee_names": "Alex Lee", "shared_label_names": "Orders"}
  }
}
```

One ID returns a single object under `messages`; comma-separated IDs return an array. Inline images in `body` have no `src`, only `data-missive-attachment-id` pointing at an entry in `attachments`. Body, preview, and recipients may be redacted when the token's user is not the author, a recipient, or a watcher.

#### Find Messages by Message-ID

```bash
maton api '/missive/v1/messages?email_message_id=<0f1ab2d8-cd90-4dd1-a861-ef7e31fb3cdd@example.com>'
```

Returns matching messages under `messages`, latest first, with body and attachments as in Get Messages. Usually one message matches; with non-compliant senders it returns up to the latest 10.

#### Create an Incoming Custom-Channel Message

```bash
maton api '/missive/v1/messages' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"messages": {"account": "{account_id}", "from_field": {"id": "12345", "username": "@sampark", "name": "Sam Park"}, "to_fields": [{"id": "54321", "username": "@acme", "name": "Acme"}], "body": "Hello <b>world</b>!"}}
JSON
```

**Note:** `{account_id}` stands for a real value; fill it in before sending the request.

Only for custom channels: it records a message as received from an outside system and sends nothing; to send email or reply, create a draft. `account` (the custom channel's account ID) and `from_field` are required. `external_id`, `references`, or `conversation` thread it into an existing conversation, and it takes the same `team`, assignee, label, inbox, and `close` fields as drafts.

### Drafts and Sending

#### Create a Draft

```bash
maton api '/missive/v1/drafts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"drafts": {"subject": "Re: Question about the order", "body": "<div>Thanks for reaching out.</div>", "to_fields": [{"address": "sam@example.com", "name": "Sam Park"}], "from_field": {"address": "you@example.com", "name": "Alex Lee"}, "conversation": "{conversation_id}"}}
JSON
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

Without `send` or `send_at` the draft waits in Missive for review. `from_field.address` must be one of the user's Missive email aliases; SMS and WhatsApp use `{"phone_number": "+18005550199"}` for `from_field` and a single `to_fields` entry, and Messenger, Instagram, Live Chat, and custom channels need `account`. `conversation` or `references` (email Message-IDs) put it in an existing thread; otherwise it starts a new conversation. When replying, set `subject` to `Re: ` plus the original subject, or Gmail and other clients show it as a new thread. Use `<div>` lines with `<div><br></div>` for paragraph spacing; `cc_fields`, `bcc_fields`, `add_default_signature`, and up to 25 `attachments` (`base64_data`, `filename`; 10 MB per request) are optional. `quote_previous_message: true` quotes the previous message's body into the draft.

#### Send or Schedule a Message

```bash
maton api '/missive/v1/drafts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"drafts": {"send": true, "subject": "Hello", "body": "Hi Sam, your order shipped today.", "to_fields": [{"address": "sam@example.com"}], "from_field": {"address": "you@example.com"}}}
JSON
```

`send: true` sends to the real recipients right away, and matching outgoing rules run (including follow-up steps). `send_at` (Unix time) schedules it instead and can't be combined with `send`; `auto_followup: true` with `send_at` discards the scheduled message if someone replies first. A WhatsApp message to someone not heard from in 24 hours needs a template: `external_response_id` and `external_response_variables`, plus a `body` matching the filled template.

#### Change a Conversation Through a Draft

The same draft body takes `organization`, `team`, `force_team`, `add_users`, `add_assignees`, `remove_assignees`, `add_shared_labels`, `remove_shared_labels`, `add_to_inbox`, `add_to_team_inbox`, `close`, `conversation_subject`, and `conversation_color`, applied to the draft's conversation. `organization` is required with `add_users` and the assignee fields, and `team` with `add_to_team_inbox`.

#### Delete a Draft

```bash
maton api '/missive/v1/drafts/{draft_id}' -X DELETE
```

**Note:** `{draft_id}` stands for a real value; fill it in before sending the request.

Removes a draft from its conversation; the ID comes from creating the draft or from the conversation's drafts list.

### Posts

#### Create a Post

```bash
maton api '/missive/v1/posts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"posts": {"conversation": "{conversation_id}", "notification": {"title": "Ticket resolved", "body": "Ticket 1234 was resolved"}, "username": "Support System", "text": "Ticket 1234 was resolved and marked as complete.", "close": true}}
JSON
```

**Note:** `{conversation_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"posts": {"conversation": "00f78fe9-f11a-4b4e-a502-67e6138d3b0f", "id": "ee31f156-db95-4158-923f-b26450e0dbf7"}}
```

A post is a visible integration entry in a conversation, and the recommended way to close, reopen, assign, label, or move a conversation while leaving a trace of why. `notification` (`title`, `body`) is required, plus one of `text`, `markdown` (up to 8000 characters), or `attachments` (formatted blocks with `title`, `text`, `color`, `fields`, and so on, or files with `base64_data` and `filename`). Without `conversation` or matching `references` it starts a new conversation. It takes the same assignee, label, inbox, team, and `close` fields as drafts; `reopen: true` keeps a closed conversation closed when the post lands.

#### Delete a Post

```bash
maton api '/missive/v1/posts/{post_id}' -X DELETE
```

**Note:** `{post_id}` stands for a real value; fill it in before sending the request.

In a conversation shared with an organization, only that organization's owners and admins can delete posts.

### Contacts

#### List Contact Books and Groups

```bash
maton api '/missive/v1/contact_books'
maton api '/missive/v1/contact_groups?contact_book={contact_book_id}&kind=organization'
```

**Note:** `{contact_book_id}` stands for a real value; fill it in before sending the request.

**Response** (`contact_books`):
```json
{
  "contact_books": [
    {"id": "6a012cec-c2e2-4e21-91e3-a36dba6930e7", "user": "0db31755-adcd-4c51-8346-66bb7194449e", "share_with_organization": true, "share_with_team": null, "share_with_users": [], "organization": "2b24d4f0-d082-41c7-9075-d2a34afcfcbd", "name": "Customers", "description": null}
  ]
}
```

Contact groups need `contact_book` and `kind` (`group` for label-like groups, `organization` for companies) and return `id` and `name` under `contact_groups`. Both take `limit` (default 50, up to 200) and `offset`.

#### List or Search Contacts

```bash
maton api '/missive/v1/contacts?contact_book={contact_book_id}&search=sam@example.com'
maton api '/missive/v1/contacts?contact_book={contact_book_id}&order=last_modified&modified_since=1764547200'
```

**Note:** `{contact_book_id}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `contact_book` - Required
- `search` - Matched against names, emails, phones, organizations, custom fields, and notes
- `order` - `last_name` (default) or `last_modified`
- `modified_since` - Unix time; `include_deleted=true` adds deleted contacts to those results
- `limit` - Default 50, up to 200; `offset` - Offset to paginate

**Response:**
```json
{
  "contacts": [
    {"id": "b40713e2-e790-4c67-9eb3-22e83bd1bdf9", "first_name": "Sam", "last_name": "Park", "starred": false, "contact_book": "487bc080-6631-4edc-830e-1d114eef4ab0", "deleted": false, "modified_at": 1556200643, "infos": [{"kind": "email", "label": "work", "value": "sam@example.com"}], "memberships": [{"title": "Project manager", "group": {"id": "522f8e19-0261-4f8b-b8b1-8d8bb4055569", "kind": "organization", "name": "Acme"}}]}
  ]
}
```

`GET v1/contacts/{contact_id}` returns one contact in the same shape, and `404` for a deleted one. Deleted contacts in `include_deleted` results carry only `id`, `deleted: true`, and `modified_at`.

#### Create or Update Contacts

```bash
maton api '/missive/v1/contacts' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"contacts": [{"contact_book": "{contact_book_id}", "first_name": "Sam", "last_name": "Park", "infos": [{"kind": "email", "label": "work", "value": "sam@example.com"}], "memberships": [{"title": "CEO", "group": {"kind": "organization", "name": "Acme"}}]}]}
JSON
maton api '/missive/v1/contacts/{contact_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"contacts": [{"id": "{contact_id}", "notes": "Prefers email"}]}
JSON
```

**Note:** `{contact_book_id}` and `{contact_id}` stand for real values; fill each of them in before sending the request.

Both return the contacts. `contact_book` is required on create. Every `infos` item needs `kind` (`email`, `phone_number`, `twitter`, `facebook`, `physical_address`, `url`, `custom`), `value`, and a `label` from that kind's set (for email: `home`, `work`, `personal`, `other`). On update, pass only the fields to change, except that a passed `infos` or `memberships` array replaces the whole list and drops anything left out. Comma-separate IDs to update several.

### Canned Responses

#### List or Get Responses

```bash
maton api '/missive/v1/responses?organization={organization_id}'
maton api '/missive/v1/responses/{response_id}'
```

**Note:** `{organization_id}` and `{response_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "responses": [
    {"id": "75ad834a-9bd6-4008-b9e6-fc9fa2e7770b", "title": "Shipping times", "body": "<div>Orders ship within 2 business days.</div>", "subject": null, "organization": "84f876cc-ef7c-41cd-9711-7ab9cf9f26a5", "user": null, "share_with_team": null, "modified_at": 1700150379, "to_fields": [], "cc_fields": [], "bcc_fields": [], "shared_labels": [], "attachments": []}
  ]
}
```

The list takes `organization`, `limit` (default 50, up to 200), and `offset`.

#### Create, Update, or Delete Responses

```bash
maton api '/missive/v1/responses' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"responses": [{"title": "Welcome", "body": "<p>Welcome to Acme!</p>", "subject": "Welcome!", "organization": "{organization_id}"}]}
JSON
maton api '/missive/v1/responses/{response_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"responses": [{"id": "{response_id}", "title": "Welcome (updated)"}]}
JSON
maton api '/missive/v1/responses/{response_id}' -X DELETE
```

**Note:** `{organization_id}` and `{response_id}` stand for real values; fill each of them in before sending the request.

Exactly one of `organization` (shared) or `user` (personal) is required on create; `share_with_team` and `shared_labels` need `organization`, and `external_id` needs `external_source`. A passed `attachments` array replaces the existing attachments. `PATCH` and `DELETE` take comma-separated IDs. Responses from integrations such as WhatsApp templates can't be changed or deleted, and organizations with restricted response management let only admins and owners delete shared ones.

### Shared Labels

#### List Shared Labels

```bash
maton api '/missive/v1/shared_labels?organization={organization_id}'
```

**Note:** `{organization_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"shared_labels": [{"id": "b45a00fd-353a-89b2-a487-2465c35c3e91", "color": null, "name": "Invoices", "name_with_parent_names": "Invoices", "organization": "0d9bab85-a74f-4ece-9142-0f9b9f36ff92"}]}
```

Takes `organization`, `limit` (default 50, up to 200), and `offset`. A label's `id` is what `shared_label=` in List Conversations and `add_shared_labels` expect.

#### Create or Update Shared Labels

```bash
maton api '/missive/v1/shared_labels' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"shared_labels": [{"name": "Refunds", "color": "#430098", "organization": "{organization_id}", "parent": "{shared_label_id}"}]}
JSON
maton api '/missive/v1/shared_labels/{shared_label_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"shared_labels": [{"id": "{shared_label_id}", "name": "Refunds 2026", "color": "#f96885"}]}
JSON
```

**Note:** `{organization_id}` and `{shared_label_id}` stand for real values; fill each of them in before sending the request.

`name` and `organization` are required on create. `share_with_organization`, `share_with_team`, and `share_with_users` give those people access to every conversation in the label, and `visibility` (`organization` or `delegates`) controls who can apply it; only admins and owners can change those four, while anyone can change `name`, `color`, and `parent`.

### Tasks

#### List Tasks

```bash
maton api '/missive/v1/tasks?organization={organization_id}&state=todo&limit=10'
maton api '/missive/v1/tasks?assignee={user_id}&type=task&until=1692371899'
```

**Note:** `{organization_id}` and `{user_id}` stand for real values; fill each of them in before sending the request.

**Query parameters:**
- `limit` - 2 to 50
- `until` - Unix time; inclusive, so pass the last task's `last_activity_at` minus 1
- `organization`, `team`, `assignee`, `conversation` (subtasks of that conversation)
- `state` - `todo`, `in_progress`, or `closed`
- `type` - `task`, `conversation` (assigned or due conversations), or `all` (default)
- `due_at_gteq`, `due_at_lteq` - Unix time

**Response:**
```json
{
  "tasks": [
    {"id": "75ad834a-9bd6-4008-b9e6-fc9fa2e7770b", "conversation": null, "title": "Review the Acme contract", "description": "Check the renewal terms", "state": "todo", "started_at": null, "closed_at": null, "assignees": ["1ce8117e-ae42-4304-b953-c81656da4bd1"], "team": "0e24f298-965d-4475-9220-b32636a1e2c3", "due_at": 1692371867, "type": "task", "last_activity_at": 1692371900}
  ]
}
```

`GET v1/tasks/{task_id}` returns one task under `tasks`, with `assignees` as user objects (`id`, `name`, `email`, `avatar_url`) and `team` as an object.

#### Create or Update a Task

```bash
maton api '/missive/v1/tasks' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"tasks": {"organization": "{organization_id}", "title": "Follow up with Sam", "assignees": ["{user_id}"], "conversation": "{conversation_id}", "subtask": true, "due_at": 1767225600}}
JSON
maton api '/missive/v1/tasks/{task_id}' -X PATCH -H 'Content-Type: application/json' --input - <<'JSON'
{"tasks": {"state": "closed"}}
JSON
```

**Note:** `{organization_id}`, `{user_id}`, `{conversation_id}`, and `{task_id}` stand for real values; fill each of them in before sending the request.

`title` is required (up to 1000 characters; `description` up to 10000). A standalone task needs `team` or `assignees`, and both need `organization`; a subtask needs `subtask: true` and `conversation` or `references`. New tasks start as `todo` and appear in the Tasks view, not the Inbox, unless `add_to_inbox: true` moves a subtask's conversation there. `PATCH` changes `title`, `description`, `state`, `assignees`, `team`, and `due_at`.

### Analytics

#### Run a Report

```bash
maton api '/missive/v1/analytics/reports' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"reports": {"organization": "{organization_id}", "start": 1764547200, "end": 1765152000, "time_zone": "America/New_York"}}
JSON
maton api '/missive/v1/analytics/reports/{report_id}'
```

**Note:** `{organization_id}` and `{report_id}` stand for real values; fill each of them in before sending the request.

**Response** (create):
```json
{"reports": {"id": "8441d4a0-a0ad-4f0f-aa9c-1cc881057e42"}}
```

`organization`, `start`, and `end` (Unix time) are required; `teams`, `users`, `shared_labels`, `accounts`, and `account_types` (`email`, `sms`, `whatsapp`, `live_chat`, `messenger`, `instagram`, `custom`) filter it and need a Business plan. Fetch the report 5 seconds later and retry every 5 seconds: an incomplete, expired, or unknown report returns an empty `404`, most finish in a few seconds but some take 30 or more, and a finished report expires 60 seconds after completion.

### Webhooks

```bash
maton api '/missive/v1/hooks' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"hooks": {"type": "incoming_email", "url": "https://hooks.example.com/missive", "organization": "{organization_id}", "subject_contains": "invoice"}}
JSON
maton api '/missive/v1/hooks/{hook_id}' -X DELETE
```

**Note:** `{organization_id}` and `{hook_id}` stand for real values; fill each of them in before sending the request.

**Response** (create):
```json
{"hooks": {"id": "d75aecb6-96a2-4b5f-afa6-19d1916052ea"}}
```

`type` is one of `incoming_email`, `incoming_sms_message`, `incoming_facebook_message`, `incoming_whatsapp_message`, `incoming_twilio_chat_message`, or `new_comment`, and Missive POSTs each matching event to `url` as JSON with the `rule`, the `conversation`, and its latest message (including a `preview`); it retries a failing URL up to 5 times over 8 minutes and disables the rule after 50 failures in a row. Without `organization` it is a personal subscription. Filters: `content_contains`, `content_starts_with`, `content_ends_with`; `from_eq` and `subject_contains` for email; `is_task`, `author`, and `mention` for comments. The hook is a Missive rule with a webhook action, visible under Settings → Rules; deleting the hook deletes that rule.

### More Endpoints

The connection reaches the rest of the Missive API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/missive#permissions. They include single contacts, responses, and tasks by ID and comma-separated batch reads of conversations and messages. Missive documents no API for user status or archiving conversations, and no list of existing webhooks (they show under Settings → Rules).

### Notes

- **Requests:** `POST` and `PATCH` need `Content-Type: application/json`, and their body wraps records under the resource name (`{"drafts": {...}}`). A `201` may have no body.
- **Errors:** `429` when rate limited, with `Retry-After` and `X-RateLimit-*` headers; `404` for a deleted contact or an analytics report that isn't ready or has expired.
- **Rate limits:** 5 concurrent requests, 300 a minute, and 900 every 15 minutes per token.

### Resources

- [Missive API documentation](https://missiveapp.com/docs/developers/rest-api)
- [Missive connection guide](https://www.maton.ai/docs/connections/missive)
- [Maton CLI Manual](https://cli.maton.ai/manual)
