# GitLab

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `gitlab`
**Upstream base URL:** `gitlab.com`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `gitlab.com/api/v4/projects`
- Gateway: `api.maton.ai/gitlab/api/v4/projects`

`maton connection create gitlab` connects with OAuth on GitLab.com (self-managed instances aren't supported). `api` (the default) reads and writes everything the user can reach; `read_api` reads only, and a write then returns `403` with `"error": "insufficient_scope"`. `read_user` is always requested, and `read_repository`, `write_repository`, `read_registry`, and `write_registry` are optional. Each connection is its own authorization, so a second connection, even with other scopes, doesn't change or revoke the first. GitLab sign-ins expire after two hours, and Maton renews them. The connection's metadata holds the user's `user_id`, `username`, `name`, and `email`, and `granted_scopes`.

REST paths start with `api/v4/`. A project is addressed by its numeric ID or its URL-encoded path (`group%2Fproject`); issues and merge requests within a project by their `iid`.

### User

```bash
maton api '/gitlab/api/v4/user'
```

**Response:**
```json
{"id": 12345678, "username": "alexlee", "name": "Alex Lee", "state": "active", "email": "you@example.com", "web_url": "https://gitlab.com/alexlee"}
```

### Projects

```bash
maton api '/gitlab/api/v4/projects?membership=true&simple=true&per_page=20'
maton api '/gitlab/api/v4/projects/acme%2Fwebsite'
```

**Response:**
```json
[{"id": 45678901, "name": "website", "path_with_namespace": "acme/website", "default_branch": "main", "web_url": "https://gitlab.com/acme/website"}]
```

`membership=true` limits the list to projects the user belongs to; without it GitLab lists every public project. Search with `search`, and sort with `order_by` and `sort`.

### Issues

```bash
maton api '/gitlab/api/v4/projects/{project_id}/issues?state=opened&per_page=20'
maton api '/gitlab/api/v4/projects/{project_id}/issues' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Broken link on pricing page", "description": "The Contact link 404s.", "labels": "bug"}
JSON
```

Comment with `POST api/v4/projects/{project_id}/issues/{issue_iid}/notes` (`{"body": "..."}`); close with `PUT .../issues/{issue_iid}` and `{"state_event": "close"}`. `GET api/v4/issues` lists issues across every project the user can see.

### Merge Requests

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests?state=opened'
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/changes'
```

Open one with `POST api/v4/projects/{project_id}/merge_requests` (`source_branch`, `target_branch`, `title`); merge with `PUT .../merge_requests/{merge_request_iid}/merge`.

### Repository Files

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/tree?path=src&ref=main'
maton api '/gitlab/api/v4/projects/{project_id}/repository/files/README.md/raw?ref=main'
```

The file path is URL-encoded (`src%2Fapp.py`). `GET .../repository/files/{file_path}` returns the file base64-encoded with its metadata.

### Pipelines

```bash
maton api '/gitlab/api/v4/projects/{project_id}/pipelines?per_page=10'
maton api '/gitlab/api/v4/projects/{project_id}/pipelines/{pipeline_id}/jobs'
```

### GraphQL

```bash
maton api -X POST '/gitlab/api/graphql' -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "{ currentUser { username } }"}
JSON
```

Queries need `read_api` or `api`; mutations need `api`.

### Notes

- **Pagination:** `page` and `per_page` (up to 100); the `X-Next-Page` header and `Link` header point to the next page.
- **Errors:** `401` an expired or revoked authorization, `403` a missing scope (`insufficient_scope`, with the scope that would work in `scope`) or role, `404` a missing resource or one the user can't see (GitLab answers `404` rather than `403` for private projects), `409` a conflict, `422` invalid input, `429` rate limited.
- **Rate limits:** GitLab.com limits authenticated API requests per user; past the limit it answers `429` with `RateLimit-*` and `Retry-After` headers.

### Resources

- [GitLab REST API](https://docs.gitlab.com/api/rest/)
- [GitLab GraphQL API](https://docs.gitlab.com/api/graphql/)
- [GitLab OAuth scopes](https://docs.gitlab.com/integration/oauth_provider/)
- [Maton CLI Manual](https://cli.maton.ai/manual)
