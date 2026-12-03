# Zulip access policy

An access policy limits which endpoints Zulip connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/zulip#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Zulip: its 43 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create zulip --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/bot_storage"},
    {"method": "GET", "path": "api/v1/channel_folders"},
    {"method": "GET", "path": "api/v1/get_stream_id"},
    {"method": "GET", "path": "api/v1/streams"},
    {"method": "GET", "path": "api/v1/streams/{id}"},
    {"method": "GET", "path": "api/v1/streams/{id}/members"},
    {"method": "GET", "path": "api/v1/users/me/subscriptions"},
    {"method": "GET", "path": "api/v1/users/me/{id}/topics"},
    {"method": "GET", "path": "api/v1/users/{id}/channels"},
    {"method": "GET", "path": "api/v1/users/{id}/subscriptions/{id}"},
    {"method": "GET", "path": "api/v1/drafts"},
    {"method": "GET", "path": "api/v1/saved_snippets"},
    {"method": "GET", "path": "api/v1/events"},
    {"method": "GET", "path": "api/v1/invites"},
    {"method": "GET", "path": "api/v1/messages"},
    {"method": "GET", "path": "api/v1/messages/matches_narrow"},
    {"method": "POST", "path": "api/v1/messages/render"},
    {"method": "GET", "path": "api/v1/messages/{id}"},
    {"method": "GET", "path": "api/v1/messages/{id}/history"},
    {"method": "GET", "path": "api/v1/messages/{id}/read_receipts"},
    {"method": "GET", "path": "api/v1/thumbnail/status/{id}/{id}"},
    {"method": "GET", "path": "api/v1/user_uploads/{id}/{id}"},
    {"method": "GET", "path": "api/v1/navigation_views"},
    {"method": "GET", "path": "api/v1/export/realm/consents"},
    {"method": "GET", "path": "api/v1/realm/domains"},
    {"method": "GET", "path": "api/v1/realm/emoji"},
    {"method": "GET", "path": "api/v1/realm/linkifiers"},
    {"method": "GET", "path": "api/v1/realm/presence"},
    {"method": "GET", "path": "api/v1/realm/profile_fields"},
    {"method": "GET", "path": "api/v1/server_settings"},
    {"method": "GET", "path": "api/v1/reminders"},
    {"method": "GET", "path": "api/v1/scheduled_messages"},
    {"method": "GET", "path": "api/v1/attachments"},
    {"method": "GET", "path": "api/v1/user_groups"},
    {"method": "GET", "path": "api/v1/user_groups/{id}/members"},
    {"method": "GET", "path": "api/v1/user_groups/{id}/members/{id}"},
    {"method": "GET", "path": "api/v1/user_groups/{id}/subgroups"},
    {"method": "GET", "path": "api/v1/users"},
    {"method": "GET", "path": "api/v1/users/me"},
    {"method": "GET", "path": "api/v1/users/me/alert_words"},
    {"method": "GET", "path": "api/v1/users/{id}"},
    {"method": "GET", "path": "api/v1/users/{id}/presence"},
    {"method": "GET", "path": "api/v1/users/{id}/status"}
  ],
  "deny": []
}
```

## Endpoints

The Zulip endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v1/bot_storage | read | bots | Get a bot’s stored data. |
| PUT | api/v1/bot_storage | write | bots | Update a bot’s stored data. |
| DELETE | api/v1/bot_storage | write | bots | Remove a bot’s stored data. |
| GET | api/v1/calls/bigbluebutton/create | write | channels | Create BigBlueButton video call. |
| POST | api/v1/calls/constructorgroups/create | write | channels | Create Constructor Groups video call. |
| POST | api/v1/calls/google_meet/create | write | channels | Create Google Meet video call. |
| POST | api/v1/calls/nextcloud_talk/create | write | channels | Create Nextcloud Talk video call. |
| POST | api/v1/calls/webex/create | write | channels | Create Webex video call. |
| GET | api/v1/channel_folders | read | channels | Get channel folders. |
| PATCH | api/v1/channel_folders | write | channels | Reorder channel folders. |
| POST | api/v1/channel_folders/create | write | channels | Create a channel folder. |
| PATCH | api/v1/channel_folders/{id} | write | channels | Update a channel folder. |
| POST | api/v1/channels/create | write | channels | Create a channel. |
| POST | api/v1/default_streams | write | channels | Add a default channel. |
| DELETE | api/v1/default_streams | write | channels | Remove a default channel. |
| GET | api/v1/get_stream_id | read | channels | Get channel ID. |
| GET | api/v1/streams | read | channels | Get all channels. |
| GET | api/v1/streams/{id} | read | channels | Get a channel by ID. |
| PATCH | api/v1/streams/{id} | write | channels | Update a channel. |
| DELETE | api/v1/streams/{id} | write | channels | Archive a channel. |
| POST | api/v1/streams/{id}/delete_topic | write | channels | Delete a topic. |
| GET | api/v1/streams/{id}/email_address | write | channels | Get a channel’s email address (anyone with it can post to the channel). |
| GET | api/v1/streams/{id}/members | read | channels | Get channel subscribers. |
| POST | api/v1/user_topics | write | channels | Update personal preferences for a topic. |
| GET | api/v1/users/me/subscriptions | read | channels | Get subscribed channels. |
| POST | api/v1/users/me/subscriptions | write | channels | Subscribe to a channel. |
| DELETE | api/v1/users/me/subscriptions | write | channels | Unsubscribe from a channel. |
| PATCH | api/v1/users/me/subscriptions/muted_topics | write | channels | Topic muting. |
| POST | api/v1/users/me/subscriptions/properties | write | channels | Bulk update subscription settings. |
| PATCH | api/v1/users/me/subscriptions/{id} | write | channels | Update a subscription setting. |
| GET | api/v1/users/me/{id}/topics | read | channels | Get topics in a channel. |
| GET | api/v1/users/{id}/channels | read | channels | Get a user’s subscribed channels. |
| GET | api/v1/users/{id}/subscriptions/{id} | read | channels | Get subscription status. |
| GET | api/v1/drafts | read | drafts | Get drafts. |
| POST | api/v1/drafts | write | drafts | Create drafts. |
| PATCH | api/v1/drafts/{id} | write | drafts | Edit a draft. |
| DELETE | api/v1/drafts/{id} | write | drafts | Delete a draft. |
| GET | api/v1/saved_snippets | read | drafts | Get all saved snippets. |
| POST | api/v1/saved_snippets | write | drafts | Create a saved snippet. |
| PATCH | api/v1/saved_snippets/{id} | write | drafts | Edit a saved snippet. |
| DELETE | api/v1/saved_snippets/{id} | write | drafts | Delete a saved snippet. |
| GET | api/v1/events | read | events | Get events from an event queue. |
| DELETE | api/v1/events | write | events | Delete an event queue. |
| POST | api/v1/register | write | events | Register an event queue. |
| POST | api/v1/rest-error-handling | write | events | Error handling. |
| GET | api/v1/invites | read | invites | Get all invitations. |
| POST | api/v1/invites | write | invites | Send invitations. |
| POST | api/v1/invites/multiuse | write | invites | Create a reusable invitation link. |
| DELETE | api/v1/invites/multiuse/{id} | write | invites | Revoke a reusable invitation link. |
| DELETE | api/v1/invites/{id} | write | invites | Revoke an email invitation. |
| POST | api/v1/invites/{id}/resend | write | invites | Resend an email invitation. |
| POST | api/v1/mark_all_as_read | write | messages | Mark all messages as read. |
| POST | api/v1/mark_stream_as_read | write | messages | Mark messages in a channel as read. |
| POST | api/v1/mark_topic_as_read | write | messages | Mark messages in a topic as read. |
| GET | api/v1/messages | read | messages | Get messages. |
| POST | api/v1/messages | write | messages | Send a message. |
| POST | api/v1/messages/flags | write | messages | Update personal message flags. |
| POST | api/v1/messages/flags/narrow | write | messages | Update personal message flags for narrow. |
| GET | api/v1/messages/matches_narrow | read | messages | Check if messages match a narrow. |
| POST | api/v1/messages/render | read | messages | Render a message. |
| GET | api/v1/messages/{id} | read | messages | Fetch a single message. |
| PATCH | api/v1/messages/{id} | write | messages | Edit a message. |
| DELETE | api/v1/messages/{id} | write | messages | Delete a message. |
| GET | api/v1/messages/{id}/history | read | messages | Get a message’s edit history. |
| POST | api/v1/messages/{id}/reactions | write | messages | Add an emoji reaction. |
| DELETE | api/v1/messages/{id}/reactions | write | messages | Remove an emoji reaction. |
| GET | api/v1/messages/{id}/read_receipts | read | messages | Get a message’s read receipts. |
| POST | api/v1/messages/{id}/report | write | messages | Report a message. |
| GET | api/v1/thumbnail/status/{id}/{id} | read | messages | Check thumbnail status. |
| POST | api/v1/user_uploads | write | messages | Upload a file. |
| GET | api/v1/user_uploads/{id}/{id} | read | messages | Get public temporary URL for an uploaded file. |
| POST | api/v1/mobile_push/e2ee/test_notification | write | mobile | Send an E2EE test notification to mobile device(s). |
| POST | api/v1/mobile_push/register | write | mobile | Register E2EE push device. |
| POST | api/v1/mobile_push/test_notification | write | mobile | Send a test notification to mobile device(s). |
| POST | api/v1/register_client_device | write | mobile | Register a logged-in device. |
| POST | api/v1/remove_client_device | write | mobile | Remove a registered device. |
| GET | api/v1/navigation_views | read | navigation | Get all navigation views. |
| POST | api/v1/navigation_views | write | navigation | Add a navigation view. |
| PATCH | api/v1/navigation_views/{id} | write | navigation | Update the navigation view. |
| DELETE | api/v1/navigation_views/{id} | write | navigation | Remove a navigation view. |
| GET | api/v1/export/realm | write | organization | Get all data exports, with their download URLs. |
| POST | api/v1/export/realm | write | organization | Create a data export. |
| GET | api/v1/export/realm/consents | read | organization | Get data export consent state. |
| DELETE | api/v1/export/realm/{id} | write | organization | Delete a data export. |
| POST | api/v1/realm/deactivate | write | organization | Deactivate an organization. |
| GET | api/v1/realm/domains | read | organization | Get allowed domains. |
| POST | api/v1/realm/domains | write | organization | Add an allowed domain. |
| PATCH | api/v1/realm/domains/{id} | write | organization | Update an allowed domain. |
| DELETE | api/v1/realm/domains/{id} | write | organization | Remove an allowed domain. |
| GET | api/v1/realm/emoji | read | organization | Get all custom emoji. |
| POST | api/v1/realm/emoji/{id} | write | organization | Upload custom emoji. |
| DELETE | api/v1/realm/emoji/{id} | write | organization | Deactivate custom emoji. |
| POST | api/v1/realm/filters | write | organization | Add a linkifier. |
| PATCH | api/v1/realm/filters/{id} | write | organization | Update a linkifier. |
| DELETE | api/v1/realm/filters/{id} | write | organization | Remove a linkifier. |
| GET | api/v1/realm/linkifiers | read | organization | Get linkifiers. |
| PATCH | api/v1/realm/linkifiers | write | organization | Reorder linkifiers. |
| POST | api/v1/realm/playgrounds | write | organization | Add a code playground. |
| DELETE | api/v1/realm/playgrounds/{id} | write | organization | Remove a code playground. |
| GET | api/v1/realm/presence | read | organization | Get presence of all users. |
| GET | api/v1/realm/profile_fields | read | organization | Get all custom profile fields. |
| POST | api/v1/realm/profile_fields | write | organization | Create a custom profile field. |
| PATCH | api/v1/realm/profile_fields | write | organization | Reorder custom profile fields. |
| PATCH | api/v1/realm/profile_fields/{id} | write | organization | Update a custom profile field. |
| DELETE | api/v1/realm/profile_fields/{id} | write | organization | Delete a custom profile field. |
| POST | api/v1/realm/test_welcome_bot_custom_message | write | organization | Test welcome bot custom message. |
| PATCH | api/v1/realm/user_settings_defaults | write | organization | Update realm-level defaults of user settings. |
| GET | api/v1/server_settings | read | organization | Get server settings. |
| GET | api/v1/reminders | read | reminders | Get reminders. |
| POST | api/v1/reminders | write | reminders | Create a message reminder. |
| DELETE | api/v1/reminders/{id} | write | reminders | Delete a reminder. |
| GET | api/v1/scheduled_messages | read | scheduled messages | Get scheduled messages. |
| POST | api/v1/scheduled_messages | write | scheduled messages | Create a scheduled message. |
| PATCH | api/v1/scheduled_messages/{id} | write | scheduled messages | Edit a scheduled message. |
| DELETE | api/v1/scheduled_messages/{id} | write | scheduled messages | Delete a scheduled message. |
| GET | api/v1/attachments | read | users | Get attachments. |
| DELETE | api/v1/attachments/{id} | write | users | Delete an attachment. |
| GET | api/v1/bots/{id}/api_key | write | users | Get a bot’s API key (a credential). |
| POST | api/v1/bots/{id}/api_key/regenerate | write | users | Regenerate a bot’s API key. |
| POST | api/v1/messages/{id}/typing | write | users | Set "typing" status for message editing. |
| PATCH | api/v1/settings | write | users | Update settings. |
| POST | api/v1/typing | write | users | Set "typing" status. |
| GET | api/v1/user_groups | read | users | Get user groups. |
| POST | api/v1/user_groups/create | write | users | Create a user group. |
| PATCH | api/v1/user_groups/{id} | write | users | Update a user group. |
| POST | api/v1/user_groups/{id}/deactivate | write | users | Deactivate a user group. |
| GET | api/v1/user_groups/{id}/members | read | users | Get user group members. |
| POST | api/v1/user_groups/{id}/members | write | users | Update user group members. |
| GET | api/v1/user_groups/{id}/members/{id} | read | users | Get user group membership status. |
| GET | api/v1/user_groups/{id}/subgroups | read | users | Get subgroups of a user group. |
| POST | api/v1/user_groups/{id}/subgroups | write | users | Update subgroups of a user group. |
| GET | api/v1/users | read | users | Get users. |
| POST | api/v1/users | write | users | Create a user. |
| GET | api/v1/users/me | read | users | Get own user. |
| DELETE | api/v1/users/me | write | users | Deactivate own user. |
| GET | api/v1/users/me/alert_words | read | users | Get all alert words. |
| POST | api/v1/users/me/alert_words | write | users | Add alert words. |
| DELETE | api/v1/users/me/alert_words | write | users | Remove alert words. |
| POST | api/v1/users/me/android_gcm_reg_id | write | users | Add an FCM registration token. |
| DELETE | api/v1/users/me/android_gcm_reg_id | write | users | Remove an FCM registration token. |
| POST | api/v1/users/me/api_key/regenerate | write | users | Regenerate your API key. |
| POST | api/v1/users/me/apns_device_token | write | users | Add an APNs device token. |
| DELETE | api/v1/users/me/apns_device_token | write | users | Remove an APNs device token. |
| POST | api/v1/users/me/avatar | write | users | Upload your profile picture. |
| DELETE | api/v1/users/me/avatar | write | users | Delete your profile picture. |
| POST | api/v1/users/me/muted_users/{id} | write | users | Mute a user. |
| DELETE | api/v1/users/me/muted_users/{id} | write | users | Unmute a user. |
| POST | api/v1/users/me/presence | write | users | Update your presence. |
| PATCH | api/v1/users/me/profile_data | write | users | Update your profile data. |
| DELETE | api/v1/users/me/profile_data | write | users | Remove your profile data. |
| POST | api/v1/users/me/status | write | users | Update your status. |
| GET | api/v1/users/{id} | read | users | Get a user by ID or email. |
| PATCH | api/v1/users/{id} | write | users | Update a user by ID or email. |
| DELETE | api/v1/users/{id} | write | users | Deactivate a user. |
| GET | api/v1/users/{id}/presence | read | users | Get a user’s presence. |
| POST | api/v1/users/{id}/reactivate | write | users | Reactivate a user. |
| GET | api/v1/users/{id}/status | read | users | Get a user’s status. |
| POST | api/v1/users/{id}/status | write | users | Update user status. |
