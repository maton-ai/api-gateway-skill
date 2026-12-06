# NocoDB access policy

An access policy limits which endpoints NocoDB connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/nocodb#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for NocoDB: its 32 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create nocodb --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/auth/user/me"},
    {"method": "GET", "path": "api/v2/tables/{id}/links/{id}/records/{id}"},
    {"method": "GET", "path": "api/v2/tables/{id}/records"},
    {"method": "GET", "path": "api/v2/tables/{id}/records/count"},
    {"method": "GET", "path": "api/v2/tables/{id}/records/{id}"},
    {"method": "GET", "path": "api/v3/data/{id}/{id}/count"},
    {"method": "GET", "path": "api/v3/data/{id}/{id}/links/{id}/{id}"},
    {"method": "GET", "path": "api/v3/data/{id}/{id}/records"},
    {"method": "GET", "path": "api/v3/data/{id}/{id}/records/{id}"},
    {"method": "GET", "path": "api/v3/docs/{id}"},
    {"method": "GET", "path": "api/v3/docs/{id}/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards/{id}/data"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards/{id}/widgets"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id}/data"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/fields/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/permissions"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/tables"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/tables/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/tables/{id}/records/{id}/comments"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/tables/{id}/views"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/views/{id}"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/views/{id}/filters"},
    {"method": "GET", "path": "api/v3/meta/bases/{id}/views/{id}/sorts"},
    {"method": "GET", "path": "api/v3/meta/workspaces"},
    {"method": "GET", "path": "api/v3/meta/workspaces/{id}"},
    {"method": "GET", "path": "api/v3/meta/workspaces/{id}/bases"},
    {"method": "GET", "path": "api/v3/meta/workspaces/{id}/teams"},
    {"method": "GET", "path": "api/v3/meta/workspaces/{id}/teams/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/nocodb#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The NocoDB endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v1/auth/user/me | read | user | Get the token's user. |
| GET | api/v2/tables/{id}/links/{id}/records/{id} | read | table records | List linked records (v2). |
| POST | api/v2/tables/{id}/links/{id}/records/{id} | write | table records | Link records (v2). |
| DELETE | api/v2/tables/{id}/links/{id}/records/{id} | write | table records | Unlink records (v2). |
| GET | api/v2/tables/{id}/records | read | table records | List table records (v2). |
| POST | api/v2/tables/{id}/records | write | table records | Create table records (v2). |
| PATCH | api/v2/tables/{id}/records | write | table records | Update table records (v2). |
| DELETE | api/v2/tables/{id}/records | write | table records | Delete table records (v2). |
| GET | api/v2/tables/{id}/records/count | read | table records | Count table records (v2). |
| GET | api/v2/tables/{id}/records/{id} | read | table records | Read table record (v2). |
| POST | api/v3/data/{id}/{id}/actions/{id} | write | table records | Trigger button action. |
| GET | api/v3/data/{id}/{id}/count | read | table records | Count table records. |
| GET | api/v3/data/{id}/{id}/links/{id}/{id} | read | linked records | List linked records. |
| POST | api/v3/data/{id}/{id}/links/{id}/{id} | write | linked records | Link records. |
| DELETE | api/v3/data/{id}/{id}/links/{id}/{id} | write | linked records | Unlink records. |
| GET | api/v3/data/{id}/{id}/records | read | table records | List table records. |
| POST | api/v3/data/{id}/{id}/records | write | table records | Create table records. |
| PATCH | api/v3/data/{id}/{id}/records | write | table records | Update table records. |
| DELETE | api/v3/data/{id}/{id}/records | write | table records | Delete table records. |
| POST | api/v3/data/{id}/{id}/records/upsert | write | table records | Upsert table records. |
| GET | api/v3/data/{id}/{id}/records/{id} | read | table records | Read table record. |
| POST | api/v3/data/{id}/{id}/records/{id}/fields/{id}/upload | write | table records | Upload attachment to cell. |
| GET | api/v3/docs/{id} | read | documents | List documents. |
| POST | api/v3/docs/{id} | write | documents | Create document. |
| GET | api/v3/docs/{id}/{id} | read | documents | Get document. |
| PATCH | api/v3/docs/{id}/{id} | write | documents | Update document. |
| DELETE | api/v3/docs/{id}/{id} | write | documents | Delete document. |
| PATCH | api/v3/docs/{id}/{id}/reorder | write | documents | Reorder or move document. |
| GET | api/v3/meta/bases/{id} | read | bases | Get base meta. |
| PATCH | api/v3/meta/bases/{id} | write | bases | Update base. |
| DELETE | api/v3/meta/bases/{id} | write | bases | Delete base. |
| PATCH | api/v3/meta/bases/{id}/comments/{id} | write | comments | Update comment. |
| DELETE | api/v3/meta/bases/{id}/comments/{id} | write | comments | Delete comment. |
| POST | api/v3/meta/bases/{id}/comments/{id}/resolve | write | comments | Resolve comment. |
| GET | api/v3/meta/bases/{id}/dashboards | read | dashboards | List dashboards. |
| POST | api/v3/meta/bases/{id}/dashboards | write | dashboards | Create dashboard. |
| GET | api/v3/meta/bases/{id}/dashboards/{id} | read | dashboards | Get dashboard. |
| PATCH | api/v3/meta/bases/{id}/dashboards/{id} | write | dashboards | Update dashboard. |
| DELETE | api/v3/meta/bases/{id}/dashboards/{id} | write | dashboards | Delete dashboard. |
| GET | api/v3/meta/bases/{id}/dashboards/{id}/data | read | dashboards | Get dashboard data. |
| GET | api/v3/meta/bases/{id}/dashboards/{id}/widgets | read | dashboards | List widgets. |
| POST | api/v3/meta/bases/{id}/dashboards/{id}/widgets | write | dashboards | Create widget. |
| GET | api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id} | read | dashboards | Get widget. |
| PATCH | api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id} | write | dashboards | Update widget. |
| DELETE | api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id} | write | dashboards | Delete widget. |
| GET | api/v3/meta/bases/{id}/dashboards/{id}/widgets/{id}/data | read | dashboards | Get widget data. |
| GET | api/v3/meta/bases/{id}/fields/{id} | read | fields | Get field. |
| PATCH | api/v3/meta/bases/{id}/fields/{id} | write | fields | Update field. |
| DELETE | api/v3/meta/bases/{id}/fields/{id} | write | fields | Delete field. |
| POST | api/v3/meta/bases/{id}/fields/{id}/options | write | fields | Add field options. |
| DELETE | api/v3/meta/bases/{id}/fields/{id}/options | write | fields | Remove field options. |
| GET | api/v3/meta/bases/{id}/hooks/{id} | write | hooks | Get hook. Kept out of read: the response can carry credentials. |
| PATCH | api/v3/meta/bases/{id}/hooks/{id} | write | hooks | Update hook. |
| DELETE | api/v3/meta/bases/{id}/hooks/{id} | write | hooks | Delete hook. |
| POST | api/v3/meta/bases/{id}/members | write | base members | Invite base members. |
| PATCH | api/v3/meta/bases/{id}/members | write | base members | Update base members. |
| DELETE | api/v3/meta/bases/{id}/members | write | base members | Delete base members. |
| GET | api/v3/meta/bases/{id}/permissions | read | permissions | List permissions. |
| PUT | api/v3/meta/bases/{id}/permissions | write | permissions | Set permission. |
| DELETE | api/v3/meta/bases/{id}/permissions/{id} | write | permissions | Delete permission. |
| GET | api/v3/meta/bases/{id}/scripts | write | scripts | List scripts. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/bases/{id}/scripts | write | scripts | Create script. |
| GET | api/v3/meta/bases/{id}/scripts/{id} | write | scripts | Get script info. Kept out of read: the response can carry credentials. |
| PATCH | api/v3/meta/bases/{id}/scripts/{id} | write | scripts | Update script. |
| DELETE | api/v3/meta/bases/{id}/scripts/{id} | write | scripts | Delete script. |
| GET | api/v3/meta/bases/{id}/tables | read | tables | List tables. |
| POST | api/v3/meta/bases/{id}/tables | write | tables | Create table. |
| GET | api/v3/meta/bases/{id}/tables/{id} | read | tables | Get table schema. |
| PATCH | api/v3/meta/bases/{id}/tables/{id} | write | tables | Update table. |
| DELETE | api/v3/meta/bases/{id}/tables/{id} | write | tables | Delete table. |
| POST | api/v3/meta/bases/{id}/tables/{id}/fields | write | fields | Create field. |
| GET | api/v3/meta/bases/{id}/tables/{id}/hooks | write | hooks | List hooks. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/bases/{id}/tables/{id}/hooks | write | hooks | Create hook. |
| GET | api/v3/meta/bases/{id}/tables/{id}/records/{id}/comments | read | comments | List comments. |
| POST | api/v3/meta/bases/{id}/tables/{id}/records/{id}/comments | write | comments | Create comment. |
| GET | api/v3/meta/bases/{id}/tables/{id}/views | read | views | List views. |
| POST | api/v3/meta/bases/{id}/tables/{id}/views | write | views | Create view. |
| GET | api/v3/meta/bases/{id}/views/{id} | read | views | Get view schema. |
| PATCH | api/v3/meta/bases/{id}/views/{id} | write | views | Update view. |
| DELETE | api/v3/meta/bases/{id}/views/{id} | write | views | Delete view. |
| GET | api/v3/meta/bases/{id}/views/{id}/filters | read | view filters | List view filters. |
| POST | api/v3/meta/bases/{id}/views/{id}/filters | write | view filters | Create filter. |
| PUT | api/v3/meta/bases/{id}/views/{id}/filters | write | view filters | Replace filter. |
| PATCH | api/v3/meta/bases/{id}/views/{id}/filters | write | view filters | Update filter. |
| DELETE | api/v3/meta/bases/{id}/views/{id}/filters | write | view filters | Delete filter. |
| GET | api/v3/meta/bases/{id}/views/{id}/sorts | read | view sorts | List view sorts. |
| POST | api/v3/meta/bases/{id}/views/{id}/sorts | write | view sorts | Add sort. |
| PATCH | api/v3/meta/bases/{id}/views/{id}/sorts | write | view sorts | Update sort. |
| DELETE | api/v3/meta/bases/{id}/views/{id}/sorts | write | view sorts | Delete sort. |
| GET | api/v3/meta/bases/{id}/workflows | write | workflows | List workflows. Kept out of read: the response can carry credentials. |
| GET | api/v3/meta/bases/{id}/workflows/{id} | write | workflows | Get workflow. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/bases/{id}/workflows/{id}/execute | write | workflows | Execute workflow. |
| GET | api/v3/meta/bases/{id}/workflows/{id}/executions | write | workflows | List workflow executions. Kept out of read: the response can carry credentials. |
| GET | api/v3/meta/bases/{id}/workflows/{id}/executions/{id} | write | workflows | Get workflow execution. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/feedback | write | feedback | Submit feedback. |
| GET | api/v3/meta/orgs/{id}/environments | write | environments | List organization environments. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/orgs/{id}/environments | write | environments | Create organization environment. |
| PATCH | api/v3/meta/orgs/{id}/environments/{id} | write | environments | Update organization environment. |
| DELETE | api/v3/meta/orgs/{id}/environments/{id} | write | environments | Delete organization environment. |
| GET | api/v3/meta/tokens | write | api tokens | List API tokens. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/tokens | write | api tokens | Create API token. |
| PATCH | api/v3/meta/tokens/{id} | write | api tokens | Update API token. |
| DELETE | api/v3/meta/tokens/{id} | write | api tokens | Delete API token. |
| GET | api/v3/meta/workspaces | read | workspaces | List workspaces. |
| POST | api/v3/meta/workspaces | write | workspaces | Create workspace. |
| GET | api/v3/meta/workspaces/{id} | read | workspaces | Get workspace. |
| PATCH | api/v3/meta/workspaces/{id} | write | workspaces | Update workspace. |
| DELETE | api/v3/meta/workspaces/{id} | write | workspaces | Delete workspace. |
| GET | api/v3/meta/workspaces/{id}/bases | read | bases | List bases. |
| POST | api/v3/meta/workspaces/{id}/bases | write | bases | Create base. |
| GET | api/v3/meta/workspaces/{id}/environments | write | environments | List environments. Kept out of read: the response can carry credentials. |
| POST | api/v3/meta/workspaces/{id}/environments | write | environments | Create environment. |
| PATCH | api/v3/meta/workspaces/{id}/environments/{id} | write | environments | Update environment. |
| DELETE | api/v3/meta/workspaces/{id}/environments/{id} | write | environments | Delete environment. |
| POST | api/v3/meta/workspaces/{id}/members | write | workspace members | Add workspace members. |
| PATCH | api/v3/meta/workspaces/{id}/members | write | workspace members | Update workspace members. |
| DELETE | api/v3/meta/workspaces/{id}/members | write | workspace members | Delete workspace members. |
| GET | api/v3/meta/workspaces/{id}/teams | read | teams | List teams. |
| POST | api/v3/meta/workspaces/{id}/teams | write | teams | Create team. |
| GET | api/v3/meta/workspaces/{id}/teams/{id} | read | teams | Get team. |
| PATCH | api/v3/meta/workspaces/{id}/teams/{id} | write | teams | Update team. |
| DELETE | api/v3/meta/workspaces/{id}/teams/{id} | write | teams | Delete team. |
| POST | api/v3/meta/workspaces/{id}/teams/{id}/members | write | teams | Add members to team. |
| PATCH | api/v3/meta/workspaces/{id}/teams/{id}/members | write | teams | Update member role. |
| DELETE | api/v3/meta/workspaces/{id}/teams/{id}/members | write | teams | Remove member from team. |
