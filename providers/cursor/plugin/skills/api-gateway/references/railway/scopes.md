# Railway scopes

The OAuth scopes Railway connections can ask for. Pass the ones the task needs with `--scopes` (repeatable or comma-separated) when creating the connection, or to `maton connection reauthorize` to change them later. *Always* scopes are added whatever you pass, *By default* ones are requested when you pass none, and *Optional* ones only when you pass them. Change them only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/railway#permissions.

```bash
maton connection create railway --scopes workspace:viewer
```

| Scope | Requested |
| --- | --- |
| `openid` | Always |
| `email` | Always |
| `profile` | Always |
| `offline_access` | Always |
| `workspace:viewer` | Optional |
| `workspace:member` | Optional |
| `workspace:admin` | By default |
| `project:viewer` | Optional |
| `project:member` | Optional |
| `project:admin` | By default |
| `notifications` | Optional |
| `ssh_keys` | Optional |
