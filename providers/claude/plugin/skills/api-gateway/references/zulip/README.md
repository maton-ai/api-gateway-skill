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
  "user_id": 5,
  "email": "user@example.com",
  "delivery_email": "user@example.com",
  "full_name": "Ada Lovelace",
  "is_admin": false,
  "is_owner": false,
  "role": 400,
  "is_bot": false,
  "is_active": true,
  "timezone": "Europe/London",
  "max_message_id": 30
}
```

`role` is `100` owner, `200` administrator, `300` moderator, `400` member, `600` guest.

#### List and Get Users

```bash
maton api '/zulip/api/v1/users'
maton api '/zulip/api/v1/users/{user_id}'
maton api '/zulip/api/v1/users/user@example.com'
```

`api/v1/users` returns `members`, every user the connected user can see, including bots (`is_bot`) and deactivated users (`is_active`: `false`).

### Channels

#### List Channels

```bash
maton api '/zulip/api/v1/streams'
maton api '/zulip/api/v1/users/me/subscriptions'
maton api '/zulip/api/v1/get_stream_id?stream=general'
```

**Response** (`api/v1/streams`):
```json
{
  "result": "success",
  "msg": "",
  "streams": [
    {"stream_id": 1, "name": "general", "description": "Everyone is added to this channel.", "invite_only": false, "is_archived": false, "subscriber_count": 10}
  ]
}
```

`api/v1/streams` returns the channels the user can access; `api/v1/users/me/subscriptions` only those the user is subscribed to. `get_stream_id` turns a channel name into its ID.

#### List Topics in a Channel

```bash
maton api '/zulip/api/v1/users/me/{stream_id}/topics'
```

**Response:**
```json
{"result": "success", "msg": "", "topics": [{"max_id": 26, "name": "release planning"}, {"max_id": 23, "name": "standup"}]}
```

#### Subscribe to a Channel

```bash
maton api '/zulip/api/v1/users/me/subscriptions' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
subscriptions=[{"name":"general"}]
BODY
```

A channel named here that doesn't exist is created. `principals` (a JSON list of user IDs) subscribes other users. `DELETE api/v1/users/me/subscriptions` with the same `subscriptions` (a JSON list of names) unsubscribes.

### Messages

#### Get Messages

```bash
maton api '/zulip/api/v1/messages?anchor=newest&num_before=20&num_after=0&apply_markdown=false'
maton api '/zulip/api/v1/messages' -X GET -f anchor=newest -f num_before=20 -f num_after=0 \
  -f 'narrow=[{"operator":"channel","operand":"general"},{"operator":"topic","operand":"standup"}]'
```

**Response:**
```json
{
  "result": "success",
  "msg": "",
  "anchor": 21,
  "found_newest": true,
  "messages": [
    {"id": 21, "type": "stream", "stream_id": 1, "display_recipient": "general", "subject": "standup", "sender_id": 4, "sender_full_name": "Ada Lovelace", "content": "Shipping today.", "timestamp": 1764000000, "flags": ["read"]}
  ]
}
```

`anchor` is a message ID, `newest`, `oldest`, or `first_unread`; `num_before` and `num_after` count messages on each side of it (up to 5,000). `narrow` filters like Zulip's search: operators include `channel`, `topic`, `sender`, `dm` (user IDs or emails), `is` (`unread`, `starred`, `mentioned`, `dm`), `has` (`link`, `attachment`), and `search` (full text). Without a narrow, messages come from the user's combined feed, including direct messages. `apply_markdown=false` returns the Markdown source instead of HTML. A message's topic is `subject`; `api/v1/messages/{message_id}` fetches one message.

#### Send a Message

```bash
maton api '/zulip/api/v1/messages' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
type=channel&to=general&topic=standup&content=Shipping%20today.
BODY
maton api '/zulip/api/v1/messages' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
type=direct&to=[12,34]&content=Can%20you%20review%20this%3F
BODY
```

**Response:**
```json
{"result": "success", "msg": "", "id": 42}
```

For a channel message, `to` is the channel name or ID and `topic` is required. For a direct message, `to` is a JSON list of user IDs (or emails). `content` is Zulip Markdown; `@**Full Name**` mentions a user and notifies them. Servers older than Zulip 9.0 take `type=stream` instead of `channel`.

#### Edit or Delete a Message

```bash
maton api '/zulip/api/v1/messages/{message_id}' -X PATCH -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
content=Shipping%20tomorrow.
BODY
maton api '/zulip/api/v1/messages/{message_id}' -X DELETE
```

`PATCH` changes `content`, or moves messages with `topic` (and `propagate_mode` `change_one`, `change_later`, or `change_all`) or `stream_id`. The organization's settings decide who may edit, move, and delete, and for how long. `DELETE` is permanent.

#### Reactions and Read State

```bash
maton api '/zulip/api/v1/messages/{message_id}/reactions' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
emoji_name=thumbs_up
BODY
maton api '/zulip/api/v1/messages/flags' -X POST -H 'Content-Type: application/x-www-form-urlencoded' --input - <<'BODY'
messages=[21,42]&op=add&flag=read
BODY
```

`DELETE` on `reactions` with the same `emoji_name` removes a reaction. `api/v1/messages/flags` adds or removes `read` or `starred` on messages; `api/v1/mark_stream_as_read` and `api/v1/mark_topic_as_read` mark a channel or topic read.

### Server Settings

```bash
maton api '/zulip/api/v1/server_settings'
```

Returns the server's `zulip_version`, `zulip_feature_level`, `realm_name`, and `realm_url`. Use the feature level to tell which parameters an older self-hosted server supports.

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
