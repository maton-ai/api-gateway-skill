# TypeSafe AI access policy

An access policy limits which endpoints TypeSafe AI connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/typesafe-ai#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for TypeSafe AI: its 1 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create typesafe-ai --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/models"}
  ],
  "deny": []
}
```

## Endpoints

The TypeSafe AI endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/models | read | models | List the models and aliases the account can use. |
| POST | v1/systemone | write | system one | Answer typed questions (Choice, Score, Noul, Box) about the request’s state. Kept out of read: every call is billed per input token. |
