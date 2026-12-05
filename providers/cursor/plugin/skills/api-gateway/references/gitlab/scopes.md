# GitLab scopes

The OAuth scopes GitLab connections can ask for. Pass the ones the task needs with `--scopes` (repeatable or comma-separated) when creating the connection, or to `maton connection reauthorize` to change them later. *Always* scopes are added whatever you pass, *By default* ones are requested when you pass none, and *Optional* ones only when you pass them. Change them only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/gitlab#permissions.

```bash
maton connection create gitlab --scopes read_api
```

| Scope | Requested |
| --- | --- |
| `read_user` | Always |
| `api` | By default |
| `read_api` | Optional |
| `read_repository` | Optional |
| `write_repository` | Optional |
| `read_registry` | Optional |
| `write_registry` | Optional |
