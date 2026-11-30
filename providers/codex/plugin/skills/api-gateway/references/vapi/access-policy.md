# Vapi access policy

An access policy limits which endpoints Vapi connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/vapi#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Vapi: its 59 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create vapi --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "POST", "path": "analytics"},
    {"method": "GET", "path": "assistant"},
    {"method": "GET", "path": "assistant/{id}"},
    {"method": "GET", "path": "reporting/board"},
    {"method": "GET", "path": "reporting/board/default/metrics-overview"},
    {"method": "GET", "path": "reporting/board/{id}"},
    {"method": "GET", "path": "call/{id}/assistant-recording"},
    {"method": "GET", "path": "call/{id}/call-logs"},
    {"method": "GET", "path": "call/{id}/customer-recording"},
    {"method": "GET", "path": "call/{id}/mono-recording"},
    {"method": "GET", "path": "call/{id}/pcap"},
    {"method": "GET", "path": "call/{id}/stereo-recording"},
    {"method": "GET", "path": "call/{id}/video-recording"},
    {"method": "GET", "path": "campaign"},
    {"method": "GET", "path": "campaign/{id}"},
    {"method": "GET", "path": "v2/campaign"},
    {"method": "GET", "path": "v2/campaign/{id}"},
    {"method": "GET", "path": "v2/campaign/{id}/contacts"},
    {"method": "GET", "path": "chat"},
    {"method": "GET", "path": "chat/{id}"},
    {"method": "GET", "path": "eval"},
    {"method": "GET", "path": "eval/run"},
    {"method": "GET", "path": "eval/run/{id}"},
    {"method": "GET", "path": "eval/{id}"},
    {"method": "GET", "path": "file"},
    {"method": "GET", "path": "file/{id}"},
    {"method": "GET", "path": "reporting/insight"},
    {"method": "POST", "path": "reporting/insight/preview"},
    {"method": "GET", "path": "reporting/insight/{id}"},
    {"method": "GET", "path": "v2/knowledge-base"},
    {"method": "GET", "path": "v2/knowledge-base/{id}"},
    {"method": "GET", "path": "v2/knowledge-base/{id}/file"},
    {"method": "GET", "path": "observability/scorecard"},
    {"method": "GET", "path": "observability/scorecard/{id}"},
    {"method": "GET", "path": "provider/{id}/{id}"},
    {"method": "GET", "path": "provider/{id}/{id}/{id}"},
    {"method": "GET", "path": "eval/simulation/personality"},
    {"method": "GET", "path": "eval/simulation/personality/{id}"},
    {"method": "GET", "path": "eval/simulation/run"},
    {"method": "GET", "path": "eval/simulation/run/{id}"},
    {"method": "GET", "path": "eval/simulation/run/{id}/item"},
    {"method": "GET", "path": "eval/simulation/run/{id}/item/{id}"},
    {"method": "GET", "path": "eval/simulation/scenario"},
    {"method": "GET", "path": "eval/simulation/scenario/{id}"},
    {"method": "GET", "path": "eval/simulation/suite"},
    {"method": "GET", "path": "eval/simulation/suite/{id}"},
    {"method": "GET", "path": "eval/simulation"},
    {"method": "GET", "path": "eval/simulation/concurrency"},
    {"method": "GET", "path": "eval/simulation/{id}"},
    {"method": "GET", "path": "squad"},
    {"method": "GET", "path": "squad/{id}"},
    {"method": "GET", "path": "structured-output"},
    {"method": "GET", "path": "structured-output/{id}"},
    {"method": "GET", "path": "tool"},
    {"method": "GET", "path": "tool/{id}"},
    {"method": "GET", "path": "traffic-allocations"},
    {"method": "GET", "path": "traffic-allocations/latest"},
    {"method": "GET", "path": "traffic-allocations/metrics"},
    {"method": "GET", "path": "traffic-allocations/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The Vapi endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | analytics | read | analytics | Run analytics queries. |
| GET | assistant | read | assistants | List Assistants. The response includes any server headers the user configured, which can carry an Authorization value. |
| POST | assistant | write | assistants | Create Assistant. |
| GET | assistant/{id} | read | assistants | Get Assistant. The response includes any server headers the user configured, which can carry an Authorization value. |
| PATCH | assistant/{id} | write | assistants | Update Assistant. |
| DELETE | assistant/{id} | write | assistants | Delete Assistant. |
| GET | reporting/board | read | board | Get Boards. |
| POST | reporting/board | write | board | Create Board. |
| GET | reporting/board/default/metrics-overview | read | board | Get Default Metrics Overview Board. |
| GET | reporting/board/{id} | read | board | Get Board. |
| PATCH | reporting/board/{id} | write | board | Update Board. |
| DELETE | reporting/board/{id} | write | board | Delete Board. |
| GET | call | write | calls | List Calls. Kept out of read: a live call returns its monitor listen and control URLs, which can listen to and steer the call. |
| POST | call | write | calls | Create Call. |
| GET | call/{id} | write | calls | Get Call. Kept out of read: a live call returns its monitor listen and control URLs, which can listen to and steer the call. |
| PATCH | call/{id} | write | calls | Update Call. |
| DELETE | call/{id} | write | calls | Delete Call. |
| GET | call/{id}/assistant-recording | read | calls | Download Call Assistant Recording. |
| GET | call/{id}/call-logs | read | calls | Download Call Logs. The logs can include the call’s transcript and the assistant’s server requests. |
| GET | call/{id}/customer-recording | read | calls | Download Call Customer Recording. |
| GET | call/{id}/mono-recording | read | calls | Download Call Mono Recording. |
| GET | call/{id}/pcap | read | calls | Download Call Packet Capture (pcap). The capture contains the call’s signaling and audio. |
| GET | call/{id}/stereo-recording | read | calls | Download Call Stereo Recording. |
| GET | call/{id}/video-recording | read | calls | Download Call Video Recording. |
| GET | campaign | read | campaigns | List Campaigns. |
| POST | campaign | write | campaigns | Create Campaign. |
| GET | campaign/{id} | read | campaigns | Get Campaign. |
| PATCH | campaign/{id} | write | campaigns | Update Campaign. |
| DELETE | campaign/{id} | write | campaigns | Delete Campaign. |
| GET | v2/campaign | read | campaigns | List Campaigns V2. |
| POST | v2/campaign | write | campaigns | Create Campaign V2. |
| GET | v2/campaign/{id} | read | campaigns | Get Campaign V2. |
| PATCH | v2/campaign/{id} | write | campaigns | Update Campaign. |
| DELETE | v2/campaign/{id} | write | campaigns | Delete Campaign. |
| GET | v2/campaign/{id}/contacts | read | campaigns | Get Campaign V2 Contacts. |
| GET | chat | read | chats | List Chats. |
| POST | chat | write | chats | Create Chat. |
| POST | chat/responses | write | chats | Create Chat (OpenAI Compatible). |
| GET | chat/{id} | read | chats | Get Chat. |
| DELETE | chat/{id} | write | chats | Delete Chat. |
| GET | eval | read | eval | List Evals. |
| POST | eval | write | eval | Create Eval. |
| GET | eval/run | read | eval | List Eval Runs. |
| POST | eval/run | write | eval | Create Eval Run. |
| GET | eval/run/{id} | read | eval | Get Eval Run. |
| DELETE | eval/run/{id} | write | eval | Delete Eval Run. |
| GET | eval/{id} | read | eval | Get Eval. |
| PATCH | eval/{id} | write | eval | Update Eval. |
| DELETE | eval/{id} | write | eval | Delete Eval. |
| GET | file | read | files | List Files. |
| POST | file | write | files | Upload File. |
| GET | file/{id} | read | files | Get File. |
| PATCH | file/{id} | write | files | Update File. |
| DELETE | file/{id} | write | files | Delete File. |
| GET | reporting/insight | read | insight | Get Insights. |
| POST | reporting/insight | write | insight | Create Insight. |
| POST | reporting/insight/preview | read | insight | Preview Insight. |
| GET | reporting/insight/{id} | read | insight | Get Insight. |
| PATCH | reporting/insight/{id} | write | insight | Update Insight. |
| DELETE | reporting/insight/{id} | write | insight | Delete Insight. |
| POST | reporting/insight/{id}/run | write | insight | Run Insight. |
| GET | v2/knowledge-base | read | knowledge bases v2 | List Knowledge Bases V2. |
| POST | v2/knowledge-base | write | knowledge bases v2 | Create a Knowledge Base V2. |
| GET | v2/knowledge-base/{id} | read | knowledge bases v2 | Get a Knowledge Base V2. |
| PATCH | v2/knowledge-base/{id} | write | knowledge bases v2 | Update a Knowledge Base V2. |
| DELETE | v2/knowledge-base/{id} | write | knowledge bases v2 | Delete a Knowledge Base V2. |
| GET | v2/knowledge-base/{id}/file | read | knowledge bases v2 | List files in a Knowledge Base V2. |
| POST | v2/knowledge-base/{id}/file | write | knowledge bases v2 | Attach and ingest a file. |
| DELETE | v2/knowledge-base/{id}/file/{id} | write | knowledge bases v2 | Detach a file. |
| POST | v2/knowledge-base/{id}/file/{id}/retry | write | knowledge bases v2 | Retry indexing a failed file. |
| GET | observability/scorecard | read | observability/scorecard | List Scorecards. |
| POST | observability/scorecard | write | observability/scorecard | Create Scorecard. |
| GET | observability/scorecard/{id} | read | observability/scorecard | Get Scorecard. |
| PATCH | observability/scorecard/{id} | write | observability/scorecard | Update Scorecard. |
| DELETE | observability/scorecard/{id} | write | observability/scorecard | Delete Scorecard. |
| GET | phone-number | write | phone numbers | List Phone Numbers. Kept out of read: Twilio numbers return the Twilio auth token and API secret. |
| POST | phone-number | write | phone numbers | Create Phone Number. |
| GET | phone-number/{id} | write | phone numbers | Get Phone Number. Kept out of read: Twilio numbers return the Twilio auth token and API secret. |
| PATCH | phone-number/{id} | write | phone numbers | Update Phone Number. |
| DELETE | phone-number/{id} | write | phone numbers | Delete Phone Number. |
| GET | v2/phone-number | write | phone numbers | List Phone Numbers (v2). Kept out of read: Twilio numbers return the Twilio auth token and API secret. |
| GET | provider/{id}/{id} | read | provider resources | List Provider Resources. |
| POST | provider/{id}/{id} | write | provider resources | Create Provider Resource. |
| GET | provider/{id}/{id}/{id} | read | provider resources | Get Provider Resource. |
| PATCH | provider/{id}/{id}/{id} | write | provider resources | Update Provider Resource. |
| DELETE | provider/{id}/{id}/{id} | write | provider resources | Delete Provider Resource. |
| GET | session | write | sessions | List Sessions. Kept out of read: a session’s phone number returns the Twilio auth token and API secret. |
| POST | session | write | sessions | Create Session. |
| GET | session/{id} | write | sessions | Get Session. Kept out of read: a session’s phone number returns the Twilio auth token and API secret. |
| PATCH | session/{id} | write | sessions | Update Session. |
| DELETE | session/{id} | write | sessions | Delete Session. |
| GET | eval/simulation/personality | read | simulation personalities | List Personalities. |
| POST | eval/simulation/personality | write | simulation personalities | Create Personality. |
| GET | eval/simulation/personality/{id} | read | simulation personalities | Get Personality. |
| PATCH | eval/simulation/personality/{id} | write | simulation personalities | Update Personality. |
| DELETE | eval/simulation/personality/{id} | write | simulation personalities | Delete Personality. |
| GET | eval/simulation/run | read | simulation runs | List Simulation Runs. |
| POST | eval/simulation/run | write | simulation runs | Create Simulation Run. |
| GET | eval/simulation/run/{id} | read | simulation runs | Get Simulation Run. |
| PATCH | eval/simulation/run/{id} | write | simulation runs | Cancel Simulation Run. |
| GET | eval/simulation/run/{id}/item | read | simulation runs | List Simulation Run Items. |
| GET | eval/simulation/run/{id}/item/{id} | read | simulation runs | Get Simulation Run Item. |
| PATCH | eval/simulation/run/{id}/item/{id} | write | simulation runs | Cancel Simulation Run Item. |
| POST | eval/simulation/run/{id}/item/{id}/generate | write | simulation runs | Generate Improvement Suggestions. |
| GET | eval/simulation/scenario | read | simulation scenarios | List Scenarios. |
| POST | eval/simulation/scenario | write | simulation scenarios | Create Scenario. |
| GET | eval/simulation/scenario/{id} | read | simulation scenarios | Get Scenario. |
| PATCH | eval/simulation/scenario/{id} | write | simulation scenarios | Update Scenario. |
| DELETE | eval/simulation/scenario/{id} | write | simulation scenarios | Delete Scenario. |
| POST | eval/simulation/onboarding/requirements | write | simulation suites | Draft simulation requirements. |
| POST | eval/simulation/onboarding/suite | write | simulation suites | Generate a simulation suite. |
| PATCH | eval/simulation/onboarding/suite/{id} | write | simulation suites | Edit a generated simulation suite. |
| GET | eval/simulation/suite | read | simulation suites | List Simulation Suites. |
| POST | eval/simulation/suite | write | simulation suites | Create Simulation Suite. |
| GET | eval/simulation/suite/{id} | read | simulation suites | Get Simulation Suite. |
| PATCH | eval/simulation/suite/{id} | write | simulation suites | Update Simulation Suite. |
| DELETE | eval/simulation/suite/{id} | write | simulation suites | Delete Simulation Suite. |
| POST | eval/simulation/suite/{id}/duplicate | write | simulation suites | Duplicate simulation suite. |
| GET | eval/simulation | read | simulations | List Simulations. |
| POST | eval/simulation | write | simulations | Create Simulation. |
| GET | eval/simulation/concurrency | read | simulations | Get Simulation Concurrency. |
| GET | eval/simulation/{id} | read | simulations | Get Simulation. |
| PATCH | eval/simulation/{id} | write | simulations | Update Simulation. |
| DELETE | eval/simulation/{id} | write | simulations | Delete Simulation. |
| GET | squad | read | squads | List Squads. The response includes any server headers the user configured, which can carry an Authorization value. |
| POST | squad | write | squads | Create Squad. |
| GET | squad/{id} | read | squads | Get Squad. The response includes any server headers the user configured, which can carry an Authorization value. |
| PATCH | squad/{id} | write | squads | Update Squad. |
| DELETE | squad/{id} | write | squads | Delete Squad. |
| GET | structured-output | read | structured outputs | List Structured Outputs. |
| POST | structured-output | write | structured outputs | Create Structured Output. |
| POST | structured-output/run | write | structured outputs | Run Structured Output. |
| GET | structured-output/{id} | read | structured outputs | Get Structured Output. |
| PATCH | structured-output/{id} | write | structured outputs | Update Structured Output. |
| DELETE | structured-output/{id} | write | structured outputs | Delete Structured Output. |
| GET | tool | read | tools | List Tools. The response includes any server headers the user configured, which can carry an Authorization value. |
| POST | tool | write | tools | Create Tool. |
| GET | tool/{id} | read | tools | Get Tool. The response includes any server headers the user configured, which can carry an Authorization value. |
| PATCH | tool/{id} | write | tools | Update Tool. |
| DELETE | tool/{id} | write | tools | Delete Tool. |
| GET | traffic-allocations | read | traffic allocations | List traffic allocations. |
| POST | traffic-allocations | write | traffic allocations | Create traffic allocation. |
| GET | traffic-allocations/latest | read | traffic allocations | Get latest traffic allocation. |
| GET | traffic-allocations/metrics | read | traffic allocations | Get traffic split metrics. |
| GET | traffic-allocations/{id} | read | traffic allocations | Get traffic allocation. |
