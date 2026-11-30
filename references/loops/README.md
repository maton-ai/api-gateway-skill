# Loops

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `loops`
**Upstream base URL:** `app.loops.so`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `app.loops.so/api/v1/lists`
- Gateway: `api.maton.ai/loops/api/v1/lists`

The connection holds a Loops API key, created at https://app.loops.so/settings?page=api, and Maton sends it as a Bearer `Authorization` header. A Loops key has full access to its team; there are no key scopes, so use an access policy to narrow what a connection may call.

### Account

#### Test the API Key

```bash
maton api '/loops/api/v1/api-key'
```

**Response:**
```json
{
  "success": true,
  "teamName": "{team_name}"
}
```

The team the connected key belongs to. A bad key returns `401` with `"message": "Invalid API key"`.

#### List Dedicated Sending IPs

```bash
maton api '/loops/api/v1/dedicated-sending-ips'
```

Returns an array of IP address strings Loops sends the team's mail from.

### Contacts

#### Find a Contact

```bash
maton api '/loops/api/v1/contacts/find?email={email}'
```

**Note:** `{email}` stands for a real value; fill it in before sending the request. URL-encode it (`@` is `%40`). Pass `userId={user_id}` instead to look up by your own user ID; send only one of the two.

**Response:**
```json
[
  {
    "id": "{contact_id}",
    "email": "{email}",
    "firstName": "{first_name}",
    "lastName": null,
    "source": "API",
    "subscribed": true,
    "userGroup": "",
    "userId": null,
    "mailingLists": {"{mailing_list_id}": true},
    "optInStatus": null
  }
]
```

An empty array means no contact matched. Custom contact properties appear as extra keys.

#### Create a Contact

```bash
maton api '/loops/api/v1/contacts/create' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{
  "email": "{email}",
  "firstName": "{first_name}",
  "userGroup": "trial",
  "mailingLists": {"{mailing_list_id}": true}
}
JSON
```

**Note:** `{email}`, `{first_name}`, and `{mailing_list_id}` stand for real values; fill them in before sending the request.

**Body fields:**
- `email` (string, required)
- `firstName`, `lastName`, `source`, `userGroup`, `userId` (string, optional)
- `subscribed` (boolean, optional): `false` adds the contact without campaign mail
- `mailingLists` (object, optional): mailing list IDs mapped to `true` (add) or `false` (remove)
- Any custom contact property as an extra key (see [List Contact Properties](#list-contact-properties))

**Response:**
```json
{"success": true, "id": "{contact_id}"}
```

A `409` means a contact with that email or user ID already exists; update it instead.

#### Update a Contact

```bash
maton api '/loops/api/v1/contacts/update' -X PUT -H 'Content-Type: application/json' \
  --input - <<'JSON'
{
  "email": "{email}",
  "userGroup": "customer",
  "mailingLists": {"{mailing_list_id}": false}
}
JSON
```

**Note:** `{email}` and `{mailing_list_id}` stand for real values; fill them in before sending the request.

Identify the contact by `email` or `userId`. To change a contact's email address, send its `userId` with the new `email`. Fields left out keep their values. Returns `{"success": true, "id": "{contact_id}"}`.

#### Delete a Contact

> **Irreversible — removes the contact and its history.** Confirm the exact email or user ID with the user.

```bash
maton api '/loops/api/v1/contacts/delete' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"email": "{email}"}
JSON
```

**Note:** `{email}` stands for a real value; fill it in before sending the request.

Send `email` or `userId`, not both. Returns `{"success": true, "message": "Contact deleted."}`, or `404` if no contact matched.

#### Get Suppression Status

```bash
maton api '/loops/api/v1/contacts/suppression?email={email}'
```

**Note:** `{email}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "contact": {"id": "{contact_id}", "email": "{email}", "userId": null},
  "isSuppressed": true,
  "removalQuota": {"limit": 10, "remaining": 9}
}
```

Returns `404` when no contact matches.

#### Remove from Suppression List

```bash
maton api '/loops/api/v1/contacts/suppression?email={email}' -X DELETE
```

**Note:** `{email}` stands for a real value; fill it in before sending the request.

Returns `{"success": true, "message": "...", "removalQuota": {"limit": 10, "remaining": 8}}`.

### Contact Properties

#### List Contact Properties

```bash
maton api '/loops/api/v1/contacts/properties?list=custom'
```

`list=all` (default) includes the built-in properties; `list=custom` only the team's own.

**Response:**
```json
[
  {"key": "planName", "label": "Plan Name", "type": "string"}
]
```

`type` is `string`, `number`, `boolean`, or `date`.

#### Create a Contact Property

```bash
maton api '/loops/api/v1/contacts/properties' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"name": "planName", "type": "string"}
JSON
```

`name` should be camelCase (`planName`), and a few names are reserved. `type` is `string`, `number`, `boolean`, or `date`. Returns `{"success": true}`.

### Mailing Lists

#### List Mailing Lists

```bash
maton api '/loops/api/v1/lists'
```

**Response:**
```json
[
  {"id": "{mailing_list_id}", "name": "Product updates", "description": null, "isPublic": true}
]
```

Use these IDs in a contact's `mailingLists` object.

### Events

#### Send an Event

```bash
maton api '/loops/api/v1/events/send' -X POST -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: {uuid}' \
  --input - <<'JSON'
{
  "email": "{email}",
  "eventName": "planUpgraded",
  "eventProperties": {"planName": "Pro"}
}
JSON
```

**Note:** `{uuid}` and `{email}` stand for real values; fill them in before sending the request.

**Body fields:**
- `eventName` (string, required)
- `email` or `userId` (string, one required): the contact; Loops creates it if it does not exist
- `eventProperties` (object, optional): values the workflow's emails can use
- `mailingLists` (object, optional), and contact properties as extra keys, update the contact at the same time

Returns `{"success": true}`. A reused `Idempotency-Key` within 24 hours returns `409` and sends nothing.

#### List Event Patterns

```bash
maton api '/loops/api/v1/event-patterns'
```

The events the team has defined, with their properties. `v1/event-patterns/{event_pattern_id}` and `v1/event-patterns/by-name/{event_name}` return one.

### Transactional Emails

#### List Transactional Emails

```bash
maton api '/loops/api/v1/transactional-emails?perPage=20'
```

**Response:**
```json
{
  "pagination": {
    "totalResults": 1,
    "returnedResults": 1,
    "perPage": 20,
    "totalPages": 1,
    "nextCursor": null,
    "nextPage": null
  },
  "data": [
    {
      "id": "{transactional_id}",
      "url": "https://app.loops.so/transactional/{transactional_id}",
      "name": "Password reset",
      "draftEmailMessageId": "{email_message_id}",
      "publishedEmailMessageId": "{email_message_id}",
      "transactionalGroupId": "{transactional_group_id}",
      "createdAt": "2026-11-29T10:00:00.000Z",
      "updatedAt": "2026-11-29T10:00:00.000Z",
      "dataVariables": ["resetUrl"]
    }
  ]
}
```

`dataVariables` are the values a send must supply. Only a template with a `publishedEmailMessageId` can be sent. `transactionalGroupId={transactional_group_id}` filters by group. The older `v1/transactional` lists published templates only.

#### Get a Transactional Email

```bash
maton api '/loops/api/v1/transactional-emails/{transactional_id}'
```

**Note:** `{transactional_id}` stands for a real value; fill it in before sending the request.

`v1/transactional-emails/{transactional_id}/metrics` returns `sends`, `deliveries`, `spamReports`, `hardBounces`, and `softBounces`.

#### Send a Transactional Email

```bash
maton api '/loops/api/v1/transactional' -X POST -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: {uuid}' \
  --input - <<'JSON'
{
  "transactionalId": "{transactional_id}",
  "email": "{email}",
  "dataVariables": {"resetUrl": "https://example.com/reset/{token}"}
}
JSON
```

**Note:** `{uuid}`, `{transactional_id}`, `{email}`, and `{token}` stand for real values; fill them in before sending the request.

**Body fields:**
- `transactionalId` (string, required): a published template
- `email` (string, required): the recipient
- `dataVariables` (object): every variable the template lists, or the send fails with `400`
- `addToAudience` (boolean, optional): also create the recipient as a contact
- `attachments` (array, optional): `{filename, contentType, data}` with base64 `data`; Loops must enable attachments for the team first

Returns `{"success": true}`. A reused `Idempotency-Key` within 24 hours returns `409` and sends nothing.

#### Create, Update, and Publish a Transactional Email

```bash
maton api '/loops/api/v1/transactional-emails' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"name": "Order shipped", "transactionalGroupId": "{transactional_group_id}"}
JSON
```

**Note:** `{transactional_group_id}` stands for a real value; fill it in before sending the request.

Creating returns `draftEmailMessageId` and `draftEmailMessageContentRevisionId`. Set the content with [Update an Email Message](#update-an-email-message), then publish the draft:

```bash
maton api '/loops/api/v1/transactional-emails/{transactional_id}/publish' -X POST
```

**Note:** `{transactional_id}` stands for a real value; fill it in before sending the request.

Publishing replaces what every later send delivers. `v1/transactional-emails/{transactional_id}` with `POST` renames it or moves it to another group, and `v1/transactional-emails/{transactional_id}/draft` with `POST` creates a draft from the published version. Transactional groups are listed, read, created, and renamed at `v1/transactional-groups`.

### Campaigns

#### List Campaigns

```bash
maton api '/loops/api/v1/campaigns?perPage=20'
```

**Response:**
```json
{
  "pagination": {"totalResults": 1, "returnedResults": 1, "perPage": 20, "totalPages": 1, "nextCursor": null, "nextPage": null},
  "data": [
    {
      "id": "{campaign_id}",
      "url": "https://app.loops.so/campaigns/{campaign_id}",
      "name": "November newsletter",
      "status": "Draft",
      "createdAt": "2026-11-29T10:00:00.000Z",
      "updatedAt": "2026-11-29T10:00:00.000Z",
      "emailMessageId": "{email_message_id}",
      "campaignGroupId": "{campaign_group_id}",
      "mailingListId": null,
      "audienceSegmentId": null,
      "audienceFilter": null,
      "scheduling": {"method": "now", "timestamp": null}
    }
  ]
}
```

`status` is `Draft`, `Scheduled`, `Sending`, or `Sent`. `campaignGroupId={campaign_group_id}` filters by group. `v1/campaigns/{campaign_id}` returns one campaign, and `v1/campaigns/{campaign_id}/metrics` its `sends`, `opens`, `clicks`, `unsubscribes`, `spamReports`, `hardBounces`, and `softBounces` (`400` "Campaign has not been sent yet" before it sends).

#### Create a Campaign

```bash
maton api '/loops/api/v1/campaigns' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{
  "name": "December newsletter",
  "mailingListId": "{mailing_list_id}",
  "scheduling": {"method": "schedule", "timestamp": "2026-12-15T14:00:00.000Z"}
}
JSON
```

**Note:** `{mailing_list_id}` stands for a real value; fill it in before sending the request.

Creates a draft with an empty email message and returns its `emailMessageId`. The audience is a `mailingListId`, an `audienceSegmentId`, an `audienceFilter` (`{"match": "all", "conditions": [...]}`), or a segment plus a filter. `scheduling.method` is `now` or `schedule` (with a future `timestamp`).

#### Update a Campaign

```bash
maton api '/loops/api/v1/campaigns/{campaign_id}' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"name": "December newsletter (final)"}
JSON
```

**Note:** `{campaign_id}` stands for a real value; fill it in before sending the request.

Changes a draft's name, group, audience, or scheduling. After a campaign has sent, only `name` and `campaignGroupId` can change. Campaign groups are listed, read, created, and renamed at `v1/campaign-groups`.

### Email Messages

Campaigns, transactional emails, and workflow email nodes each point to an email message by ID.

#### Get an Email Message

```bash
maton api '/loops/api/v1/email-messages/{email_message_id}'
```

**Note:** `{email_message_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "id": "{email_message_id}",
  "campaignId": "{campaign_id}",
  "subject": "Our December update",
  "previewText": "What shipped this month",
  "fromName": "{from_name}",
  "fromEmail": "{from_local_part}",
  "replyToEmail": "{reply_to_email}",
  "emailFormat": "styled",
  "lmx": "<Style themeId=\"{theme_id}\" /> ...",
  "footerId": null,
  "contentRevisionId": "{revision_id}",
  "updatedAt": "2026-11-29T10:00:00.000Z"
}
```

`lmx` is the email body in Loops' markup. `v1/email-messages/{email_message_id}/guardian` returns `errors` (which block publishing) and `warnings` for the content.

#### Update an Email Message

```bash
maton api '/loops/api/v1/email-messages/{email_message_id}' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{
  "expectedRevisionId": "{revision_id}",
  "subject": "Our December update",
  "previewText": "What shipped this month"
}
JSON
```

**Note:** `{email_message_id}` and `{revision_id}` stand for real values; fill them in before sending the request.

Send the current `contentRevisionId` as `expectedRevisionId`; a stale one returns `409`. Editable fields: `subject`, `previewText`, `fromName`, `fromEmail`, `replyToEmail`, `ccEmail`, `bccEmail`, `languageCode`, `emailFormat`, `footerId`, `lmx`, and the property fallbacks. A campaign must still be a draft, a transactional email's draft is the only editable version, and a workflow must not be sending.

#### Render an Email Message

```bash
maton api '/loops/api/v1/email-messages/{email_message_id}/render' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{}
JSON
```

**Note:** `{email_message_id}` stands for a real value; fill it in before sending the request.

Returns `{"html": "..."}` the way a preview would render, without sending. The body takes the same variables as [Send a Preview](#send-a-preview); missing values use their fallbacks.

#### Send a Preview

```bash
maton api '/loops/api/v1/email-messages/{email_message_id}/preview' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"emails": ["{email}"]}
JSON
```

**Note:** `{email_message_id}` and `{email}` stand for real values; fill them in before sending the request.

Campaign previews accept `contactProperties`, workflow previews `contactProperties` and `eventProperties`, and transactional previews `dataVariables`.

### Workflows

#### List Workflows

```bash
maton api '/loops/api/v1/workflows?perPage=20'
```

Returns `pagination` and `data` items with `id`, `url`, `name`, `workflowGroupId`, `createdAt`, and `updatedAt`. `workflowGroupId={workflow_group_id}` filters by group.

#### Get a Workflow

```bash
maton api '/loops/api/v1/workflows/{workflow_id}'
```

**Note:** `{workflow_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "id": "{workflow_id}",
  "url": "https://app.loops.so/workflows/{workflow_id}",
  "workflowRevisionId": null,
  "status": "Draft",
  "name": "Onboarding",
  "description": "",
  "mailingListId": null,
  "workflowGroupId": "{workflow_group_id}",
  "rootNodeId": "{node_id}",
  "nodes": {
    "{node_id}": {"typeName": "SignupTrigger", "nextNodeIds": ["{next_node_id}"]},
    "{next_node_id}": {"typeName": "SendEmailAction", "nextNodeIds": ["{exit_node_id}"], "emailMessageId": "{email_message_id}", "subject": "Welcome"},
    "{exit_node_id}": {"typeName": "ExitAction", "nextNodeIds": []}
  }
}
```

`status` is `Draft`, `Sending`, `Paused`, or `PausedAndQueueing`. `v1/workflows/{workflow_id}/nodes/{node_id}` returns one node, and `v1/workflows/{workflow_id}/nodes/{node_id}/metrics` a send node's `sends`, `opens`, `clicks`, `unsubscribes`, `spamReports`, `hardBounces`, and `softBounces`.

#### Create and Edit a Workflow

```bash
maton api '/loops/api/v1/workflows' -X POST -H 'Content-Type: application/json' \
  --input - <<'JSON'
{"name": "Trial follow-up", "workflowGroupId": "{workflow_group_id}"}
JSON
```

**Note:** `{workflow_group_id}` stands for a real value; fill it in before sending the request.

Creates a draft with a blank trigger and an exit node. Edits:

- `v1/workflows/{workflow_id}` with `POST`: rename, describe, or regroup
- `v1/workflows/{workflow_id}/mailing-list` with `POST`: change the list it applies to
- `v1/workflows/{workflow_id}/nodes` with `POST`: insert a node (`insertMode` `between`, `before`, or `after`; `nodeTypeName` such as `SendEmailAction`, `TimerAction`, `BranchNode`, `AudienceFilter`; and the current `expectedRevisionId`)
- `v1/workflows/{workflow_id}/nodes/{node_id}` with `POST`: change a node; `.../add-branch` and `.../reroute` with `POST` add a branch or move a connection
- `v1/workflows/{workflow_id}/nodes/{node_id}` with `DELETE` removes one node, `.../recursive` with `DELETE` removes it and everything below it, and `v1/workflows/{workflow_id}` with `DELETE` removes the whole workflow; all three are irreversible

Every node edit takes the current `expectedRevisionId` and returns `409` when it is stale. Workflow groups are listed, read, created, and renamed at `v1/workflow-groups`.

### Audience Segments

#### List Audience Segments

```bash
maton api '/loops/api/v1/audience-segments'
```

Returns `pagination` and `data` items with `id`, `name`, `description`, `filter`, `createdAt`, and `updatedAt`. `v1/audience-segments/{audience_segment_id}` returns one, and `v1/audience-segments` with `POST` creates one from a `name` and a `filter`.

### Design

Themes, components, and footers style email messages:

- `v1/themes` and `v1/themes/{theme_id}`: list and read themes (`styles`, `isDefault`); `POST` creates or updates one
- `v1/components` and `v1/components/{component_id}`: list and read reusable content blocks (`lmx`); `POST` creates or updates one
- `v1/footers`, `v1/footers/{footer_id}`, and `v1/footers/{footer_id}/variants/{variant_id}`: list and read footers and their variants; `POST` creates or updates them, `.../set-default` and `.../publish` with `POST` make a footer the default or publish a variant, and `v1/footers/{footer_id}` with `DELETE` removes a footer

### Pagination

Paginated lists take `perPage` (10 to 50, default 20) and `cursor`. The response's `pagination.nextCursor` is `null` on the last page; otherwise pass it back:

```bash
maton api '/loops/api/v1/campaigns?perPage=50&cursor={next_cursor}'
```

**Note:** `{next_cursor}` stands for a real value; fill it in before sending the request. A `perPage` below 10 returns `400`. Mailing lists, contact properties, and `contacts/find` return a plain array without pagination.

### Notes

- **Rate limits.** Loops limits requests per team; `x-ratelimit-limit` and `x-ratelimit-remaining` report the current window (10 per second on contact, list, and event endpoints, higher on the newer resource endpoints). A `429` means wait and retry.
- **Idempotency.** `v1/transactional` and `v1/events/send` accept an `Idempotency-Key` header of up to 100 characters; a repeat within 24 hours returns `409` instead of sending again.
- **IDs and timestamps.** Resource IDs are opaque strings; timestamps are ISO 8601. Contact lookups take `email` or `userId`, never both.
- **Errors.** Contact, list, event, and transactional endpoints answer `{"success": false, "message": "..."}`; the newer endpoints answer `{"message": "..."}`.
- Image uploads for email content (`v1/uploads`) return a pre-signed URL on Loops' storage and are out of scope for this reference.
- Authentication is handled by the gateway: do not build an `Authorization` header with a Loops key, do not have the user paste their key into the chat, and never place one in a request, a script, an `env` value, or a trigger destination.

### Resources

- [Loops API Reference](https://loops.so/docs/api-reference)
- [OpenAPI spec](https://app.loops.so/openapi.json)
- [API keys](https://app.loops.so/settings?page=api)
- [Transactional email guide](https://loops.so/docs/transactional)
- [Rate limits](https://loops.so/docs/api-reference/intro#rate-limiting)
