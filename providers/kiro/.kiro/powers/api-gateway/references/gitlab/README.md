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

### Users

#### Get the Current User

```bash
maton api '/gitlab/api/v4/user'
```

**Response:**
```json
{
  "id": 12345678,
  "username": "alexlee",
  "name": "Alex Lee",
  "state": "active",
  "email": "you@example.com",
  "web_url": "https://gitlab.com/alexlee",
  "can_create_project": true,
  "can_create_group": true,
  "two_factor_enabled": false
}
```

`GET api/v4/users?username={username}` finds another user by username, and `GET api/v4/users/{user_id}` returns one user's public profile.

### Projects

#### List Projects

```bash
maton api '/gitlab/api/v4/projects?membership=true&simple=true&per_page=20'
```

**Query parameters:**
- `membership=true` - Only projects the user is a member of; without it GitLab lists every public project
- `owned=true` - Only projects the user owns
- `search` - Match the project name or path
- `simple=true` - Return a short form of each project
- `order_by` - `id`, `name`, `path`, `created_at`, `updated_at`, or `last_activity_at`; `sort` - `asc` or `desc`
- `page`, `per_page` - Paging (up to 100 per page)

**Response:**
```json
[
  {
    "id": 45678901,
    "name": "website",
    "path_with_namespace": "acme/website",
    "default_branch": "main",
    "visibility": "private",
    "web_url": "https://gitlab.com/acme/website",
    "last_activity_at": "2026-12-06T11:17:04.374Z"
  }
]
```

#### Get a Project

```bash
maton api '/gitlab/api/v4/projects/{project_id}'
maton api '/gitlab/api/v4/projects/acme%2Fwebsite'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Returns the project with its namespace, `default_branch`, `visibility`, clone URLs, `open_issues_count`, and the user's `permissions`.

#### Create a Project

```bash
maton api '/gitlab/api/v4/projects' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "website", "visibility": "private", "initialize_with_readme": true}
JSON
```

**Response:**
```json
{
  "id": 45678901,
  "name": "website",
  "path_with_namespace": "alexlee/website",
  "visibility": "private",
  "default_branch": "main",
  "web_url": "https://gitlab.com/alexlee/website",
  "namespace": {"id": 11570798, "path": "alexlee", "kind": "user"}
}
```

`namespace_id` creates it in a group instead of the user's namespace. `PUT api/v4/projects/{project_id}` changes settings; `DELETE` removes the project for everyone after GitLab's deletion delay.

#### List Members

```bash
maton api '/gitlab/api/v4/projects/{project_id}/members/all'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Lists everyone with access, including members inherited from groups, with `access_level` (`10` guest, `20` reporter, `30` developer, `40` maintainer, `50` owner).

### Groups

```bash
maton api '/gitlab/api/v4/groups?min_access_level=10'
maton api '/gitlab/api/v4/groups/{group_id}/projects?per_page=20'
```

**Note:** `{group_id}` stands for a real value; fill it in before sending the request.

`min_access_level=10` lists the groups the user belongs to; without it GitLab lists every public group. A group is addressed by numeric ID or URL-encoded path. `api/v4/groups/{group_id}/members/all` lists its members, and `.../issues` and `.../merge_requests` list across its projects.

### Repository

#### List Files

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/tree?path=src&ref=main&per_page=100'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
[
  {"id": "ccaef68efb7acb0039dda57f74664d31b3d1f6bc", "name": "app.py", "type": "blob", "path": "src/app.py", "mode": "100644"}
]
```

`type` is `blob` for a file and `tree` for a folder; `recursive=true` lists the whole tree.

#### Get a File

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/files/src%2Fapp.py?ref=main'
maton api '/gitlab/api/v4/projects/{project_id}/repository/files/src%2Fapp.py/raw?ref=main'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response** (without `/raw`):
```json
{
  "file_name": "app.py",
  "file_path": "src/app.py",
  "size": 9,
  "encoding": "base64",
  "content": "cHJpbnQoMSkK",
  "ref": "main",
  "blob_id": "82f618c1e2e9ed830f1deae76381a59cfce28ff7",
  "last_commit_id": "6e3c238ac6038a18b45a09138ac3f3b10097c2f3"
}
```

The file path is URL-encoded (`/` becomes `%2F`). `/raw` returns the file's content as is.

#### Create or Update a File

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/files/docs%2Fguide.md' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"branch": "feature-docs", "content": "# Guide\n", "commit_message": "Add guide"}
JSON
maton api '/gitlab/api/v4/projects/{project_id}/repository/files/docs%2Fguide.md' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"branch": "feature-docs", "content": "# Guide\n\nStep one.\n", "commit_message": "Expand guide"}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{"file_path": "docs/guide.md", "branch": "feature-docs"}
```

Each call is a commit on `branch`. `POST` creates the file and fails if it exists; `PUT` replaces its content; `DELETE` with `branch` and `commit_message` removes it.

#### Commit Several Files at Once

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/commits' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{
  "branch": "feature-docs",
  "commit_message": "Add app and helper",
  "actions": [
    {"action": "create", "file_path": "src/app.py", "content": "print(1)\n"},
    {"action": "update", "file_path": "README.md", "content": "# Website\n"}
  ]
}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response:**
```json
{
  "id": "6e3c238ac6038a18b45a09138ac3f3b10097c2f3",
  "short_id": "6e3c238a",
  "title": "Add app and helper",
  "author_name": "Alex Lee",
  "committed_date": "2026-12-06T11:17:38.000+00:00",
  "stats": {"additions": 2, "deletions": 0, "total": 2},
  "web_url": "https://gitlab.com/acme/website/-/commit/6e3c238a"
}
```

`action` is `create`, `update`, `delete`, `move`, or `chmod`. `start_branch` creates `branch` from another branch in the same call.

#### Branches

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/branches'
maton api '/gitlab/api/v4/projects/{project_id}/repository/branches?branch=feature-docs&ref=main' -X POST
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response** (create):
```json
{
  "name": "feature-docs",
  "merged": false,
  "protected": false,
  "default": false,
  "can_push": true,
  "commit": {"id": "b0f8ecf74dce6b1fc72f5d5613e91c5d17d2f4c3", "title": "Initial commit"}
}
```

`DELETE api/v4/projects/{project_id}/repository/branches/{branch}` deletes a branch; the branch name is URL-encoded. Protected branches are under `api/v4/projects/{project_id}/protected_branches`.

#### Commits and Compare

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/commits?ref_name=main&per_page=20'
maton api '/gitlab/api/v4/projects/{project_id}/repository/commits/{sha}/diff'
maton api '/gitlab/api/v4/projects/{project_id}/repository/compare?from=main&to=feature-docs'
```

**Note:** `{project_id}` and `{sha}` stand for real values; fill each of them in before sending the request.

The commit list takes `ref_name`, `path`, `since`, and `until`. A diff entry has `old_path`, `new_path`, `new_file`, `deleted_file`, and `diff` (the unified diff text). `compare` returns `commits` and `diffs` between two refs.

#### Tags and Releases

```bash
maton api '/gitlab/api/v4/projects/{project_id}/repository/tags'
maton api '/gitlab/api/v4/projects/{project_id}/repository/tags' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"tag_name": "v1.0.0", "ref": "main", "message": "First release"}
JSON
maton api '/gitlab/api/v4/projects/{project_id}/releases' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"tag_name": "v1.0.0", "name": "v1.0.0", "description": "First release."}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

`GET api/v4/projects/{project_id}/releases` lists releases, newest first, with `tag_name`, `description`, `released_at`, `commit`, and asset links.

### Issues

#### List Issues

```bash
maton api '/gitlab/api/v4/projects/{project_id}/issues?state=opened&labels=bug&per_page=20'
maton api '/gitlab/api/v4/issues?scope=assigned_to_me&state=opened'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `state` - `opened`, `closed`, or `all`
- `labels` - Comma-separated label names
- `milestone` - Milestone title
- `assignee_username`, `author_username` - Filter by person
- `scope` - `created_by_me`, `assigned_to_me`, or `all` (on `api/v4/issues`)
- `search` - Match the title and description
- `order_by` - `created_at`, `updated_at`, `due_date`, or `priority`; `sort` - `asc` or `desc`

**Response:**
```json
[
  {
    "id": 213491172,
    "iid": 1,
    "project_id": 45678901,
    "title": "Broken link on pricing page",
    "description": "The Contact link 404s.",
    "state": "opened",
    "labels": ["bug"],
    "milestone": null,
    "assignees": [],
    "author": {"id": 12345678, "username": "alexlee", "name": "Alex Lee"},
    "user_notes_count": 0,
    "web_url": "https://gitlab.com/acme/website/-/issues/1"
  }
]
```

`api/v4/issues` lists across every project the user can see. Within a project, `GET .../issues/{issue_iid}` returns one issue.

#### Create an Issue

```bash
maton api '/gitlab/api/v4/projects/{project_id}/issues' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Broken link on pricing page", "description": "The Contact link 404s.", "labels": "bug", "assignee_ids": [12345678], "due_date": "2026-12-31"}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Returns the new issue with its `iid`. `milestone_id` and `confidential` are optional.

#### Update or Close an Issue

```bash
maton api '/gitlab/api/v4/projects/{project_id}/issues/{issue_iid}' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"state_event": "close"}
JSON
```

**Note:** `{project_id}` and `{issue_iid}` stand for real values; fill each of them in before sending the request.

`state_event` is `close` or `reopen`. The same call changes `title`, `description`, `labels`, `add_labels`, `remove_labels`, `assignee_ids`, and `milestone_id`.

#### Comment on an Issue

```bash
maton api '/gitlab/api/v4/projects/{project_id}/issues/{issue_iid}/notes'
maton api '/gitlab/api/v4/projects/{project_id}/issues/{issue_iid}/notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"body": "Confirmed on staging."}
JSON
```

**Note:** `{project_id}` and `{issue_iid}` stand for real values; fill each of them in before sending the request.

**Response:**
```json
{
  "id": 4407958480,
  "body": "Confirmed on staging.",
  "author": {"id": 12345678, "username": "alexlee", "name": "Alex Lee"},
  "created_at": "2026-12-06T11:18:01.476Z",
  "system": false,
  "noteable_type": "Issue",
  "noteable_iid": 1
}
```

Notes with `"system": true` are GitLab's own entries, such as label or status changes.

#### Labels and Milestones

```bash
maton api '/gitlab/api/v4/projects/{project_id}/labels'
maton api '/gitlab/api/v4/projects/{project_id}/labels' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"name": "bug", "color": "#d9534f"}
JSON
maton api '/gitlab/api/v4/projects/{project_id}/milestones?state=active'
maton api '/gitlab/api/v4/projects/{project_id}/milestones' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "v1.0", "due_date": "2026-12-31"}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Groups have their own labels and milestones under `api/v4/groups/{group_id}/labels` and `.../milestones`.

### Merge Requests

#### List Merge Requests

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests?state=opened&per_page=20'
maton api '/gitlab/api/v4/merge_requests?scope=assigned_to_me&state=opened'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Query parameters:**
- `state` - `opened`, `closed`, `merged`, `locked`, or `all`
- `source_branch`, `target_branch` - Filter by branch
- `labels`, `author_username`, `reviewer_username` - Filter by label or person
- `scope` - `created_by_me`, `assigned_to_me`, or `all` (on `api/v4/merge_requests`)

**Response:**
```json
[
  {
    "id": 582471081,
    "iid": 1,
    "title": "Add docs and app",
    "state": "opened",
    "source_branch": "feature-docs",
    "target_branch": "main",
    "draft": false,
    "author": {"id": 12345678, "username": "alexlee", "name": "Alex Lee"},
    "reviewers": [],
    "detailed_merge_status": "mergeable",
    "web_url": "https://gitlab.com/acme/website/-/merge_requests/1"
  }
]
```

#### Create a Merge Request

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"source_branch": "feature-docs", "target_branch": "main", "title": "Add docs and app", "description": "Adds a guide and two source files.", "remove_source_branch": true}
JSON
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Returns the merge request with its `iid`. `reviewer_ids`, `assignee_ids`, and `labels` are optional; a title starting with `Draft:` opens it as a draft.

#### Read the Changes

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/diffs'
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/commits'
```

**Note:** `{project_id}` and `{merge_request_iid}` stand for real values; fill each of them in before sending the request.

**Response** (`diffs`):
```json
[
  {"old_path": "docs/guide.md", "new_path": "docs/guide.md", "new_file": true, "renamed_file": false, "deleted_file": false, "diff": "@@ -0,0 +1,3 @@\n+# Guide\n+\n+Step one.\n"}
]
```

`diffs` pages with `page` and `per_page`. The older `.../changes` returns the merge request with every diff in one response.

#### Comment and Review

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/notes' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"body": "Looks good."}
JSON
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/discussions' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"body": "Can this be renamed?"}
JSON
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/approvals'
```

**Note:** `{project_id}` and `{merge_request_iid}` stand for real values; fill each of them in before sending the request.

A note is a plain comment; a discussion starts a thread that can be resolved (`"resolvable": true`). Add `position` to a discussion to anchor it to a line of the diff. `approvals` shows `approved`, `approvals_left`, and `approved_by`; `POST .../approve` approves.

#### Merge

```bash
maton api '/gitlab/api/v4/projects/{project_id}/merge_requests/{merge_request_iid}/merge' -X PUT -H 'Content-Type: application/json' --input - <<'JSON'
{"squash": false, "should_remove_source_branch": true}
JSON
```

**Note:** `{project_id}` and `{merge_request_iid}` stand for real values; fill each of them in before sending the request.

Merges into the target branch and returns the merge request with `"state": "merged"`. `405` means it can't be merged yet (conflicts, a failed pipeline, or missing approvals); check `detailed_merge_status` first.

### CI/CD

#### Pipelines

```bash
maton api '/gitlab/api/v4/projects/{project_id}/pipelines?ref=main&status=failed&per_page=10'
maton api '/gitlab/api/v4/projects/{project_id}/pipelines/{pipeline_id}'
maton api '/gitlab/api/v4/projects/{project_id}/pipelines/{pipeline_id}/jobs'
```

**Note:** `{project_id}` and `{pipeline_id}` stand for real values; fill each of them in before sending the request.

**Response** (list):
```json
[
  {"id": 1523456789, "iid": 42, "status": "failed", "source": "push", "ref": "main", "sha": "332eb699", "created_at": "2026-12-06T11:18:29.000Z", "web_url": "https://gitlab.com/acme/website/-/pipelines/1523456789"}
]
```

`status` is `created`, `pending`, `running`, `success`, `failed`, `canceled`, `skipped`, or `manual`. A job has `name`, `stage`, `status`, and `duration`.

#### Run, Retry, or Cancel

```bash
maton api '/gitlab/api/v4/projects/{project_id}/pipeline?ref=main' -X POST
maton api '/gitlab/api/v4/projects/{project_id}/pipelines/{pipeline_id}/retry' -X POST
maton api '/gitlab/api/v4/projects/{project_id}/pipelines/{pipeline_id}/cancel' -X POST
```

**Note:** `{project_id}` and `{pipeline_id}` stand for real values; fill each of them in before sending the request.

Running a pipeline needs a `.gitlab-ci.yml` on the ref; without one GitLab answers `400`. Jobs run with the project's CI variables and use compute minutes.

### Search and Activity

#### Search

```bash
maton api '/gitlab/api/v4/projects/{project_id}/search?scope=blobs&search=Guide'
maton api '/gitlab/api/v4/search?scope=projects&search=website'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

**Response** (`blobs`):
```json
[
  {"path": "docs/guide.md", "filename": "docs/guide.md", "ref": "main", "startline": 1, "data": "# Guide\n\nStep one.\n", "project_id": 45678901}
]
```

Project search `scope` is `blobs`, `commits`, `issues`, `merge_requests`, `milestones`, `notes`, or `wiki_blobs`. Global search (`api/v4/search`) covers every public project on GitLab.com as well as the user's, so scope it to a group (`api/v4/groups/{group_id}/search`) or project when possible.

#### Events and To-Dos

```bash
maton api '/gitlab/api/v4/events?per_page=20'
maton api '/gitlab/api/v4/projects/{project_id}/events?action=pushed'
maton api '/gitlab/api/v4/todos?state=pending'
```

**Note:** `{project_id}` stands for a real value; fill it in before sending the request.

Events record the user's activity (`action_name` such as `pushed to`, `opened`, `commented on`), with `target_type` and `push_data` for pushes. To-dos are the user's pending mentions, assignments, and review requests; `POST api/v4/todos/{todo_id}/mark_as_done` clears one.

### GraphQL

```bash
maton api '/gitlab/api/graphql' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"query": "{ currentUser { username } project(fullPath: \"acme/website\") { name issues(state: opened) { nodes { iid title } } } }"}
JSON
```

**Response:**
```json
{"data": {"currentUser": {"username": "alexlee"}, "project": {"name": "website", "issues": {"nodes": [{"iid": "1", "title": "Broken link on pricing page"}]}}}}
```

Queries need `read_api` or `api`; mutations need `api`. GraphQL reaches fields the REST API doesn't, such as work items and epics, in one request.

### More Endpoints

The connection reaches the rest of the GitLab REST API with the same path pattern; the read endpoints are listed at https://docs.maton.ai/gitlab#permissions. They include wikis, snippets, environments and deployments, packages and the container registry, boards, epics and work items, award emoji, webhooks, protected branches and tags, and runners.

### Notes

- **Pagination:** `page` and `per_page` (up to 100); the `X-Next-Page` header and `Link` header point to the next page.
- **Errors:** `401` an expired or revoked authorization, `403` a missing scope (`insufficient_scope`, with the scope that would work in `scope`) or role, `404` a missing resource or one the user can't see (GitLab answers `404` rather than `403` for private projects), `409` a conflict, `422` invalid input, `429` rate limited.
- **Rate limits:** GitLab.com limits authenticated API requests per user; past the limit it answers `429` with `RateLimit-*` and `Retry-After` headers.

### Resources

- [GitLab REST API](https://docs.gitlab.com/api/rest/)
- [GitLab GraphQL API](https://docs.gitlab.com/api/graphql/)
- [GitLab OAuth scopes](https://docs.gitlab.com/integration/oauth_provider/)
- [Maton CLI Manual](https://cli.maton.ai/manual)
