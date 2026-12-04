# Railway

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `railway`
**Upstream base URL:** `backboard.railway.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `backboard.railway.com/graphql/v2`
- Gateway: `api.maton.ai/railway/graphql/v2`

`maton connection create railway` connects with OAuth (Login with Railway). On Railway's consent screen the user picks which workspaces and projects to share, and the scopes set the role on them: `workspace:viewer` and `project:viewer` are read-only, `:member` can deploy and edit, and `:admin` (the default) can also manage members and settings. A viewer connection reads projects, but `variables` and every mutation return `Not Authorized`. `notifications` and `ssh_keys` are optional extras. Railway sign-ins expire after an hour, and Maton renews them. The connection's metadata holds the user's `user_id`, `name`, and `email`, and `granted_scopes`.

**Important:** Railway uses a GraphQL API. Every operation is a `POST` to `graphql/v2` with a JSON body holding `query` (and optionally `variables`). Errors come back with HTTP `200` and an `errors` array, so check `errors` on every response, not just the status code. A permission failure reads `"message": "Not Authorized"` (with `extensions.code` `INTERNAL_SERVER_ERROR`): the scope doesn't allow it, the project wasn't shared, or a required argument such as `workspaceId` is missing. The schema is public: browse it at https://railway.com/graphiql or with an introspection query.

### Account

#### Get Me

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "{ me { id name email workspaces { id name } } }"}
JSON
```

**Response:**
```json
{
  "data": {
    "me": {
      "id": "6f1e2d3c-0000-4000-8000-000000000001",
      "name": "Alex Lee",
      "email": "you@example.com",
      "workspaces": [{"id": "9a8b7c6d-0000-4000-8000-000000000002", "name": "Acme"}]
    }
  }
}
```

`workspaces` lists the workspaces shared with the connection; their IDs are what `projects` needs.

### Projects

#### List Projects

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($workspaceId: String) { projects(workspaceId: $workspaceId) { edges { node { id name environments { edges { node { id name } } } services { edges { node { id name } } } } } } }", "variables": {"workspaceId": "{workspace_id}"}}
JSON
```

**Note:** `{workspace_id}` stands for a real value; fill it in before sending the request.

**Response (trimmed):**
```json
{
  "data": {
    "projects": {
      "edges": [
        {
          "node": {
            "id": "2b3c4d5e-0000-4000-8000-000000000003",
            "name": "acme-api",
            "environments": {"edges": [{"node": {"id": "3c4d5e6f-0000-4000-8000-000000000004", "name": "production"}}]},
            "services": {"edges": [{"node": {"id": "4d5e6f70-0000-4000-8000-000000000005", "name": "web"}}]}
          }
        }
      ]
    }
  }
}
```

`projects` needs `workspaceId`; without it Railway answers `Not Authorized`. `{ workspace(workspaceId: "…") { projects { … } } }` returns the same list. Lists are Relay connections: pass `first` and `after`, and read `pageInfo { hasNextPage endCursor }`.

#### Get a Project

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($id: String!) { project(id: $id) { id name description createdAt environments { edges { node { id name } } } services { edges { node { id name } } } } }", "variables": {"id": "{project_id}"}}
JSON
```

`environment(id: "…")` and `service(id: "…")` read one environment or service the same way; `serviceInstance(serviceId: "…", environmentId: "…")` returns a service's settings in one environment (start command, replicas, region, domains, latest deployment).

### Deployments

#### List Deployments

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($input: DeploymentListInput!) { deployments(input: $input, first: 5) { edges { node { id status createdAt staticUrl } } } }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}"}}}
JSON
```

`status` is one of `QUEUED`, `INITIALIZING`, `BUILDING`, `DEPLOYING`, `SUCCESS`, `FAILED`, `CRASHED`, `SLEEPING`, `REMOVED`, and a few others. A deployment's `meta` (commit, image, build details) can carry build-time variable values.

#### Read Logs

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($id: String!) { deploymentLogs(deploymentId: $id, limit: 100) { timestamp severity message } }", "variables": {"id": "{deployment_id}"}}
JSON
```

`buildLogs` takes the same arguments for the build step; `filter` takes a Railway log filter, and `startDate` / `endDate` bound the window.

#### Redeploy a Service

> **Requires explicit user approval.** This restarts the service in that environment.

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($environmentId: String!, $serviceId: String!) { serviceInstanceRedeploy(environmentId: $environmentId, serviceId: $serviceId) }", "variables": {"environmentId": "{environment_id}", "serviceId": "{service_id}"}}
JSON
```

Returns `true`. `deploymentRestart(id:)`, `deploymentRollback(id:)` (to an earlier deployment), and `deploymentStop(id:)` act on one deployment.

### Variables

#### Read Variables

> **Returns secrets.** Read only the variable the user asked about, and don't repeat values in full.

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($projectId: String!, $environmentId: String!, $serviceId: String) { variables(projectId: $projectId, environmentId: $environmentId, serviceId: $serviceId) }", "variables": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}"}}
JSON
```

Returns a JSON object of names to plain-text values. Without `serviceId` it returns the environment's shared variables.

#### Set a Variable

> **Requires explicit user approval.**

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: VariableUpsertInput!) { variableUpsert(input: $input) }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}", "name": "LOG_LEVEL", "value": "debug", "skipDeploys": true}}}
JSON
```

Returns `true`. Without `skipDeploys: true`, the change redeploys the service. `variableCollectionUpsert` sets several at once; `variableDelete(input: {projectId, environmentId, serviceId, name})` removes one.

### Services

#### Create a Service

> **Requires explicit user approval.** A running service adds usage charges.

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: ServiceCreateInput!) { serviceCreate(input: $input) { id name } }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "name": "worker", "source": {"image": "nginx:latest"}}}}
JSON
```

`source` is `{"image": "…"}` for a Docker image or `{"repo": "owner/name"}` for a GitHub repository. `serviceDelete(id:)` deletes a service; `projectCreate`, `projectUpdate`, `environmentCreate`, `serviceDomainCreate`, and `customDomainCreate` follow the same `input` pattern (check their fields in the schema).

### Notes

- **Errors:** check `errors` on every response; HTTP `200` doesn't mean success. `Not Authorized` means the scope, the projects shared at sign-in, or a missing argument; tell the user rather than retrying with other fields.
- **Secrets elsewhere:** `environmentPatches` show variable values masked as `*****`, and `projectTokens` show only `displayToken`. Nested `environment { variables { edges { node { name } } } }` returns variable names only.
- **Account tokens:** `apiTokens` is refused to OAuth connections.
- **Rate limits:** 100 requests an hour on Free, 1,000 an hour on Hobby (10 a second), and 10,000 an hour on Pro (50 a second). Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`; past the limit Railway answers `429` with `Retry-After`.
- To change which workspaces or projects the connection reaches, or its role, reauthorize it and choose again on Railway's consent screen.

### Resources

- [Railway Public API](https://docs.railway.com/integrations/api)
- [Login with Railway (OAuth)](https://docs.railway.com/integrations/oauth)
- [GraphiQL schema explorer](https://railway.com/graphiql)
- [Maton CLI Manual](https://cli.maton.ai/manual)
