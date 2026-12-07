# Customer.io

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `customer-io`
**Upstream base URL:** `api.customer.io` (US) or `api-eu.customer.io` (EU)

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.customer.io/v1/segments`
- Gateway: `api.maton.ai/customer-io/v1/segments`

The connection holds a Customer.io App API key, created in Customer.io under Account Settings → API Credentials; the gateway sends it as a Bearer token. A private key names its region (`sk_us_...` or `sk_eu_...`), and the gateway sends `sk_eu_` keys to `api-eu.customer.io` and every other key, including legacy App API keys, to `api.customer.io`, so a legacy key only works for a US workspace. The gateway also strips a trailing slash, which Customer.io would otherwise redirect. The connection's metadata holds the `workspace_id` and `workspace_name` when the key reaches one workspace, or `workspace_count` when it reaches several, read from `v1/workspaces`.

Only the **App API** is supported. The Track API (`track.customer.io`, identifying people and sending events) and Data Pipelines use their own keys and are not reachable through this connection. In the App API, `v1/campaigns` are what the Customer.io UI calls *campaigns* (automations), `v1/newsletters` are *broadcasts* (one-time sends), and `v1/broadcasts` are API-triggered broadcasts.

### Workspaces

#### List Workspaces

```bash
maton api '/customer-io/v1/workspaces'
```

**Response:**
```json
{
  "workspaces": [
    {"id": 123456, "name": "Acme Production", "messages_sent": 15230, "billable_messages_sent": 15230, "people": 8421, "object_types": 2, "objects": 340}
  ]
}
```

A key created for one workspace reaches only that workspace; every other call runs against it.

### People

#### Find People by Email

```bash
maton api '/customer-io/v1/customers?email=alex@example.com'
```

**Response:**
```json
{
  "results": [
    {"id": "user-123", "email": "alex@example.com", "cio_id": "a3000001"}
  ]
}
```

An email can match more than one person when the workspace doesn't use email as an identifier. `cio_id` is Customer.io's own ID for the person.

#### Search People

```bash
maton api '/customer-io/v1/customers' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"filter": {"and": [{"segment": {"id": 7}}, {"attribute": {"field": "plan", "operator": "eq", "value": "pro"}}]}, "limit": 50}
JSON
```

**Response:**
```json
{
  "identifiers": [{"id": "user-123", "email": "alex@example.com", "cio_id": "a3000001"}],
  "ids": ["user-123"],
  "next": ""
}
```

A read despite the `POST`. `filter` combines `and`, `or`, and `not` groups of `segment` conditions (`{"id": ...}`) and `attribute` conditions (`field`, `operator` `eq` or `exists`, `value`). `limit` is up to 1,000; pass a non-empty `next` back as `start` for the next page.

#### Get a Person

```bash
maton api '/customer-io/v1/customers/{customer_id}/attributes'
maton api '/customer-io/v1/customers/{customer_id}/attributes?id_type=email'
```

**Note:** `{customer_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "customer": {
    "id": "user-123",
    "identifiers": {"id": "user-123", "email": "alex@example.com", "cio_id": "a3000001"},
    "attributes": {"email": "alex@example.com", "plan": "pro", "created_at": "1796344664"},
    "timestamps": {"plan": 1796344664},
    "unsubscribed": false,
    "devices": []
  }
}
```

`{customer_id}` is the person's `id` by default; `id_type=email`, `id_type=phone`, or `id_type=cio_id` looks them up by another identifier (email and phone only when the workspace uses them as identifiers). An unknown person returns `404`. `POST v1/customers/attributes` with `{"ids": [...]}` returns up to 100 people at once.

#### A Person's Segments, Messages, and Activity

```bash
maton api '/customer-io/v1/customers/{customer_id}/segments'
maton api '/customer-io/v1/customers/{customer_id}/messages?limit=20'
maton api '/customer-io/v1/customers/{customer_id}/activities?limit=20&type=email_opened'
```

**Note:** `{customer_id}` stands for a real value; fill it in before sending the request.

`segments` lists the segments the person belongs to; `messages` the deliveries sent to them, newest first; `activities` their events, attribute changes, and message activity, filterable by `type` (such as `event`, `attribute_change`, `email_sent`, `email_opened`, `email_clicked`) and `name` for event names. `.../relationships`, `.../subscription_preferences`, and `.../optouts` return the person's object relationships, preferences, and opt-outs.

### Segments

#### List Segments

```bash
maton api '/customer-io/v1/segments'
maton api '/customer-io/v1/segments/{segment_id}'
```

**Note:** `{segment_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "segments": [
    {"id": 7, "name": "Pro customers", "description": "People on the pro plan.", "state": "finished", "type": "dynamic", "tags": [], "created_at": 1796344664, "updated_at": 1796344664}
  ]
}
```

`type` is `dynamic` (computed from `conditions`, which the list includes) or `manual`. `state` is `finished` once Customer.io has computed the members.

#### Count and List Members

```bash
maton api '/customer-io/v1/segments/{segment_id}/customer_count'
maton api '/customer-io/v1/segments/{segment_id}/membership?limit=100'
```

**Note:** `{segment_id}` stands for a real value; fill it in before sending the request.

**Response** (`customer_count`):
```json
{"segment_id": 7, "count": 412}
```

`membership` returns `ids`, `identifiers`, and `next`, which goes back as `start` for the next page.

#### Create or Delete a Segment

```bash
maton api '/customer-io/v1/segments' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"segment": {"name": "Beta testers", "description": "Hand-picked beta group"}}
JSON
maton api '/customer-io/v1/segments/{segment_id}/used_by'
maton api '/customer-io/v1/segments/{segment_id}' -X DELETE
```

**Note:** `{segment_id}` stands for a real value; fill it in before sending the request.

**Response** (create):
```json
{"segment": {"id": 15, "name": "Beta testers", "description": "Hand-picked beta group", "state": "finished", "type": "manual", "created_at": 1796556886}}
```

The API creates manual segments only; people are added to them through the Track API, which this connection can't reach. `used_by` lists the campaigns and broadcasts that depend on a segment, so check it before a delete, which returns `204`.

### Campaigns (Automations)

```bash
maton api '/customer-io/v1/campaigns'
maton api '/customer-io/v1/campaigns/{campaign_id}'
maton api '/customer-io/v1/campaigns/{campaign_id}/actions'
maton api '/customer-io/v1/campaigns/{campaign_id}/metrics?period=days&steps=30'
```

**Note:** `{campaign_id}` stands for a real value; fill it in before sending the request.

**Response** (list):
```json
{
  "campaigns": [
    {"id": 3, "name": "Onboarding", "type": "segment", "active": true, "state": "running", "trigger_segment_ids": [7], "actions": [{"id": 11, "type": "email"}], "created": 1796344664, "updated": 1796344664}
  ]
}
```

`actions` are the campaign's messages and delays; `.../actions/{action_id}` returns one action's content and `.../actions/{action_id}/metrics` its numbers. `metrics` returns series of sent, delivered, opened, clicked, converted, bounced, and unsubscribed counts per `period` (`hours`, `days`, `weeks`, `months`) over `steps` periods. `.../journey_metrics` and `.../metrics/links` break them down further.

### Broadcasts

#### One-Time Sends (Newsletters)

```bash
maton api '/customer-io/v1/newsletters?limit=20'
maton api '/customer-io/v1/newsletters/{newsletter_id}'
maton api '/customer-io/v1/newsletters/{newsletter_id}/metrics?period=days&steps=7'
```

**Note:** `{newsletter_id}` stands for a real value; fill it in before sending the request.

**Response** (list):
```json
{
  "newsletters": [
    {"id": 21, "name": "December update", "type": "email", "sent_at": 1796500000, "recipient_segment_ids": [7], "content_ids": [31], "created": 1796344664, "updated": 1796500000}
  ],
  "next": ""
}
```

`POST v1/newsletters/{newsletter_id}/send` and `.../schedule` send a draft to its whole audience, so confirm the audience and content with the user first.

#### API-Triggered Broadcasts

```bash
maton api '/customer-io/v1/broadcasts'
maton api '/customer-io/v1/campaigns/{broadcast_id}/triggers' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"emails": ["alex@example.com"], "data": {"headline": "Our December update"}}
JSON
maton api '/customer-io/v1/campaigns/{broadcast_id}/triggers/{trigger_id}'
```

**Note:** `{broadcast_id}` and `{trigger_id}` stand for real values; fill each of them in before sending the request.

**Response** (trigger):
```json
{"id": 2019}
```

The trigger sends the broadcast to the people in `emails` or `ids`, to a `per_user_data` list, to a `recipients` filter, or, with none of them, to the broadcast's own audience; `data` fills its Liquid variables. Check the returned `id` with `.../triggers/{trigger_id}` and `.../triggers/{trigger_id}/errors`. Customer.io accepts one trigger request every 10 seconds per workspace.

### Transactional Messages

#### List Templates

```bash
maton api '/customer-io/v1/transactional'
maton api '/customer-io/v1/transactional/{transactional_id}/contents'
maton api '/customer-io/v1/transactional/{transactional_id}/metrics?period=days&steps=30'
```

**Note:** `{transactional_id}` stands for a real value; fill it in before sending the request.

**Response** (list):
```json
{
  "messages": [
    {"id": 3, "name": "Order receipt", "description": "", "trigger_name": "order_receipt", "send_to_unsubscribed": true, "link_tracking": true, "open_tracking": true, "created_at": 1796344664, "updated_at": 1796344664}
  ]
}
```

`contents` returns each language version with its `subject`, `from`, `body`, and `type`.

#### Send a Transactional Message

```bash
maton api '/customer-io/v1/send/email' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"transactional_message_id": "order_receipt", "to": "alex@example.com", "identifiers": {"email": "alex@example.com"}, "message_data": {"order_id": "A-1001"}}
JSON
```

**Response:**
```json
{"delivery_id": "RAECAAFwnUSneIa0ZXkmq8EdkAM==", "queued_at": 1796556700}
```

`transactional_message_id` is the template's `id` or `trigger_name`; `identifiers` takes one of `id`, `email`, or `cio_id`; `message_data` fills its Liquid variables. The message goes out at once. `v1/send/sms`, `v1/send/push`, `v1/send/in_app`, `v1/send/inbox_message`, `v1/send/web_push`, and `v1/send/whatsapp` work the same way for their channels.

### Deliveries and Activity

```bash
maton api '/customer-io/v1/messages?type=email&metric=bounced&limit=50'
maton api '/customer-io/v1/messages/{message_id}'
maton api '/customer-io/v1/activities?type=email_sent&limit=50'
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

**Response** (`messages`):
```json
{
  "messages": [
    {"id": "RAECAAFwnUSneIa0ZXkmq8EdkAM==", "type": "email", "customer_id": "user-123", "recipient": "alex@example.com", "subject": "Your receipt", "campaign_id": null, "newsletter_id": null, "metrics": {"sent": 1796556700, "delivered": 1796556702}, "created": 1796556700}
  ],
  "next": ""
}
```

Filter deliveries by `type` (`email`, `sms`, `push`, `in_app`, `slack`, `webhook`), `metric` (`sent`, `delivered`, `opened`, `clicked`, `bounced`, `failed`, and others), `campaign_id`, `newsletter_id`, or `action_id`, with `start_ts` and `end_ts` in Unix seconds. `v1/messages/{message_id}/archived_message` returns a sent message's full content.

### Design Studio and Snippets

```bash
maton api '/customer-io/v1/design_studio/emails'
maton api '/customer-io/v1/snippets'
maton api '/customer-io/v1/snippets' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "footer", "value": "Thanks, the Acme team"}
JSON
maton api '/customer-io/v1/snippets/{snippet_name}' -X DELETE
```

**Note:** `{snippet_name}` stands for a real value; fill it in before sending the request.

**Response** (snippet):
```json
{"snippet": {"name": "footer", "value": "Thanks, the Acme team", "updated_at": 1796556911}}
```

Design Studio emails come back with `id`, `name`, `is_template`, and `parent_folder_id`; `POST v1/design_studio/emails/{email_id}/preview` renders one and is a read, while `.../publish` and `.../test_send` are writes. A snippet is reusable content that messages include with `{{snippets.footer}}`, so changing one changes every message that uses it; `PUT` creates or replaces it and `DELETE` returns `204`.

### Audit Logs

```bash
maton api '/customer-io/v1/audit_logs?limit=20'
```

**Response:**
```json
{
  "data": [
    {"id": 62, "timestamp": 1796556913, "object_type": "Snippet", "object_id": "footer", "action": "Deleted", "meta": {"api": {"uri": "/v1/snippets/footer", "method": "DELETE"}}, "changed_from": {"name": "footer", "value": "[REDACTED:9607fd41]"}, "changed_to": null}
  ],
  "pagination": {"limit": 20}
}
```

Records who changed what in the workspace, including API calls; values are redacted.

### More Endpoints

The connection reaches the rest of the App API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/customer-io#permissions. They include objects and object types (`POST v1/objects` is a search), collections, exports (`POST v1/exports/customers` and `v1/exports/deliveries` start one), sender identities, subscription topics, ESP suppressions, reporting webhooks, and `v1/info/ip_addresses`.

### Notes

- **Errors:** `400` an invalid request (`{"meta": {"error": "..."}}`), `401` a wrong or revoked key, or a legacy key used for an EU workspace, `404` not found, `429` rate limited.
- **Pagination:** `limit` and `start`, where `start` is the `next` value of the previous page; an empty `next` is the last page.
- **Rate limits:** the App API allows 10 requests a second, and broadcast triggers one request every 10 seconds per workspace; transactional sends aren't rate limited by Customer.io.
- **Timestamps** are Unix seconds.

### Resources

- [Customer.io App API documentation](https://docs.customer.io/integrations/api/app/)
- [Customer.io connection guide](https://www.maton.ai/docs/connections/customer-io)
- [Maton CLI Manual](https://cli.maton.ai/manual)
