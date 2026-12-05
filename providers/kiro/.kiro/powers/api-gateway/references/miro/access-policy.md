# Miro access policy

An access policy limits which endpoints Miro connections may call through Maton. Miro doesn't offer a choice of OAuth scopes, so an access policy is the way to narrow a connection. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/miro#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Miro: its 74 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create miro --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/oauth-token"},
    {"method": "GET", "path": "v2-experimental/apps/{id}/metrics"},
    {"method": "GET", "path": "v2-experimental/apps/{id}/metrics-total"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/code_widgets"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/code_widgets/{id}"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/items"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/items/{id}"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/mindmap_nodes"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/mindmap_nodes/{id}"},
    {"method": "GET", "path": "v2-experimental/boards/{id}/shapes/{id}"},
    {"method": "GET", "path": "v2/audit/logs"},
    {"method": "GET", "path": "v2/boards"},
    {"method": "GET", "path": "v2/boards/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/app_cards/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/cards/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/connectors"},
    {"method": "GET", "path": "v2/boards/{id}/connectors/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/docs/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/documents/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/embeds/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/frames/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/groups"},
    {"method": "GET", "path": "v2/boards/{id}/groups/items"},
    {"method": "GET", "path": "v2/boards/{id}/groups/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/images/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/items"},
    {"method": "GET", "path": "v2/boards/{id}/items/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/items/{id}/tags"},
    {"method": "GET", "path": "v2/boards/{id}/members"},
    {"method": "GET", "path": "v2/boards/{id}/members/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/shapes/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/sticky_notes/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/tags"},
    {"method": "GET", "path": "v2/boards/{id}/tags/{id}"},
    {"method": "GET", "path": "v2/boards/{id}/texts/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/ai-interaction-logs"},
    {"method": "GET", "path": "v2/orgs/{id}/boards/export/jobs"},
    {"method": "GET", "path": "v2/orgs/{id}/boards/export/jobs/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/boards/export/jobs/{id}/results"},
    {"method": "GET", "path": "v2/orgs/{id}/boards/export/jobs/{id}/tasks"},
    {"method": "GET", "path": "v2/orgs/{id}/boards/{id}/groups"},
    {"method": "GET", "path": "v2/orgs/{id}/cases"},
    {"method": "GET", "path": "v2/orgs/{id}/cases/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/cases/{id}/export-jobs"},
    {"method": "GET", "path": "v2/orgs/{id}/cases/{id}/legal-holds"},
    {"method": "GET", "path": "v2/orgs/{id}/cases/{id}/legal-holds/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/cases/{id}/legal-holds/{id}/content-items"},
    {"method": "GET", "path": "v2/orgs/{id}/content-logs/items"},
    {"method": "GET", "path": "v2/orgs/{id}/data-classification-settings"},
    {"method": "GET", "path": "v2/orgs/{id}/default_teams_settings"},
    {"method": "GET", "path": "v2/orgs/{id}/groups"},
    {"method": "GET", "path": "v2/orgs/{id}/groups/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/groups/{id}/members"},
    {"method": "GET", "path": "v2/orgs/{id}/groups/{id}/members/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/groups/{id}/teams"},
    {"method": "GET", "path": "v2/orgs/{id}/groups/{id}/teams/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/members"},
    {"method": "GET", "path": "v2/orgs/{id}/members/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/projects/{id}/groups"},
    {"method": "GET", "path": "v2/orgs/{id}/teams"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/boards/{id}/data-classification"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/data-classification-settings"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/groups"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/groups/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/members"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/members/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/projects"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/projects/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/projects/{id}/members"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/projects/{id}/members/{id}"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/projects/{id}/settings"},
    {"method": "GET", "path": "v2/orgs/{id}/teams/{id}/settings"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/miro#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Miro endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/oauth-token | read | tokens | Get access token information. |
| POST | v1/oauth/revoke | write | tokens | Revoke token (v1). |
| GET | v2-experimental/apps/{id}/metrics | read | app metrics | Get app metrics. |
| GET | v2-experimental/apps/{id}/metrics-total | read | app metrics | Get total app metrics. |
| GET | v2-experimental/boards/{id}/code_widgets | read | code widget items | Get code widget items. |
| POST | v2-experimental/boards/{id}/code_widgets | write | code widget items | Create code widget item. |
| GET | v2-experimental/boards/{id}/code_widgets/{id} | read | code widget items | Get code widget item. |
| PATCH | v2-experimental/boards/{id}/code_widgets/{id} | write | code widget items | Update code widget item. |
| DELETE | v2-experimental/boards/{id}/code_widgets/{id} | write | code widget items | Delete code widget item. |
| PATCH | v2-experimental/boards/{id}/code_widgets/{id}/position | write | code widget items | Move code widget item. |
| GET | v2-experimental/boards/{id}/items | read | flowchart shapes | Get items on board. |
| GET | v2-experimental/boards/{id}/items/{id} | read | flowchart shapes | Get specific item on board. |
| DELETE | v2-experimental/boards/{id}/items/{id} | write | items | Delete item. |
| GET | v2-experimental/boards/{id}/mindmap_nodes | read | mind map nodes | Get mind map nodes. |
| POST | v2-experimental/boards/{id}/mindmap_nodes | write | mind map nodes | Create mind map node. |
| GET | v2-experimental/boards/{id}/mindmap_nodes/{id} | read | mind map nodes | Get specific mind map node. |
| DELETE | v2-experimental/boards/{id}/mindmap_nodes/{id} | write | mind map nodes | Delete mind map node. |
| POST | v2-experimental/boards/{id}/shapes | write | flowchart shapes | Create shape item. |
| GET | v2-experimental/boards/{id}/shapes/{id} | read | flowchart shapes | Get shape item. |
| PATCH | v2-experimental/boards/{id}/shapes/{id} | write | flowchart shapes | Update shape item. |
| DELETE | v2-experimental/boards/{id}/shapes/{id} | write | flowchart shapes | Delete shape item. |
| GET | v2/audit/logs | read | audit logs | Get audit logs. |
| GET | v2/boards | read | boards | Get boards. |
| POST | v2/boards | write | boards | Create board. |
| PUT | v2/boards | write | boards | Copy board. |
| GET | v2/boards/{id} | read | boards | Get specific board. |
| PATCH | v2/boards/{id} | write | boards | Update board. |
| DELETE | v2/boards/{id} | write | boards | Delete board. |
| POST | v2/boards/{id}/app_cards | write | app card items | Create app card item. |
| GET | v2/boards/{id}/app_cards/{id} | read | app card items | Get app card item. |
| PATCH | v2/boards/{id}/app_cards/{id} | write | app card items | Update app card item. |
| DELETE | v2/boards/{id}/app_cards/{id} | write | app card items | Delete app card item. |
| POST | v2/boards/{id}/cards | write | card items | Create card item. |
| GET | v2/boards/{id}/cards/{id} | read | card items | Get card item. |
| PATCH | v2/boards/{id}/cards/{id} | write | card items | Update card item. |
| DELETE | v2/boards/{id}/cards/{id} | write | card items | Delete card item. |
| GET | v2/boards/{id}/connectors | read | connectors | Get connectors. |
| POST | v2/boards/{id}/connectors | write | connectors | Create connector. |
| GET | v2/boards/{id}/connectors/{id} | read | connectors | Get specific connector. |
| PATCH | v2/boards/{id}/connectors/{id} | write | connectors | Update connector. |
| DELETE | v2/boards/{id}/connectors/{id} | write | connectors | Delete connector. |
| POST | v2/boards/{id}/docs | write | doc formats | Create doc format item. |
| GET | v2/boards/{id}/docs/{id} | read | doc formats | Get doc format item. |
| DELETE | v2/boards/{id}/docs/{id} | write | doc formats | Delete doc format item. |
| POST | v2/boards/{id}/documents | write | document items | Create document item using URL. |
| GET | v2/boards/{id}/documents/{id} | read | document items | Get document item. |
| PATCH | v2/boards/{id}/documents/{id} | write | document items | Update document item using URL. |
| DELETE | v2/boards/{id}/documents/{id} | write | document items | Delete document item. |
| POST | v2/boards/{id}/embeds | write | embed items | Create embed item. |
| GET | v2/boards/{id}/embeds/{id} | read | embed items | Get embed item. |
| PATCH | v2/boards/{id}/embeds/{id} | write | embed items | Update embed item. |
| DELETE | v2/boards/{id}/embeds/{id} | write | embed items | Delete embed item. |
| POST | v2/boards/{id}/frames | write | frames | Create frame. |
| GET | v2/boards/{id}/frames/{id} | read | frames | Get frame. |
| PATCH | v2/boards/{id}/frames/{id} | write | frames | Update frame. |
| DELETE | v2/boards/{id}/frames/{id} | write | frames | Delete frame. |
| GET | v2/boards/{id}/groups | read | groups | Get all groups on a board. |
| POST | v2/boards/{id}/groups | write | groups | Create group. |
| GET | v2/boards/{id}/groups/items | read | groups | Get items of a group by ID. |
| GET | v2/boards/{id}/groups/{id} | read | groups | Get a group by its ID. |
| PUT | v2/boards/{id}/groups/{id} | write | groups | Updates a group with new items. |
| DELETE | v2/boards/{id}/groups/{id} | write | groups | Ungroup items. |
| DELETE | v2/boards/{id}/groups/{id}? | write | groups | Deletes the group. |
| POST | v2/boards/{id}/images | write | image items | Create image item using URL. |
| GET | v2/boards/{id}/images/{id} | read | image items | Get image item. |
| PATCH | v2/boards/{id}/images/{id} | write | image items | Update image item using URL. |
| DELETE | v2/boards/{id}/images/{id} | write | image items | Delete image item. |
| GET | v2/boards/{id}/items | read | items | Get items on board. |
| POST | v2/boards/{id}/items/bulk | write | bulk operations | Create items in bulk. |
| GET | v2/boards/{id}/items/{id} | read | items | Get specific item on board. |
| POST | v2/boards/{id}/items/{id} | write | tags | Attach tag to item. |
| PATCH | v2/boards/{id}/items/{id} | write | items | Update item position or parent. |
| DELETE | v2/boards/{id}/items/{id} | write | items | Delete item. |
| GET | v2/boards/{id}/items/{id}/tags | read | tags | Get tags from item. |
| GET | v2/boards/{id}/members | read | board members | Get all board members. |
| POST | v2/boards/{id}/members | write | board members | Share board. |
| GET | v2/boards/{id}/members/{id} | read | board members | Get specific board member. |
| PATCH | v2/boards/{id}/members/{id} | write | board members | Update board member. |
| DELETE | v2/boards/{id}/members/{id} | write | board members | Remove board member. |
| POST | v2/boards/{id}/shapes | write | shape items | Create shape item. |
| GET | v2/boards/{id}/shapes/{id} | read | shape items | Get shape item. |
| PATCH | v2/boards/{id}/shapes/{id} | write | shape items | Update shape item. |
| DELETE | v2/boards/{id}/shapes/{id} | write | shape items | Delete shape item. |
| POST | v2/boards/{id}/sticky_notes | write | sticky note items | Create sticky note item. |
| GET | v2/boards/{id}/sticky_notes/{id} | read | sticky note items | Get sticky note item. |
| PATCH | v2/boards/{id}/sticky_notes/{id} | write | sticky note items | Update sticky note item. |
| DELETE | v2/boards/{id}/sticky_notes/{id} | write | sticky note items | Delete sticky note item. |
| GET | v2/boards/{id}/tags | read | tags | Get tags from board. |
| POST | v2/boards/{id}/tags | write | tags | Create tag. |
| GET | v2/boards/{id}/tags/{id} | read | tags | Get tag. |
| PATCH | v2/boards/{id}/tags/{id} | write | tags | Update tag. |
| DELETE | v2/boards/{id}/tags/{id} | write | tags | Delete tag. |
| POST | v2/boards/{id}/texts | write | text items | Create text item. |
| GET | v2/boards/{id}/texts/{id} | read | text items | Get text item. |
| PATCH | v2/boards/{id}/texts/{id} | write | text items | Update text item. |
| DELETE | v2/boards/{id}/texts/{id} | write | text items | Delete text item. |
| POST | v2/oauth/revoke | write | oauth | Revoke token (v2). |
| GET | v2/orgs/{id} | read | organizations | Get organization info. |
| GET | v2/orgs/{id}/ai-interaction-logs | read | ai interaction logs | Get AI interaction logs (Beta). |
| GET | v2/orgs/{id}/boards/export/jobs | read | board export | Get board export jobs list. |
| POST | v2/orgs/{id}/boards/export/jobs | write | board export | Create board export job. |
| GET | v2/orgs/{id}/boards/export/jobs/{id} | read | board export | Get board export job status. |
| GET | v2/orgs/{id}/boards/export/jobs/{id}/results | read | board export | Get results for board export job. |
| PUT | v2/orgs/{id}/boards/export/jobs/{id}/status | write | board export | Update board export job status. |
| GET | v2/orgs/{id}/boards/export/jobs/{id}/tasks | read | board export | Get board export job tasks list. |
| POST | v2/orgs/{id}/boards/export/jobs/{id}/tasks/{id}/export-link | write | board export | Create task export link. |
| GET | v2/orgs/{id}/boards/{id}/groups | read | share boards with groups | Get board user group assignments. |
| POST | v2/orgs/{id}/boards/{id}/groups | write | share boards with groups | Create board user group assignments. |
| DELETE | v2/orgs/{id}/boards/{id}/groups/{id} | write | share boards with groups | Delete board user group assignment. |
| GET | v2/orgs/{id}/cases | read | legal holds | Get all cases. |
| POST | v2/orgs/{id}/cases | write | legal holds | Create case. |
| GET | v2/orgs/{id}/cases/{id} | read | legal holds | Get case. |
| PUT | v2/orgs/{id}/cases/{id} | write | legal holds | Edit case. |
| DELETE | v2/orgs/{id}/cases/{id} | write | legal holds | Close case. |
| GET | v2/orgs/{id}/cases/{id}/export-jobs | read | legal holds | Get board export jobs of a case. |
| GET | v2/orgs/{id}/cases/{id}/legal-holds | read | legal holds | Get all legal holds within a case. |
| POST | v2/orgs/{id}/cases/{id}/legal-holds | write | legal holds | Create legal hold. |
| GET | v2/orgs/{id}/cases/{id}/legal-holds/{id} | read | legal holds | Get legal hold information. |
| PUT | v2/orgs/{id}/cases/{id}/legal-holds/{id} | write | legal holds | Edit legal hold. |
| DELETE | v2/orgs/{id}/cases/{id}/legal-holds/{id} | write | legal holds | Close legal hold. |
| GET | v2/orgs/{id}/cases/{id}/legal-holds/{id}/content-items | read | legal holds | Get content items under legal hold. |
| GET | v2/orgs/{id}/content-logs/items | read | board content logs | Retrieve content change logs of board items. |
| GET | v2/orgs/{id}/data-classification-settings | read | board classification: organization level | Get organization settings. |
| GET | v2/orgs/{id}/default_teams_settings | read | team settings | Get default team settings. |
| GET | v2/orgs/{id}/groups | read | user groups | List of user groups. |
| POST | v2/orgs/{id}/groups | write | user groups | Create user group. |
| GET | v2/orgs/{id}/groups/{id} | read | user groups | Get user group. |
| PATCH | v2/orgs/{id}/groups/{id} | write | user groups | Update user group. |
| DELETE | v2/orgs/{id}/groups/{id} | write | user groups | Delete user group. |
| GET | v2/orgs/{id}/groups/{id}/members | read | user group members | List of user group members. |
| POST | v2/orgs/{id}/groups/{id}/members | write | user group members | Create user group member. |
| PATCH | v2/orgs/{id}/groups/{id}/members | write | user group members | Bulk edit of membership in user group. |
| GET | v2/orgs/{id}/groups/{id}/members/{id} | read | user group members | Get user group member. |
| DELETE | v2/orgs/{id}/groups/{id}/members/{id} | write | user group members | Delete user group member. |
| GET | v2/orgs/{id}/groups/{id}/teams | read | user group to teams | Get teams of a user group. |
| GET | v2/orgs/{id}/groups/{id}/teams/{id} | read | user group to teams | Get user group team. |
| GET | v2/orgs/{id}/members | read | organization members | Get organization members. |
| GET | v2/orgs/{id}/members/{id} | read | organization members | Get organization member. |
| GET | v2/orgs/{id}/projects/{id}/groups | read | share projects with groups | Get project user group assignments. |
| POST | v2/orgs/{id}/projects/{id}/groups | write | share projects with groups | Create project user group assignments. |
| DELETE | v2/orgs/{id}/projects/{id}/groups/{id} | write | share projects with groups | Delete project user group assignment. |
| GET | v2/orgs/{id}/teams | read | teams | List teams. |
| POST | v2/orgs/{id}/teams | write | teams | Create team. |
| GET | v2/orgs/{id}/teams/{id} | read | teams | Get team. |
| PATCH | v2/orgs/{id}/teams/{id} | write | teams | Update team. |
| DELETE | v2/orgs/{id}/teams/{id} | write | teams | Delete team. |
| GET | v2/orgs/{id}/teams/{id}/boards/{id}/data-classification | read | board classification: board level | Get board classification. |
| POST | v2/orgs/{id}/teams/{id}/boards/{id}/data-classification | write | board classification: board level | Update board classification. |
| PATCH | v2/orgs/{id}/teams/{id}/data-classification | write | board classification: team level | Bulk update boards classification. |
| GET | v2/orgs/{id}/teams/{id}/data-classification-settings | read | board classification: team level | Get team settings. |
| PATCH | v2/orgs/{id}/teams/{id}/data-classification-settings | write | board classification: team level | Update team settings. |
| GET | v2/orgs/{id}/teams/{id}/groups | read | team user groups | List of user group to team connections. |
| POST | v2/orgs/{id}/teams/{id}/groups | write | team user groups | Create user group to team connection. |
| GET | v2/orgs/{id}/teams/{id}/groups/{id} | read | team user groups | Get user group of a team. |
| DELETE | v2/orgs/{id}/teams/{id}/groups/{id} | write | team user groups | Delete user group to team connection. |
| GET | v2/orgs/{id}/teams/{id}/members | read | team members | List team members. |
| POST | v2/orgs/{id}/teams/{id}/members | write | team members | Invite team members. |
| GET | v2/orgs/{id}/teams/{id}/members/{id} | read | team members | Get team member. |
| PATCH | v2/orgs/{id}/teams/{id}/members/{id} | write | team members | Update team member. |
| DELETE | v2/orgs/{id}/teams/{id}/members/{id} | write | team members | Delete team member from team. |
| GET | v2/orgs/{id}/teams/{id}/projects | read | projects | List of projects. |
| POST | v2/orgs/{id}/teams/{id}/projects | write | projects | Create project. |
| GET | v2/orgs/{id}/teams/{id}/projects/{id} | read | projects | Get project. |
| PATCH | v2/orgs/{id}/teams/{id}/projects/{id} | write | projects | Update project. |
| DELETE | v2/orgs/{id}/teams/{id}/projects/{id} | write | projects | Delete project. |
| GET | v2/orgs/{id}/teams/{id}/projects/{id}/members | read | project members | List of project members. |
| POST | v2/orgs/{id}/teams/{id}/projects/{id}/members | write | project members | Add member in a project. |
| GET | v2/orgs/{id}/teams/{id}/projects/{id}/members/{id} | read | project members | Get project member. |
| PATCH | v2/orgs/{id}/teams/{id}/projects/{id}/members/{id} | write | project members | Update project member. |
| DELETE | v2/orgs/{id}/teams/{id}/projects/{id}/members/{id} | write | project members | Remove project member. |
| GET | v2/orgs/{id}/teams/{id}/projects/{id}/settings | read | project settings | Get project settings. |
| PATCH | v2/orgs/{id}/teams/{id}/projects/{id}/settings | write | project settings | Update project settings. |
| GET | v2/orgs/{id}/teams/{id}/settings | read | team settings | Get team settings. |
| PATCH | v2/orgs/{id}/teams/{id}/settings | write | team settings | Update team settings. |
| POST | v2/sessions/reset_all | write | reset all sessions of a user | Reset all sessions of a user. |
