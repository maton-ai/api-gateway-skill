# Gamma access policy

An access policy limits which endpoints Gamma connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/gamma#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Gamma: its 17 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create gamma --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1.0/agent/edits/{id}"},
    {"method": "GET", "path": "v1.0/agent/generations/{id}"},
    {"method": "GET", "path": "v1.0/gammas/{id}/analytics"},
    {"method": "GET", "path": "v1.0/gammas/{id}/analytics/cards"},
    {"method": "GET", "path": "v1.0/gammas/{id}/analytics/viewers"},
    {"method": "GET", "path": "v1.0/gammas/{id}/analytics/viewers/{id}"},
    {"method": "GET", "path": "v1.0/generations/{id}"},
    {"method": "GET", "path": "v1.0/images/{id}"},
    {"method": "GET", "path": "v1.0/exports/{id}"},
    {"method": "GET", "path": "v1.0/gammas"},
    {"method": "GET", "path": "v1.0/gammas/search"},
    {"method": "GET", "path": "v1.0/gammas/{id}"},
    {"method": "GET", "path": "v1.0/gammas/{id}/comments"},
    {"method": "GET", "path": "v1.0/templates/search"},
    {"method": "GET", "path": "v1.0/folders"},
    {"method": "GET", "path": "v1.0/me"},
    {"method": "GET", "path": "v1.0/themes"}
  ],
  "deny": []
}
```

## Endpoints

The Gamma endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1.0/agent/edits/{id} | read | agent | Get an agent edit’s status. |
| POST | v1.0/agent/gammas/{id}/edits | write | agent | Edit a gamma with the agent. Spends credits. |
| POST | v1.0/agent/generations | write | agent | Create an agent generation. Spends credits. |
| GET | v1.0/agent/generations/{id} | read | agent | Get an agent generation’s status. |
| POST | v1.0/uploads | write | agent | Create an upload for an agent generation. |
| GET | v1.0/gammas/{id}/analytics | read | analytics | Get a gamma’s analytics. |
| GET | v1.0/gammas/{id}/analytics/cards | read | analytics | Get a gamma’s per-card analytics. |
| GET | v1.0/gammas/{id}/analytics/viewers | read | analytics | Get a gamma’s viewer analytics. |
| GET | v1.0/gammas/{id}/analytics/viewers/{id} | read | analytics | Get one viewer’s analytics. |
| POST | v1.0/generations | write | generations | Create a generation. Spends credits. |
| POST | v1.0/generations/from-template | write | generations | Create a generation from a template. Spends credits. |
| GET | v1.0/generations/{id} | read | generations | Get a generation’s status. |
| POST | v1.0/images | write | images | Create an image generation. Spends credits. |
| POST | v1.0/images/media/{id}/archive | write | images | Archive a saved image. |
| GET | v1.0/images/{id} | read | images | Get an image generation’s status. |
| GET | v1.0/exports/{id} | read | management | Get an export’s status and download link. |
| GET | v1.0/gammas | read | management | List gammas. |
| GET | v1.0/gammas/search | read | management | Search gammas. |
| DELETE | v1.0/gammas/{id} | write | management | Delete a gamma. |
| GET | v1.0/gammas/{id} | read | management | Get a gamma. |
| POST | v1.0/gammas/{id}/archive | write | management | Archive a gamma. |
| GET | v1.0/gammas/{id}/comments | read | management | Get a gamma’s comments. |
| POST | v1.0/gammas/{id}/duplicate | write | management | Duplicate a gamma. |
| POST | v1.0/gammas/{id}/export | write | management | Export a gamma. |
| POST | v1.0/gammas/{id}/folder | write | management | Move a gamma to a folder. |
| POST | v1.0/gammas/{id}/rename | write | management | Rename a gamma. |
| POST | v1.0/gammas/{id}/unarchive | write | management | Unarchive a gamma. |
| GET | v1.0/templates/search | read | management | Search templates. |
| POST | v1.0/feedback | write | workspace | Submit feedback. |
| GET | v1.0/folders | read | workspace | List folders. |
| GET | v1.0/me | read | workspace | Get the user, workspace, plan limits, and remaining credits. |
| GET | v1.0/themes | read | workspace | List themes. |
