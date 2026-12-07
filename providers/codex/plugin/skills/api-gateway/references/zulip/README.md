# Zulip

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `zulip`
**Upstream base URL:** the organization's Zulip host, such as `yourorg.zulipchat.com` or a self-hosted server's domain

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `yourorg.zulipchat.com/api/v1/users/me`
- Gateway: `api.maton.ai/zulip/api/v1/users/me`

The connection holds the Zulip URL, an email, and an API key; the gateway sends the email and key as HTTP Basic auth. The email is the one the user logs in with, or a bot's email; the address Zulip shows other members when email visibility is restricted (such as `user1234@yourorg.zulipchat.com`) fails with `401`. The server must be reachable on the public internet over HTTPS: Maton refuses hosts that don't resolve or resolve to private, loopback or reserved addresses. The key isn't checked when the connection is created, so a wrong key still connects and calls then return `401`. The connection's metadata holds the `user_id`, `email`, `name`, and `is_bot` from `api/v1/users/me`, and the `host`.

**Request bodies are form-encoded, not JSON.** Zulip ignores a JSON body and answers `400` with `Missing '...' argument`. Send `-H 'Content-Type: application/x-www-form-urlencoded'` with a form body, or pass parameters with `-f` and `-X GET` for reads. Parameters that take a list or object are JSON-encoded strings inside the form, such as `to=[12,34]` or `narrow=[{"operator":"channel","operand":"general"}]`. Responses are JSON with `"result": "success"` or `"result": "error"`.

Zulip's API calls channels "streams" in paths and fields (`stream_id`, `api/v1/streams`).

### Users

#### Get the Current User

```bash
maton api '/zulip/api/v1/users/me'
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "user_id": 1247527,
  "email": "alex-bot@yourorg.zulipchat.com",
  "delivery_email": "alex-bot@yourorg.zulipchat.com",
  "full_name": "Alex Bot",
  "is_admin": false,
  "is_owner": false,
  "is_guest": false,
  "role": 400,
  "is_bot": true,
  "bot_type": 1,
  "bot_owner_id": 1247057,
  "is_active": true,
  "timezone": "",
  "date_joined": "2026-12-03T22:33+00:00",
  "max_message_id": -1
}
```

`role` is `100` owner, `200` administrator, `300` moderator, `400` member, `600` guest. `max_message_id` is `-1` until the user can see a message.

#### List Users

```bash
maton api '/zulip/api/v1/users'
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "members": [
    {"user_id": 1247057, "email": "user1247057@yourorg.zulipchat.com", "delivery_email": null, "full_name": "Alex Lee", "role": 100, "is_admin": true, "is_owner": true, "is_bot": false, "is_active": true, "timezone": "America/Los_Angeles", "date_joined": "2026-12-03T00:16+00:00"}
  ]
}
```

Every user the connected user can see, including bots (`is_bot`) and deactivated users (`is_active`: `false`). `delivery_email` is `null` when the organization hides real emails; then `email` is a `user{id}@...` placeholder.

#### Get a User

```bash
maton api '/zulip/api/v1/users/{user_id}'
maton api '/zulip/api/v1/users/sam@example.com'
```

**Note:** `{user_id}` stands for a real value; fill it in before sending the request.

Returns `{"user": {...}}` with the same fields as the list.

#### Presence

```bash
maton api '/zulip/api/v1/realm/presence'
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "presences": {
    "user1247057@yourorg.zulipchat.com": {"aggregated": {"client": "website", "status": "active", "timestamp": 1796339834}}
  },
  "server_timestamp": 1796583044.641361
}
```

`status` is `active` or `idle`; users who haven't been online recently are left out.

#### User Groups

```bash
maton api '/zulip/api/v1/user_groups'
maton api '/zulip/api/v1/user_groups/{group_id}/members'
```

**Note:** `{group_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "user_groups": [
    {"id": 1819118, "name": "role:owners", "description": "Owners of this organization", "members": [1247057], "direct_subgroup_ids": [], "is_system_group": true, "deactivated": false}
  ]
}
```

System groups (`role:owners`, `role:members`, `role:nobody`, ...) mirror roles; channel permission fields such as `can_send_message_group` hold one of these group IDs. `POST api/v1/user_groups/create` and `.../{group_id}/members` create groups and change their members.

### Channels

#### List Channels

```bash
maton api '/zulip/api/v1/streams'
maton api '/zulip/api/v1/users/me/subscriptions'
```

**Response** (`api/v1/streams`):
```json
{
  "result": "success",
  "msg": "",
  "streams": [
    {
      "stream_id": 661167,
      "name": "general",
      "description": "Everyone is added to this channel.",
      "invite_only": false,
      "is_web_public": false,
      "is_archived": false,
      "history_public_to_subscribers": true,
      "subscriber_count": 2,
      "first_message_id": 645615435,
      "date_created": 1796257012,
      "can_send_message_group": 1819123
    }
  ]
}
```

`api/v1/streams` returns the channels the user can access; `api/v1/users/me/subscriptions` only those the user is subscribed to, with per-user settings such as `color` and notifications. A bot sees no channel history until it's subscribed.

#### Get a Channel ID

```bash
maton api '/zulip/api/v1/get_stream_id?stream=general'
```

**Response:**
```json
{"result": "success", "msg": "", "stream_id": 661167}
```

`GET api/v1/streams/{stream_id}` returns one channel.

#### List a Channel's Subscribers

```bash
maton api '/zulip/api/v1/streams/{stream_id}/members'
```

**Note:** `{stream_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"result": "success", "msg": "", "subscribers": [1247057, 1247527]}
```

#### List Topics in a Channel

```bash
maton api '/zulip/api/v1/users/me/{stream_id}/topics'
```

**Note:** `{stream_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"result": "success", "msg": "", "topics": [{"name": "release planning", "max_id": 647533760}, {"name": "greetings", "max_id": 645615435}]}
```

Newest first; `max_id` is the topic's latest message.

#### Subscribe or Unsubscribe

```bash
maton api '/zulip/api/v1/users/me/subscriptions' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
subscriptions=[{"name":"general"}]
BODY
maton api '/zulip/api/v1/users/me/subscriptions' -X DELETE -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
subscriptions=["general"]
BODY
```

**Response** (subscribe):
```json
{"result": "success", "msg": "", "subscribed": {"1247527": ["general"]}, "already_subscribed": {}, "new_subscription_messages_sent": true}
```

Subscribing to a channel name that doesn't exist creates the channel, and Zulip's notification bot may announce the subscription. `principals` (a JSON list of user IDs) subscribes or unsubscribes other users. The unsubscribe response lists `removed` and `not_removed`.

### Messages

#### Get Messages

```bash
maton api '/zulip/api/v1/messages?anchor=newest&num_before=20&num_after=0&apply_markdown=false'
maton api '/zulip/api/v1/messages' -X GET -f anchor=newest -f num_before=20 -f num_after=0 -f apply_markdown=false \
  -f 'narrow=[{"operator":"channel","operand":"general"},{"operator":"topic","operand":"release planning"}]'
```

**Query parameters:**
- `anchor` - A message ID, `newest`, `oldest`, or `first_unread`
- `num_before`, `num_after` - Messages on each side of the anchor, up to 5,000 in total
- `narrow` - JSON list of `{operator, operand}` filters, like Zulip's search: `channel`, `topic`, `sender`, `dm` (user IDs or emails), `is` (`unread`, `starred`, `mentioned`, `dm`, `resolved`), `has` (`link`, `attachment`, `image`, `reaction`), `near`, `id`, and `search` (full text)
- `apply_markdown` - `false` returns the Markdown source instead of HTML

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "anchor": 10000000000000000,
  "found_newest": true,
  "found_oldest": true,
  "history_limited": false,
  "messages": [
    {
      "id": 647533760,
      "type": "stream",
      "stream_id": 661167,
      "display_recipient": "general",
      "subject": "release planning",
      "sender_id": 1247527,
      "sender_full_name": "Alex Bot",
      "sender_email": "alex-bot@yourorg.zulipchat.com",
      "content": "Shipping tomorrow.",
      "timestamp": 1796583065,
      "last_edit_timestamp": 1796583067,
      "reactions": [{"emoji_name": "thumbs_up", "emoji_code": "1f44d", "reaction_type": "unicode_emoji", "user_id": 1247527}],
      "flags": ["starred"],
      "client": "Maton CLI"
    }
  ]
}
```

A message's topic is `subject`. For a direct message, `type` is `private` and `display_recipient` is a list of the participants. Without a narrow, messages come from the user's combined feed, including direct messages. Page backward by passing the oldest `id` as `anchor` until `found_oldest` is `true`.

#### Get One Message

```bash
maton api '/zulip/api/v1/messages/{message_id}?apply_markdown=false'
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

Returns `{"message": {...}, "raw_content": "..."}`, the message plus its Markdown source.

#### Send a Message

```bash
maton api '/zulip/api/v1/messages' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
type=channel&to=general&topic=release%20planning&content=Shipping%20today.
BODY
maton api '/zulip/api/v1/messages' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
type=direct&to=[12,34]&content=Can%20you%20review%20this%3F
BODY
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "id": 647533760,
  "message_url": "https://yourorg.zulipchat.com/#narrow/channel/661167-general/topic/release.20planning/near/647533760"
}
```

For a channel message, `to` is the channel name or ID and `topic` is required. For a direct message, `to` is a JSON list of user IDs (or emails). `content` is Zulip Markdown; `@**Full Name**` mentions a user and notifies them. Servers older than Zulip 9.0 take `type=stream` instead of `channel`.

#### Edit a Message

```bash
maton api '/zulip/api/v1/messages/{message_id}' -X PATCH -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
content=Shipping%20tomorrow.
BODY
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"result": "success", "msg": "", "detached_uploads": []}
```

`PATCH` changes `content`, or moves messages with `topic` (and `propagate_mode` `change_one`, `change_later`, or `change_all`) or `stream_id`. The organization's settings decide who may edit, move, and delete, and for how long.

#### Message Edit History

```bash
maton api '/zulip/api/v1/messages/{message_id}/history'
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "message_history": [
    {"content": "Shipping today.", "topic": "release planning", "timestamp": 1796583065, "user_id": 1247527},
    {"content": "Shipping tomorrow.", "prev_content": "Shipping today.", "topic": "release planning", "timestamp": 1796583067, "user_id": 1247527}
  ]
}
```

#### Delete a Message

```bash
maton api '/zulip/api/v1/messages/{message_id}' -X DELETE
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

Returns `{"result": "success"}`. Deletion is permanent.

#### Reactions

```bash
maton api '/zulip/api/v1/messages/{message_id}/reactions' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
emoji_name=thumbs_up
BODY
```

**Note:** `{message_id}` stands for a real value; fill it in before sending the request.

`DELETE` on the same path with the same `emoji_name` removes the reaction.

#### Flags and Read State

```bash
maton api '/zulip/api/v1/messages/flags' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
messages=[647533760]&op=add&flag=read
BODY
```

**Response:**
```json
{"result": "success", "msg": "", "messages": [647533760], "ignored_because_not_subscribed_channels": []}
```

`flag` is `read` or `starred`; `op` is `add` or `remove`. `api/v1/mark_stream_as_read` (`stream_id`) and `api/v1/mark_topic_as_read` (`stream_id`, `topic_name`) mark a whole channel or topic read. `GET api/v1/messages/{message_id}/read_receipts` returns the `user_ids` who have read a message.

#### Render Markdown

```bash
maton api '/zulip/api/v1/messages/render' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
content=**bold**%20%40**Alex%20Lee**
BODY
```

**Response:**
```json
{"result": "success", "msg": "", "rendered": "<p><strong>bold</strong> <span class=\"user-mention\" data-user-id=\"1247057\">@Alex Lee</span></p>"}
```

A read: it previews content, including whether a mention resolves, without sending anything.

### Scheduled Messages and Drafts

#### Schedule a Message

```bash
maton api '/zulip/api/v1/scheduled_messages' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
type=channel&to=661167&topic=release%20planning&content=Reminder%3A%20demo%20at%203.&scheduled_delivery_timestamp=1798761600
BODY
```

**Response:**
```json
{"result": "success", "msg": "", "scheduled_message_id": 151615}
```

`to` is a channel ID (or a JSON list of user IDs with `type=direct`); `scheduled_delivery_timestamp` is Unix seconds. `GET api/v1/scheduled_messages` lists pending ones, and `PATCH` and `DELETE .../{scheduled_message_id}` change or cancel one.

#### Drafts

```bash
maton api '/zulip/api/v1/drafts'
maton api '/zulip/api/v1/drafts' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
drafts=[{"type":"stream","to":[661167],"topic":"release planning","content":"Draft reply","timestamp":1796583100}]
BODY
```

**Response** (list):
```json
{"result": "success", "msg": "", "count": 1, "drafts": [{"id": 11510, "type": "stream", "to": [661167], "topic": "release planning", "content": "Draft reply", "timestamp": 1796583100}]}
```

Creating returns `{"ids": [11510]}`. Drafts use `type` `stream` or `private`, and sync to the user's Zulip apps. `PATCH` and `DELETE api/v1/drafts/{draft_id}` change or remove one.

### Server Settings

```bash
maton api '/zulip/api/v1/server_settings'
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "zulip_version": "14.0-dev-103-ga280ad5c7e",
  "zulip_feature_level": 527,
  "realm_name": "Acme",
  "realm_url": "https://yourorg.zulipchat.com",
  "authentication_methods": {"password": true, "google": true, "github": true}
}
```

Use `zulip_feature_level` to tell which parameters an older self-hosted server supports.

### More Endpoints

The connection reaches the rest of the Zulip API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/zulip#permissions. They include custom emoji, linkifiers, custom profile fields, attachments, invitations, reminders, saved snippets, and alert words.

### Notes

- **Errors** are JSON: `{"result": "error", "msg": "...", "code": "..."}`. `401` with `Invalid API key` or `Malformed API key` (code `UNAUTHORIZED`) means a wrong key or email; `400` a missing or invalid argument (`code` `BAD_REQUEST`, or a more specific one); `403` the user may not do that; `404` an unknown path or object.
- **Rate limits** are per user. A `429` (code `RATE_LIMIT_HIT`) comes with `Retry-After` (seconds); responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
- **IDs:** users, channels, and messages have integer IDs; topics are identified by channel and name.
- **Timestamps** are Unix seconds.
- **Bots:** a Generic bot (Personal settings → Bots → Add a new bot, bot type **Generic bot**) has its own email and key, and posts under its own name; a dedicated bot is the narrower choice for automation. Incoming webhook bots can't use the API: every call returns `401` "This API is not available to incoming webhook bots."
- The gateway calls only the connection's host over HTTPS. `api/v1/register` and `api/v1/events` (real-time event queues) and file uploads aren't covered here.

### Resources

- [Zulip REST API](https://zulip.com/api/)
- [Zulip OpenAPI specification](https://raw.githubusercontent.com/zulip/zulip/main/zerver/openapi/zulip.yaml)
- [Construct a narrow](https://zulip.com/api/construct-narrow)
- [Zulip connection guide](https://www.maton.ai/docs/connections/zulip)
- [Maton CLI Manual](https://cli.maton.ai/manual)
