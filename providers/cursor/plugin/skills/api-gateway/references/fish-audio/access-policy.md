# Fish Audio access policy

An access policy limits which endpoints Fish Audio connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/fish-audio#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Fish Audio: its 37 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create fish-audio --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v1/agent/background-sounds"},
    {"method": "GET", "path": "v1/agent/llm-models"},
    {"method": "GET", "path": "v1/agent/sessions"},
    {"method": "GET", "path": "v1/agent/sessions/{id}"},
    {"method": "GET", "path": "v1/agent/sessions/{id}/recording"},
    {"method": "GET", "path": "v1/agent/agents/{id}/test-batches"},
    {"method": "GET", "path": "v1/agent/agents/{id}/test-batches/{id}"},
    {"method": "GET", "path": "v1/agent/agents/{id}/test-tools"},
    {"method": "GET", "path": "v1/agent/test-folders"},
    {"method": "GET", "path": "v1/agent/test-runs"},
    {"method": "GET", "path": "v1/agent/test-runs/{id}"},
    {"method": "GET", "path": "v1/agent/test-settings"},
    {"method": "GET", "path": "v1/agent/tests"},
    {"method": "GET", "path": "v1/agent/tests/{id}"},
    {"method": "GET", "path": "v1/agent/tools"},
    {"method": "GET", "path": "v1/agent/tools/{id}/agents"},
    {"method": "GET", "path": "v1/agent/agents"},
    {"method": "GET", "path": "v1/agent/agents/{id}"},
    {"method": "GET", "path": "v1/agent/agents/{id}/versions"},
    {"method": "GET", "path": "v1/agent/agents/{id}/widget"},
    {"method": "GET", "path": "v1/audit-logs"},
    {"method": "GET", "path": "v1/agent/knowledge-folders"},
    {"method": "GET", "path": "v1/agent/knowledge-sources"},
    {"method": "GET", "path": "v1/agent/knowledge-sources/{id}"},
    {"method": "GET", "path": "v1/agent/knowledge-sources/{id}/agents"},
    {"method": "GET", "path": "model"},
    {"method": "GET", "path": "model/{id}"},
    {"method": "GET", "path": "v1/agent/available-phone-numbers"},
    {"method": "GET", "path": "v1/agent/phone-numbers"},
    {"method": "GET", "path": "v1/agent/phone-numbers/{id}"},
    {"method": "GET", "path": "v1/pronunciation-dictionaries"},
    {"method": "GET", "path": "v1/pronunciation-dictionaries/{id}"},
    {"method": "GET", "path": "v1/pronunciation-dictionaries/{id}/versions"},
    {"method": "GET", "path": "v1/pronunciation-dictionaries/{id}/versions/{id}"},
    {"method": "GET", "path": "v1/pronunciation-dictionaries/{id}/versions/{id}/compare"},
    {"method": "GET", "path": "wallet/{id}/api-credit"},
    {"method": "GET", "path": "wallet/{id}/package"}
  ],
  "deny": []
}
```

## Endpoints

The Fish Audio endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | v1/agent/background-sounds | read | agent background sounds | List Background Sounds. |
| POST | v1/agent/background-sounds | write | agent background sounds | Create Background Sound. |
| DELETE | v1/agent/background-sounds/{id} | write | agent background sounds | Delete Background Sound. |
| GET | v1/agent/llm-models | read | agent llm models | List LLM Models. |
| GET | v1/agent/sessions | read | agent sessions | List Agent Sessions. |
| POST | v1/agent/sessions | write | agent sessions | Create Agent Session. |
| GET | v1/agent/sessions/{id} | read | agent sessions | Get Agent Session. |
| POST | v1/agent/sessions/{id}/end | write | agent sessions | End Agent Session. |
| GET | v1/agent/sessions/{id}/recording | read | agent sessions | Get Agent Session Recording. Returns the session’s audio recording. |
| GET | v1/agent/agents/{id}/test-batches | read | agent tests | List Test Batches. |
| GET | v1/agent/agents/{id}/test-batches/{id} | read | agent tests | Get Test Batch. |
| PATCH | v1/agent/agents/{id}/test-batches/{id} | write | agent tests | Update Test Batch. |
| POST | v1/agent/agents/{id}/test-batches/{id}/cancel | write | agent tests | Cancel Test Batch. |
| GET | v1/agent/agents/{id}/test-tools | read | agent tests | List Test Tools. |
| POST | v1/agent/agents/{id}/tests/run | write | agent tests | Run Tests. |
| DELETE | v1/agent/agents/{id}/tests/{id} | write | agent tests | Detach Test. |
| PUT | v1/agent/agents/{id}/tests/{id} | write | agent tests | Attach Test. |
| GET | v1/agent/test-folders | read | agent tests | List Test Folders. |
| POST | v1/agent/test-folders | write | agent tests | Create Test Folder. |
| DELETE | v1/agent/test-folders/{id} | write | agent tests | Delete Test Folder. |
| PATCH | v1/agent/test-folders/{id} | write | agent tests | Rename Test Folder. |
| GET | v1/agent/test-runs | read | agent tests | List Test Runs. |
| GET | v1/agent/test-runs/{id} | read | agent tests | Get Test Run. |
| GET | v1/agent/test-settings | read | agent tests | Get Test Settings. |
| PATCH | v1/agent/test-settings | write | agent tests | Update Test Settings. |
| GET | v1/agent/tests | read | agent tests | List Tests. |
| POST | v1/agent/tests | write | agent tests | Create Test. |
| DELETE | v1/agent/tests/{id} | write | agent tests | Delete Test. |
| GET | v1/agent/tests/{id} | read | agent tests | Get Test. |
| PATCH | v1/agent/tests/{id} | write | agent tests | Update Test. |
| GET | v1/agent/tools | read | agent tools | List Tools. |
| POST | v1/agent/tools | write | agent tools | Create Tool. |
| DELETE | v1/agent/tools/{id} | write | agent tools | Delete Tool. |
| GET | v1/agent/tools/{id} | write | agent tools | Get Tool. Kept out of read: returns the tool’s custom header values, which can carry credentials. |
| PATCH | v1/agent/tools/{id} | write | agent tools | Update Tool. |
| GET | v1/agent/tools/{id}/agents | read | agent tools | List Agents Using Tool. |
| DELETE | v1/agent/tools/{id}/signing-secret | write | agent tools | Disable Tool Signing. |
| DELETE | v1/agent/tools/{id}/signing-secret/previous | write | agent tools | Revoke Previous Tool Signing Secret. |
| POST | v1/agent/tools/{id}/signing-secret/rotate | write | agent tools | Rotate Tool Signing Secret. |
| GET | v1/agent/agents | read | agents | List Agents. |
| POST | v1/agent/agents | write | agents | Create Agent. |
| DELETE | v1/agent/agents/{id} | write | agents | Delete Agent. |
| GET | v1/agent/agents/{id} | read | agents | Get Agent. |
| PATCH | v1/agent/agents/{id} | write | agents | Update Agent. |
| GET | v1/agent/agents/{id}/config | write | agents | Get Draft Config. Kept out of read: returns the custom headers set on the agent’s LLM endpoint and transfer destinations, which can carry credentials. |
| PATCH | v1/agent/agents/{id}/config | write | agents | Update Draft Config. |
| POST | v1/agent/agents/{id}/publish | write | agents | Publish Agent. |
| GET | v1/agent/agents/{id}/versions | read | agents | List Agent Versions. |
| GET | v1/agent/agents/{id}/versions/{id} | write | agents | Get Agent Version. Kept out of read: returns the custom headers set on the agent’s LLM endpoint and transfer destinations, which can carry credentials. |
| GET | v1/agent/agents/{id}/widget | read | agents | Get Widget Config. |
| GET | v1/audit-logs | read | audit logs | List audit events. |
| GET | v1/agent/knowledge-folders | read | knowledge folders | List Knowledge Folders. |
| POST | v1/agent/knowledge-folders | write | knowledge folders | Create Knowledge Folder. |
| DELETE | v1/agent/knowledge-folders/{id} | write | knowledge folders | Delete Knowledge Folder. |
| PATCH | v1/agent/knowledge-folders/{id} | write | knowledge folders | Rename Knowledge Folder. |
| GET | v1/agent/knowledge-sources | read | knowledge sources | List Knowledge Sources. |
| POST | v1/agent/knowledge-sources | write | knowledge sources | Create Knowledge Source. |
| DELETE | v1/agent/knowledge-sources/{id} | write | knowledge sources | Delete Knowledge Source. |
| GET | v1/agent/knowledge-sources/{id} | read | knowledge sources | Get Knowledge Source. |
| PATCH | v1/agent/knowledge-sources/{id} | write | knowledge sources | Update Knowledge Source. |
| GET | v1/agent/knowledge-sources/{id}/agents | read | knowledge sources | List Agents Using Knowledge Source. |
| GET | model | read | model | List Models. |
| POST | model | write | model | Create Model for Users via API. |
| DELETE | model/{id} | write | model | Delete Model. |
| GET | model/{id} | read | model | Get Model. |
| PATCH | model/{id} | write | model | Update Model. |
| POST | apikey/revoke | write | openapi | Revoke publicly exposed API keys. |
| POST | v1/asr | write | openapi v1 | Speech to Text. Billed per use. |
| POST | v1/audio/infill | write | openapi v1 | Audio Infill. Billed per use. |
| POST | v1/tts | write | openapi v1 | Text to Speech. Billed per use. |
| GET | v1/tts/live/with-timestamp | write | openapi v1 | Text to Speech Live with Timestamps (WebSocket). Kept out of read: opens a WebSocket that generates billed speech. |
| POST | v1/tts/stream/with-timestamp | write | openapi v1 | Text to Speech Stream with Timestamps. Billed per use. |
| POST | v1/voice-design | write | openapi v1 | Voice Design. Billed per use. |
| POST | v1/agent/phone-calls | write | phone calls | Create Phone Call. |
| GET | v1/agent/available-phone-numbers | read | phone numbers | Search Available Phone Numbers. |
| GET | v1/agent/phone-numbers | read | phone numbers | List Phone Numbers. |
| POST | v1/agent/phone-numbers | write | phone numbers | Purchase or Import Phone Number. |
| DELETE | v1/agent/phone-numbers/{id} | write | phone numbers | Release Phone Number. |
| GET | v1/agent/phone-numbers/{id} | read | phone numbers | Get Phone Number. |
| PATCH | v1/agent/phone-numbers/{id} | write | phone numbers | Update Phone Number. |
| PUT | v1/agent/phone-numbers/{id}/sip-config | write | phone numbers | Update SIP Number Config. |
| GET | v1/pronunciation-dictionaries | read | pronunciation dictionaries | List pronunciation dictionaries. |
| POST | v1/pronunciation-dictionaries | write | pronunciation dictionaries | Create a pronunciation dictionary. |
| DELETE | v1/pronunciation-dictionaries/{id} | write | pronunciation dictionaries | Delete (archive) a pronunciation dictionary. |
| GET | v1/pronunciation-dictionaries/{id} | read | pronunciation dictionaries | Get a pronunciation dictionary. |
| PATCH | v1/pronunciation-dictionaries/{id} | write | pronunciation dictionaries | Update a pronunciation dictionary. |
| GET | v1/pronunciation-dictionaries/{id}/versions | read | pronunciation dictionaries | List versions. |
| POST | v1/pronunciation-dictionaries/{id}/versions | write | pronunciation dictionaries | Publish a version. |
| DELETE | v1/pronunciation-dictionaries/{id}/versions/{id} | write | pronunciation dictionaries | Delete (archive) a version. |
| GET | v1/pronunciation-dictionaries/{id}/versions/{id} | read | pronunciation dictionaries | Get a version. |
| GET | v1/pronunciation-dictionaries/{id}/versions/{id}/compare | read | pronunciation dictionaries | Compare two versions. |
| GET | wallet/{id}/api-credit | read | wallet | Get API Credit. |
| GET | wallet/{id}/package | read | wallet | Get User Package. |
