# Missive access policy

An access policy limits which endpoints Missive connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/missive#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Missive: its 22 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create missive --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/analytics/reports/{id}"},
    {"method": "POST", "path": "v1/analytics/reports"},
    {"method": "GET", "path": "v1/contact_books"},
    {"method": "GET", "path": "v1/contact_groups"},
    {"method": "GET", "path": "v1/contacts"},
    {"method": "GET", "path": "v1/contacts/{id}"},
    {"method": "GET", "path": "v1/conversations"},
    {"method": "GET", "path": "v1/conversations/{id}"},
    {"method": "GET", "path": "v1/conversations/{id}/comments"},
    {"method": "GET", "path": "v1/conversations/{id}/drafts"},
    {"method": "GET", "path": "v1/conversations/{id}/messages"},
    {"method": "GET", "path": "v1/conversations/{id}/posts"},
    {"method": "GET", "path": "v1/messages"},
    {"method": "GET", "path": "v1/messages/{id}"},
    {"method": "GET", "path": "v1/organizations"},
    {"method": "GET", "path": "v1/responses"},
    {"method": "GET", "path": "v1/responses/{id}"},
    {"method": "GET", "path": "v1/shared_labels"},
    {"method": "GET", "path": "v1/tasks"},
    {"method": "GET", "path": "v1/tasks/{id}"},
    {"method": "GET", "path": "v1/teams"},
    {"method": "GET", "path": "v1/users"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/missive#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Missive endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/analytics/reports/{id} | read | analytics | Get an analytics report once it is ready. |
| POST | v1/analytics/reports | read | analytics | Request an analytics report for a time range; returns a report ID to fetch. |
| GET | v1/contact_books | read | contact books | List contact books. |
| GET | v1/contact_groups | read | contact groups | List the groups or organizations of a contact book. |
| GET | v1/contacts | read | contacts | List or search the contacts of a contact book. |
| POST | v1/contacts | write | contacts | Create contacts. |
| GET | v1/contacts/{id} | read | contacts | Get a contact. |
| PATCH | v1/contacts/{id} | write | contacts | Update one or more contacts (comma-separated IDs). |
| GET | v1/conversations | read | conversations | List conversations in a mailbox, team inbox, or shared label. |
| GET | v1/conversations/{id} | read | conversations | Get one or more conversations (comma-separated IDs). |
| PATCH | v1/conversations/{id} | write | conversations | Update conversations: close, reopen, assign, label, or move them. |
| GET | v1/conversations/{id}/comments | read | conversations | List a conversation's comments. |
| GET | v1/conversations/{id}/drafts | read | conversations | List a conversation's drafts. |
| POST | v1/conversations/{id}/merge | write | conversations | Merge a conversation into another one. |
| GET | v1/conversations/{id}/messages | read | conversations | List a conversation's messages. |
| GET | v1/conversations/{id}/posts | read | conversations | List a conversation's posts. |
| POST | v1/drafts | write | drafts | Create a draft, or send it at once with send: true (email, SMS, WhatsApp and other channels). |
| DELETE | v1/drafts/{id} | write | drafts | Delete a draft. |
| POST | v1/hooks | write | hooks | Create a webhook that posts conversation events to a URL. |
| DELETE | v1/hooks/{id} | write | hooks | Delete a webhook. |
| GET | v1/messages | read | messages | Find messages by their email Message-ID. |
| POST | v1/messages | write | messages | Create an incoming message in a custom channel. |
| GET | v1/messages/{id} | read | messages | Get one or more messages (comma-separated IDs), with their bodies. |
| GET | v1/organizations | read | organizations | List the organizations the user belongs to. |
| POST | v1/posts | write | posts | Create a post in a conversation, or start a conversation with one. |
| DELETE | v1/posts/{id} | write | posts | Delete a post. |
| GET | v1/responses | read | responses | List canned responses. |
| POST | v1/responses | write | responses | Create canned responses. |
| GET | v1/responses/{id} | read | responses | Get a canned response. |
| PATCH | v1/responses/{id} | write | responses | Update canned responses (comma-separated IDs). |
| DELETE | v1/responses/{id} | write | responses | Delete canned responses (comma-separated IDs). |
| GET | v1/shared_labels | read | shared labels | List shared labels. |
| POST | v1/shared_labels | write | shared labels | Create shared labels. |
| PATCH | v1/shared_labels/{id} | write | shared labels | Update shared labels (comma-separated IDs). |
| GET | v1/tasks | read | tasks | List tasks. |
| POST | v1/tasks | write | tasks | Create a task. |
| GET | v1/tasks/{id} | read | tasks | Get a task. |
| PATCH | v1/tasks/{id} | write | tasks | Update a task. |
| GET | v1/teams | read | teams | List teams. |
| POST | v1/teams | write | teams | Create teams. |
| PATCH | v1/teams/{id} | write | teams | Update teams (comma-separated IDs). |
| GET | v1/users | read | users | List the users of the organizations the token's user belongs to. |
