# Gamma scopes

The OAuth scopes Gamma connections can ask for. Pass the ones the task needs with `--scopes` (repeatable or comma-separated) when creating the connection, or to `maton connection reauthorize` to change them later. *Always* scopes are added whatever you pass, *By default* ones are requested when you pass none, and *Optional* ones only when you pass them. Change them only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/gamma#permissions.

```bash
maton connection create gamma --scopes gamma:read
```

| Scope | Requested |
| --- | --- |
| `generate` | By default |
| `gamma:read` | Optional |
