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
      "id": "c7b93a76-d66a-4be7-907c-8b7069cf240a",
      "name": "Alex Lee",
      "email": "you@example.com",
      "workspaces": [{"id": "6ba86025-14a7-4885-89c1-6b544d93b2e0", "name": "Acme"}]
    }
  }
}
```

`workspaces` lists the workspaces shared with the connection; their IDs are what `projects` and `projectCreate` need.

### Projects

#### List Projects

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($workspaceId: String) { projects(workspaceId: $workspaceId) { edges { node { id name environments { edges { node { id name } } } services { edges { node { id name } } } } } } }", "variables": {"workspaceId": "{workspace_id}"}}
JSON
```

**Note:** `{workspace_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "data": {
    "projects": {
      "edges": [
        {
          "node": {
            "id": "716e6872-5b91-4b3d-9bd2-6321a75851bc",
            "name": "acme-api",
            "environments": {"edges": [{"node": {"id": "98cb418e-2618-4d7a-bd0d-cbfb7f229a5c", "name": "production"}}]},
            "services": {"edges": [{"node": {"id": "302351f3-6889-4120-a6e8-4b5794a49cf6", "name": "web"}}]}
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
{"query": "query ($id: String!) { project(id: $id) { id name description createdAt environments { edges { node { id name } } } services { edges { node { id name } } } volumes { edges { node { id name } } } } }", "variables": {"id": "{project_id}"}}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Returns the same fields as the list for one project, plus its `volumes`.

#### Create or Delete a Project

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: ProjectCreateInput!) { projectCreate(input: $input) { id name environments { edges { node { id name } } } } }", "variables": {"input": {"name": "acme-api", "workspaceId": "{workspace_id}"}}}
JSON
```

**Note:** `{workspace_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"data": {"projectCreate": {"id": "716e6872-5b91-4b3d-9bd2-6321a75851bc", "name": "acme-api", "environments": {"edges": [{"node": {"id": "98cb418e-2618-4d7a-bd0d-cbfb7f229a5c", "name": "production"}}]}}}}
```

A new project starts with a `production` environment. `projectUpdate(id:, input: {name, description})` renames one, and `projectDelete(id:)` returns `true` and deletes the project with every service, volume, and database in it.

### Environments

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($id: String!) { environment(id: $id) { id name serviceInstances { edges { node { serviceName latestDeployment { status } } } } } }", "variables": {"id": "{environment_id}"}}
JSON
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: EnvironmentCreateInput!) { environmentCreate(input: $input) { id name } }", "variables": {"input": {"projectId": "{project_id}", "name": "staging", "skipInitialDeploys": true}}}
JSON
```

**Note:** `{environment_id}` and `{project_id}` stand for real values; fill each of them in before sending the request.

**Response** (`environment`):
```json
{"data": {"environment": {"id": "98cb418e-2618-4d7a-bd0d-cbfb7f229a5c", "name": "production", "serviceInstances": {"edges": [{"node": {"serviceName": "web", "latestDeployment": {"status": "SUCCESS"}}}]}}}}
```

A new environment gets every service in the project; `sourceEnvironmentId` copies another environment's variables and settings, and `skipInitialDeploys: true` creates the services without deploying them. `environmentDelete(id:)` returns `true` and removes the environment's services and volumes.

### Services

#### Create a Service

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: ServiceCreateInput!) { serviceCreate(input: $input) { id name createdAt } }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "name": "web", "source": {"image": "nginx:alpine"}, "variables": {"LOG_LEVEL": "info"}}}}
JSON
```

**Note:** `{project_id}` and `{environment_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"data": {"serviceCreate": {"id": "302351f3-6889-4120-a6e8-4b5794a49cf6", "name": "web", "createdAt": "2026-12-06T22:36:58.476Z"}}}
```

`source` is `{"image": "…"}` for a Docker image or `{"repo": "owner/name"}` for a GitHub repository (with `branch`). The service deploys right away and starts adding usage charges.

#### Service Settings in an Environment

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($serviceId: String!, $environmentId: String!) { serviceInstance(serviceId: $serviceId, environmentId: $environmentId) { id serviceName startCommand numReplicas region restartPolicyType healthcheckPath source { image repo } latestDeployment { id status createdAt } domains { serviceDomains { id domain } customDomains { id domain } } } }", "variables": {"serviceId": "{service_id}", "environmentId": "{environment_id}"}}
JSON
```

**Note:** `{service_id}` and `{environment_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "data": {
    "serviceInstance": {
      "id": "bc176acb-0ed5-42f4-a160-f9350f538c77",
      "serviceName": "web",
      "startCommand": null,
      "numReplicas": null,
      "region": null,
      "restartPolicyType": "ON_FAILURE",
      "healthcheckPath": null,
      "source": {"image": "nginx:alpine", "repo": null},
      "latestDeployment": {"id": "74ea3c1f-3ef7-49ba-9681-096561c34872", "status": "SUCCESS", "createdAt": "2026-12-06T22:37:00.173Z"},
      "domains": {"serviceDomains": [], "customDomains": []}
    }
  }
}
```

`null` settings use Railway's defaults. `service(id:)` returns the service itself (name, icon, and its `serviceInstances` across environments).

#### Update Service Settings

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($serviceId: String!, $environmentId: String!, $input: ServiceInstanceUpdateInput!) { serviceInstanceUpdate(serviceId: $serviceId, environmentId: $environmentId, input: $input) }", "variables": {"serviceId": "{service_id}", "environmentId": "{environment_id}", "input": {"healthcheckPath": "/", "startCommand": "npm start", "numReplicas": 2}}}
JSON
```

**Note:** `{service_id}` and `{environment_id}` stand for real values; fill each of them in before sending the request.

Returns `true`. The change applies on the next deploy. `input` also takes `region`, `restartPolicyType`, `cronSchedule`, `buildCommand`, `rootDirectory`, and `source`. `serviceUpdate(id:, input: {name})` renames a service; `serviceDelete(id:)` returns `true` and deletes it from every environment.

#### Domains

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: ServiceDomainCreateInput!) { serviceDomainCreate(input: $input) { id domain targetPort } }", "variables": {"input": {"environmentId": "{environment_id}", "serviceId": "{service_id}", "targetPort": 80}}}
JSON
```

**Note:** `{environment_id}` and `{service_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{"data": {"serviceDomainCreate": {"id": "38574150-95bf-4676-8fa0-aefe66680c86", "domain": "web-production-525ba1aa.up.railway.app", "targetPort": 80}}}
```

Makes the service public at a `*.up.railway.app` address. `customDomainCreate(input: {domain, environmentId, projectId, serviceId})` adds the user's own domain and returns the DNS records to set; `serviceDomainDelete(id:)` and `customDomainDelete(id:)` remove them.

### Deployments

#### List Deployments

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($input: DeploymentListInput!) { deployments(input: $input, first: 5) { edges { node { id status createdAt staticUrl canRedeploy canRollback } } pageInfo { hasNextPage endCursor } } }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}"}}}
JSON
```

**Note:** `{project_id}`, `{environment_id}`, and `{service_id}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "data": {
    "deployments": {
      "edges": [
        {"node": {"id": "74ea3c1f-3ef7-49ba-9681-096561c34872", "status": "SUCCESS", "createdAt": "2026-12-06T22:37:00.173Z", "staticUrl": null, "canRedeploy": true, "canRollback": true}}
      ],
      "pageInfo": {"hasNextPage": false, "endCursor": "R1BDOlM6NzRlYTNjMWYtM2VmNy00OWJhLTk2ODEtMDk2NTYxYzM0ODcy"}
    }
  }
}
```

Newest first. `status` is one of `QUEUED`, `INITIALIZING`, `BUILDING`, `DEPLOYING`, `SUCCESS`, `FAILED`, `CRASHED`, `SLEEPING`, `REMOVED`, and a few others. A deployment's `meta` holds the image, build and deploy settings, and VM limits, and can carry build-time variable values; request it only when needed. `deployment(id:)` returns one deployment, with `service { name }` and `environment { name }`.

#### Read Logs

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "query ($id: String!) { deploymentLogs(deploymentId: $id, limit: 100) { timestamp severity message } }", "variables": {"id": "{deployment_id}"}}
JSON
```

**Note:** `{deployment_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"data": {"deploymentLogs": [{"timestamp": "2026-12-06T22:37:04.674530499Z", "severity": "error", "message": "2026/12/06 22:37:04 [notice] 1#1: start worker processes"}]}}
```

`severity` is what the process wrote to: anything on stderr is `error`, even notices. `buildLogs` takes the same arguments for the build step and is empty for an image deploy; `filter` takes a Railway log filter, and `startDate` / `endDate` bound the window.

#### Redeploy, Restart, Roll Back, or Stop

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($environmentId: String!, $serviceId: String!) { serviceInstanceRedeploy(environmentId: $environmentId, serviceId: $serviceId) }", "variables": {"environmentId": "{environment_id}", "serviceId": "{service_id}"}}
JSON
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($id: String!) { deploymentRestart(id: $id) }", "variables": {"id": "{deployment_id}"}}
JSON
```

**Note:** `{environment_id}`, `{service_id}`, and `{deployment_id}` stand for real values; fill each of them in before sending the request.

Both return `true`. `serviceInstanceRedeploy` builds and deploys the service's latest settings as a new deployment; `deploymentRestart` restarts the running containers without rebuilding. `deploymentRollback(id:)` redeploys an earlier deployment, and `deploymentStop(id:)` stops a running one; stopping a deployment that is still `DEPLOYING` returns "Deployment is not stoppable".

### Variables

#### Read Variables

> **Returns secrets.** Railway returns every variable's plain-text value in one response, so always filter the output: list names only, then read just the variable the user asked about, and don't repeat values in full.

List the variable names only, without values:

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --jq '.data.variables | keys' --input - <<'JSON'
{"query": "query ($projectId: String!, $environmentId: String!, $serviceId: String) { variables(projectId: $projectId, environmentId: $environmentId, serviceId: $serviceId) }", "variables": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}"}}
JSON
```

Read one variable's value:

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --jq '.data.variables["{variable_name}"]' --input - <<'JSON'
{"query": "query ($projectId: String!, $environmentId: String!, $serviceId: String) { variables(projectId: $projectId, environmentId: $environmentId, serviceId: $serviceId) }", "variables": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}"}}
JSON
```

`variables` returns a JSON object of names to plain-text values, and Railway has no query for a single variable; `--jq` keeps everything but the requested name out of the output. Without `serviceId` it returns the environment's shared variables. Railway adds its own `RAILWAY_*` variables (such as `RAILWAY_PROJECT_ID`, `RAILWAY_SERVICE_NAME`, and `RAILWAY_PRIVATE_DOMAIN`) to every service.

#### Set a Variable

> **Requires explicit user approval.**

```bash
maton api -X POST '/railway/graphql/v2' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "mutation ($input: VariableUpsertInput!) { variableUpsert(input: $input) }", "variables": {"input": {"projectId": "{project_id}", "environmentId": "{environment_id}", "serviceId": "{service_id}", "name": "LOG_LEVEL", "value": "debug", "skipDeploys": true}}}
JSON
```

Returns `true`. Without `skipDeploys: true`, the change redeploys the service. `variableCollectionUpsert` sets several at once; `variableDelete(input: {projectId, environmentId, serviceId, name})` removes one.

### More Endpoints

The connection reaches the rest of Railway's GraphQL schema the same way; the schema is at https://railway.com/graphiql. It includes volumes (`volumeCreate`, `volumeDelete`), TCP proxies, templates, project members, usage and estimated cost, HTTP logs, and webhooks.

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
