# Loops access policy

An access policy limits which endpoints Loops connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/loops#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Loops: its 38 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create loops --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "api/v1/api-key"},
    {"method": "GET", "path": "api/v1/audience-segments"},
    {"method": "GET", "path": "api/v1/audience-segments/{id}"},
    {"method": "GET", "path": "api/v1/campaign-groups"},
    {"method": "GET", "path": "api/v1/campaign-groups/{id}"},
    {"method": "GET", "path": "api/v1/campaigns"},
    {"method": "GET", "path": "api/v1/campaigns/{id}"},
    {"method": "GET", "path": "api/v1/campaigns/{id}/metrics"},
    {"method": "GET", "path": "api/v1/components"},
    {"method": "GET", "path": "api/v1/components/{id}"},
    {"method": "GET", "path": "api/v1/dedicated-sending-ips"},
    {"method": "GET", "path": "api/v1/contacts/properties"},
    {"method": "GET", "path": "api/v1/contacts/find"},
    {"method": "GET", "path": "api/v1/contacts/suppression"},
    {"method": "GET", "path": "api/v1/email-messages/{id}"},
    {"method": "GET", "path": "api/v1/email-messages/{id}/guardian"},
    {"method": "POST", "path": "api/v1/email-messages/{id}/render"},
    {"method": "GET", "path": "api/v1/event-patterns"},
    {"method": "GET", "path": "api/v1/event-patterns/by-name/{id}"},
    {"method": "GET", "path": "api/v1/event-patterns/{id}"},
    {"method": "GET", "path": "api/v1/footers"},
    {"method": "GET", "path": "api/v1/footers/{id}"},
    {"method": "GET", "path": "api/v1/footers/{id}/variants/{id}"},
    {"method": "GET", "path": "api/v1/lists"},
    {"method": "GET", "path": "api/v1/themes"},
    {"method": "GET", "path": "api/v1/themes/{id}"},
    {"method": "GET", "path": "api/v1/transactional"},
    {"method": "GET", "path": "api/v1/transactional-emails"},
    {"method": "GET", "path": "api/v1/transactional-emails/{id}"},
    {"method": "GET", "path": "api/v1/transactional-emails/{id}/metrics"},
    {"method": "GET", "path": "api/v1/transactional-groups"},
    {"method": "GET", "path": "api/v1/transactional-groups/{id}"},
    {"method": "GET", "path": "api/v1/workflow-groups"},
    {"method": "GET", "path": "api/v1/workflow-groups/{id}"},
    {"method": "GET", "path": "api/v1/workflows/{id}/nodes/{id}"},
    {"method": "GET", "path": "api/v1/workflows/{id}/nodes/{id}/metrics"},
    {"method": "GET", "path": "api/v1/workflows"},
    {"method": "GET", "path": "api/v1/workflows/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The Loops endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | api/v1/api-key | read | api key | Test the API key and get its team name. |
| GET | api/v1/audience-segments | read | audience segments | List audience segments. |
| POST | api/v1/audience-segments | write | audience segments | Create an audience segment. |
| GET | api/v1/audience-segments/{id} | read | audience segments | Get an audience segment. |
| GET | api/v1/campaign-groups | read | campaign groups | List campaign groups. |
| POST | api/v1/campaign-groups | write | campaign groups | Create a campaign group. |
| GET | api/v1/campaign-groups/{id} | read | campaign groups | Get a campaign group. |
| POST | api/v1/campaign-groups/{id} | write | campaign groups | Update a campaign group. |
| GET | api/v1/campaigns | read | campaigns | List campaigns. |
| POST | api/v1/campaigns | write | campaigns | Create a campaign. |
| GET | api/v1/campaigns/{id} | read | campaigns | Get a campaign. |
| POST | api/v1/campaigns/{id} | write | campaigns | Update a campaign. |
| GET | api/v1/campaigns/{id}/metrics | read | campaigns | Get campaign metrics. |
| GET | api/v1/components | read | components | List components. |
| POST | api/v1/components | write | components | Create a component. |
| GET | api/v1/components/{id} | read | components | Get a component. |
| POST | api/v1/components/{id} | write | components | Update a component. |
| GET | api/v1/dedicated-sending-ips | read | configuration | List dedicated sending IP addresses. |
| GET | api/v1/contacts/properties | read | contact properties | List contact properties. |
| POST | api/v1/contacts/properties | write | contact properties | Create a contact property. |
| POST | api/v1/contacts/create | write | contacts | Create a contact. |
| POST | api/v1/contacts/delete | write | contacts | Delete a contact. |
| GET | api/v1/contacts/find | read | contacts | Find a contact. |
| GET | api/v1/contacts/suppression | read | contacts | Get suppression status for a contact. |
| DELETE | api/v1/contacts/suppression | write | contacts | Remove a contact from suppression list. |
| PUT | api/v1/contacts/update | write | contacts | Update a contact. |
| GET | api/v1/email-messages/{id} | read | email messages | Get an email message. |
| POST | api/v1/email-messages/{id} | write | email messages | Update an email message. |
| GET | api/v1/email-messages/{id}/guardian | read | email messages | Run Guardian checks on an email message. |
| POST | api/v1/email-messages/{id}/preview | write | email messages | Send a preview of an email message. |
| POST | api/v1/email-messages/{id}/render | read | email messages | Render an email message as HTML. |
| GET | api/v1/event-patterns | read | event patterns | List event patterns. |
| GET | api/v1/event-patterns/by-name/{id} | read | event patterns | Get an event pattern by name. |
| GET | api/v1/event-patterns/{id} | read | event patterns | Get an event pattern by ID. |
| POST | api/v1/events/send | write | events | Send an event. |
| GET | api/v1/footers | read | footers | List footers. |
| POST | api/v1/footers | write | footers | Create a footer. |
| GET | api/v1/footers/{id} | read | footers | Get a footer. |
| POST | api/v1/footers/{id} | write | footers | Update a footer. |
| DELETE | api/v1/footers/{id} | write | footers | Delete a footer. |
| POST | api/v1/footers/{id}/set-default | write | footers | Set the default footer. |
| GET | api/v1/footers/{id}/variants/{id} | read | footers | Get a footer variant. |
| POST | api/v1/footers/{id}/variants/{id} | write | footers | Update a footer variant. |
| POST | api/v1/footers/{id}/variants/{id}/publish | write | footers | Publish a footer variant. |
| GET | api/v1/lists | read | mailing lists | List mailing lists. |
| GET | api/v1/themes | read | themes | List themes. |
| POST | api/v1/themes | write | themes | Create a theme. |
| GET | api/v1/themes/{id} | read | themes | Get a theme. |
| POST | api/v1/themes/{id} | write | themes | Update a theme. |
| GET | api/v1/transactional | read | transactional emails | List transactional emails (legacy). |
| POST | api/v1/transactional | write | transactional emails | Send a transactional email. |
| GET | api/v1/transactional-emails | read | transactional emails | List transactional emails. |
| POST | api/v1/transactional-emails | write | transactional emails | Create a transactional email. |
| GET | api/v1/transactional-emails/{id} | read | transactional emails | Get a transactional email. |
| POST | api/v1/transactional-emails/{id} | write | transactional emails | Update a transactional email. |
| POST | api/v1/transactional-emails/{id}/draft | write | transactional emails | Ensure a draft email message. |
| GET | api/v1/transactional-emails/{id}/metrics | read | transactional emails | Get transactional email metrics. |
| POST | api/v1/transactional-emails/{id}/publish | write | transactional emails | Publish a transactional email draft. |
| GET | api/v1/transactional-groups | read | transactional groups | List transactional groups. |
| POST | api/v1/transactional-groups | write | transactional groups | Create a transactional group. |
| GET | api/v1/transactional-groups/{id} | read | transactional groups | Get a transactional group. |
| POST | api/v1/transactional-groups/{id} | write | transactional groups | Update a transactional group. |
| POST | api/v1/uploads | write | uploads | Create an upload. |
| POST | api/v1/uploads/{id}/complete | write | uploads | Complete an upload. |
| GET | api/v1/workflow-groups | read | workflow groups | List workflow groups. |
| POST | api/v1/workflow-groups | write | workflow groups | Create a workflow group. |
| GET | api/v1/workflow-groups/{id} | read | workflow groups | Get a workflow group. |
| POST | api/v1/workflow-groups/{id} | write | workflow groups | Update a workflow group. |
| POST | api/v1/workflows/{id}/nodes | write | workflow nodes | Create a workflow node. |
| GET | api/v1/workflows/{id}/nodes/{id} | read | workflow nodes | Get a workflow node. |
| POST | api/v1/workflows/{id}/nodes/{id} | write | workflow nodes | Update a workflow node. |
| DELETE | api/v1/workflows/{id}/nodes/{id} | write | workflow nodes | Delete a workflow node. |
| POST | api/v1/workflows/{id}/nodes/{id}/add-branch | write | workflow nodes | Add a branch. |
| GET | api/v1/workflows/{id}/nodes/{id}/metrics | read | workflow nodes | Get workflow node metrics. |
| DELETE | api/v1/workflows/{id}/nodes/{id}/recursive | write | workflow nodes | Delete workflow nodes recursively. |
| POST | api/v1/workflows/{id}/nodes/{id}/reroute | write | workflow nodes | Reroute a node connection. |
| GET | api/v1/workflows | read | workflows | List workflows. |
| POST | api/v1/workflows | write | workflows | Create a workflow. |
| GET | api/v1/workflows/{id} | read | workflows | Get a workflow. |
| POST | api/v1/workflows/{id} | write | workflows | Update a workflow. |
| DELETE | api/v1/workflows/{id} | write | workflows | Delete a workflow. |
| POST | api/v1/workflows/{id}/mailing-list | write | workflows | Change workflow mailing list. |
