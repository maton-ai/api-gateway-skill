# HeyGen access policy

An access policy limits which endpoints HeyGen connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/heygen#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for HeyGen: its 98 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create heygen --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "GET", "path": "v3/api_keys/self"},
    {"method": "GET", "path": "v3/requests"},
    {"method": "GET", "path": "v3/usage"},
    {"method": "GET", "path": "v3/usage/errors"},
    {"method": "GET", "path": "v3/usage/jobs"},
    {"method": "GET", "path": "v3/users/me"},
    {"method": "GET", "path": "v3/assets"},
    {"method": "GET", "path": "v3/assets/search"},
    {"method": "GET", "path": "v3/assets/{id}"},
    {"method": "GET", "path": "v3/assets/{id}/parts"},
    {"method": "GET", "path": "v3/folders/{id}"},
    {"method": "GET", "path": "v3/audio/music/{id}"},
    {"method": "GET", "path": "v3/audio/sounds"},
    {"method": "GET", "path": "v3/audio/stems/{id}"},
    {"method": "GET", "path": "v3/audio/transcriptions/{id}"},
    {"method": "GET", "path": "v3/audit-logs"},
    {"method": "GET", "path": "v3/avatars"},
    {"method": "GET", "path": "v3/avatars/look-templates"},
    {"method": "GET", "path": "v3/avatars/looks"},
    {"method": "GET", "path": "v3/avatars/looks/{id}"},
    {"method": "GET", "path": "v3/avatars/{id}"},
    {"method": "GET", "path": "v3/assets/batches/{id}"},
    {"method": "GET", "path": "v3/assets/statuses"},
    {"method": "GET", "path": "v3/lipsyncs/batches/{id}"},
    {"method": "GET", "path": "v3/lipsyncs/statuses"},
    {"method": "GET", "path": "v3/video-translations/batches/{id}"},
    {"method": "GET", "path": "v3/video-translations/statuses"},
    {"method": "GET", "path": "v3/videos/batches/{id}"},
    {"method": "GET", "path": "v3/videos/statuses"},
    {"method": "GET", "path": "v3/brand-glossaries"},
    {"method": "GET", "path": "v3/brand-glossaries/{id}"},
    {"method": "GET", "path": "v3/brand-kits"},
    {"method": "GET", "path": "v3/brand-kits/{id}"},
    {"method": "GET", "path": "v3/custom-agents"},
    {"method": "GET", "path": "v3/custom-agents/videos/{id}"},
    {"method": "GET", "path": "v3/custom-agents/{id}"},
    {"method": "GET", "path": "v3/hyperframes/renders"},
    {"method": "GET", "path": "v3/hyperframes/renders/{id}"},
    {"method": "GET", "path": "v3/hyperframes/results/speech/{id}/file"},
    {"method": "GET", "path": "v3/images/{id}"},
    {"method": "GET", "path": "v3/models/images/{id}"},
    {"method": "GET", "path": "v3/image-upscales/{id}"},
    {"method": "GET", "path": "v3/podcasts"},
    {"method": "GET", "path": "v3/podcasts/{id}"},
    {"method": "GET", "path": "v3/templates"},
    {"method": "GET", "path": "v3/templates/{id}"},
    {"method": "GET", "path": "v1/user/me"},
    {"method": "GET", "path": "v3/models/videos/{id}"},
    {"method": "GET", "path": "v3/videos"},
    {"method": "GET", "path": "v3/videos/voice-capabilities"},
    {"method": "GET", "path": "v3/videos/{id}"},
    {"method": "GET", "path": "v3/videos/{id}/scenes"},
    {"method": "GET", "path": "v3/video-agents"},
    {"method": "GET", "path": "v3/video-agents/styles"},
    {"method": "GET", "path": "v3/video-agents/{id}"},
    {"method": "GET", "path": "v3/video-agents/{id}/resources/{id}"},
    {"method": "GET", "path": "v3/video-agents/{id}/videos"},
    {"method": "GET", "path": "v3/ai-clipping"},
    {"method": "GET", "path": "v3/ai-clipping/{id}"},
    {"method": "GET", "path": "v3/background-removals"},
    {"method": "GET", "path": "v3/background-removals/{id}"},
    {"method": "GET", "path": "v3/filler-word-removals/{id}"},
    {"method": "GET", "path": "v3/lipsyncs"},
    {"method": "GET", "path": "v3/lipsyncs/{id}"},
    {"method": "GET", "path": "v3/video-analyses/{id}"},
    {"method": "GET", "path": "v3/video-translations"},
    {"method": "GET", "path": "v3/video-translations/languages"},
    {"method": "GET", "path": "v3/video-translations/proofreads"},
    {"method": "GET", "path": "v3/video-translations/proofreads/{id}"},
    {"method": "GET", "path": "v3/video-translations/proofreads/{id}/srt"},
    {"method": "GET", "path": "v3/video-translations/{id}"},
    {"method": "GET", "path": "v3/video-generations/{id}"},
    {"method": "GET", "path": "v3/video-quality/comparisons/batches/{id}"},
    {"method": "GET", "path": "v3/video-quality/comparisons/{id}"},
    {"method": "GET", "path": "v2/video_translate/caption"},
    {"method": "GET", "path": "v2/video_translate/target_languages"},
    {"method": "GET", "path": "v3/video-upscales/{id}"},
    {"method": "GET", "path": "v2/videos"},
    {"method": "GET", "path": "v2/videos/{id}"},
    {"method": "GET", "path": "v3/models/audio/voices"},
    {"method": "GET", "path": "v3/models/audio/voices/languages"},
    {"method": "GET", "path": "v3/models/audio/voices/{id}"},
    {"method": "GET", "path": "v1/audio/voices"},
    {"method": "GET", "path": "v3/voices"},
    {"method": "GET", "path": "v3/voices/{id}"},
    {"method": "GET", "path": "v3/webhooks/deliveries"},
    {"method": "GET", "path": "v3/webhooks/event-types"},
    {"method": "GET", "path": "v3/webhooks/events"},
    {"method": "GET", "path": "v1/workflows"},
    {"method": "GET", "path": "v1/workflows/executions/{id}"},
    {"method": "GET", "path": "v3/workflow-runs"},
    {"method": "GET", "path": "v3/workflow-runs/{id}"},
    {"method": "GET", "path": "v3/workflow-runs/{id}/nodes"},
    {"method": "GET", "path": "v3/workflows"},
    {"method": "GET", "path": "v3/workflows/node-types"},
    {"method": "GET", "path": "v3/workflows/{id}"},
    {"method": "GET", "path": "v3/workflows/{id}/versions"},
    {"method": "GET", "path": "v3/workflows/{id}/versions/{id}"}
  ],
  "deny": []
}
```

## Endpoints

The HeyGen endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| GET | `v3/api_keys/self` | read | account and usage | Get the current API key’s name, status and scopes; no key value. |
| GET | `v3/requests` | read | account and usage | List API Requests. |
| GET | `v3/usage` | read | account and usage | Get API Key Usage. |
| GET | `v3/usage/errors` | read | account and usage | Get API Error Rates. |
| GET | `v3/usage/jobs` | read | account and usage | Get API Job Outcomes. |
| GET | `v3/users/me` | read | account and usage | Get Current User. |
| GET | `v3/assets` | read | assets and folders | List Assets. |
| POST | `v3/assets` | write | assets and folders | Upload Asset. |
| POST | `v3/assets/direct-uploads` | write | assets and folders | Create Asset Upload. |
| GET | `v3/assets/search` | read | assets and folders | Search assets (images and icons). |
| DELETE | `v3/assets/{id}` | write | assets and folders | Delete Asset. |
| GET | `v3/assets/{id}` | read | assets and folders | Get Asset. |
| POST | `v3/assets/{id}/complete` | write | assets and folders | Complete Asset Upload. |
| DELETE | `v3/assets/{id}/parts` | write | assets and folders | Abort Asset Upload Parts. |
| GET | `v3/assets/{id}/parts` | read | assets and folders | List Uploaded Asset Parts. |
| POST | `v3/assets/{id}/parts` | write | assets and folders | Get Asset Upload Part URLs. |
| POST | `v3/folders` | write | assets and folders | Create Folder. |
| GET | `v3/folders/{id}` | read | assets and folders | Get Folder. |
| POST | `v3/audio/analysis` | write | audio | Analyze Audio. |
| POST | `v3/audio/music` | write | audio | Create Music. |
| GET | `v3/audio/music/{id}` | read | audio | Get Music. |
| GET | `v3/audio/sounds` | read | audio | Search audio (music or sound effects). |
| POST | `v3/audio/stems` | write | audio | Separate Audio Stems. |
| GET | `v3/audio/stems/{id}` | read | audio | Get Audio Stems. |
| POST | `v3/audio/transcriptions` | write | audio | Create Transcription. |
| GET | `v3/audio/transcriptions/{id}` | read | audio | Get Transcription. |
| POST | `v3/models/audio/transcriptions` | write | audio | Create Model Transcription. |
| GET | `v3/audit-logs` | read | audit logs | List Audit Log Entries. |
| GET | `v3/avatars` | read | avatar | List Avatar Groups. |
| POST | `v3/avatars` | write | avatar | Create Avatar. |
| GET | `v3/avatars/look-templates` | read | avatar | List Look Templates. |
| GET | `v3/avatars/looks` | read | avatar | List Avatar Looks. |
| POST | `v3/avatars/looks` | write | avatar | Create Avatar Looks. |
| DELETE | `v3/avatars/looks/{id}` | write | avatar | Delete Avatar Look. |
| GET | `v3/avatars/looks/{id}` | read | avatar | Get Avatar Look. |
| PATCH | `v3/avatars/looks/{id}` | write | avatar | Update Avatar Look. |
| DELETE | `v3/avatars/{id}` | write | avatar | Delete Avatar Group. |
| GET | `v3/avatars/{id}` | read | avatar | Get Avatar Group. |
| PATCH | `v3/avatars/{id}` | write | avatar | Update Avatar Group. |
| POST | `v3/avatars/{id}/consent` | write | avatar | Create Avatar Consent. |
| POST | `v3/models/avatars` | write | avatar | Create Avatar 6 Video. |
| GET | `v3/assets/batches/{id}` | read | batches | Get Asset Batch. |
| POST | `v3/assets/complete/batches` | write | batches | Complete Asset Upload Batch. |
| POST | `v3/assets/direct-uploads/batches` | write | batches | Create Asset Upload Batch. |
| GET | `v3/assets/statuses` | read | batches | Bulk Asset Statuses. |
| POST | `v3/lipsyncs/batches` | write | batches | Create Lipsync Batch. |
| GET | `v3/lipsyncs/batches/{id}` | read | batches | Get Lipsync Batch. |
| GET | `v3/lipsyncs/statuses` | read | batches | Bulk Lipsync Statuses. |
| POST | `v3/video-translations/batches` | write | batches | Create Video Translation Batch. |
| GET | `v3/video-translations/batches/{id}` | read | batches | Get Video Translation Batch. |
| GET | `v3/video-translations/statuses` | read | batches | Bulk Video Translation Statuses. |
| POST | `v3/videos/batches` | write | batches | Create Video Batch. |
| GET | `v3/videos/batches/{id}` | read | batches | Get Video Batch. |
| GET | `v3/videos/statuses` | read | batches | Bulk Video Statuses. |
| GET | `v3/brand-glossaries` | read | brand | List Brand Glossaries. |
| POST | `v3/brand-glossaries` | write | brand | Create Brand Glossary. |
| DELETE | `v3/brand-glossaries/{id}` | write | brand | Delete Brand Glossary. |
| GET | `v3/brand-glossaries/{id}` | read | brand | Get Brand Glossary. |
| PATCH | `v3/brand-glossaries/{id}` | write | brand | Update Brand Glossary. |
| GET | `v3/brand-kits` | read | brand | List Brand Kits. |
| POST | `v3/brand-kits` | write | brand | Create Brand Kit. |
| DELETE | `v3/brand-kits/{id}` | write | brand | Delete Brand Kit. |
| GET | `v3/brand-kits/{id}` | read | brand | Get Brand Kit. |
| PATCH | `v3/brand-kits/{id}` | write | brand | Update Brand Kit. |
| GET | `v3/custom-agents` | read | custom agents | List Custom Agents. |
| GET | `v3/custom-agents/videos/{id}` | read | custom agents | Get Custom Agent Video Status. |
| POST | `v3/custom-agents/videos/{id}/edits` | write | custom agents | Edit Custom Agent Video. |
| GET | `v3/custom-agents/{id}` | read | custom agents | Get Custom Agent. |
| POST | `v3/custom-agents/{id}/videos` | write | custom agents | Create Custom Agent Video. |
| POST | `v3/feedback` | write | feedback | Send Feedback. |
| GET | `v3/hyperframes/renders` | read | hyperframes | List HyperFrames Renders. |
| POST | `v3/hyperframes/renders` | write | hyperframes | Create HyperFrames Render. |
| DELETE | `v3/hyperframes/renders/{id}` | write | hyperframes | Delete HyperFrames Render. |
| GET | `v3/hyperframes/renders/{id}` | read | hyperframes | Get HyperFrames Render. |
| GET | `v3/hyperframes/results/speech/{id}/file` | read | hyperframes | Download Speech Audio Again. |
| POST | `v3/images` | write | image | Create Image. |
| GET | `v3/images/{id}` | read | image | Get Image. |
| POST | `v3/models/images` | write | image | Create HeyGen Image. |
| GET | `v3/models/images/{id}` | read | image | Get HeyGen Image. |
| POST | `v3/image-upscales` | write | image upscale | Create Image Upscale. |
| GET | `v3/image-upscales/{id}` | read | image upscale | Get Image Upscale. |
| POST | `v3/models/conversations` | write | models | Create Conversation Video. |
| POST | `v3/video-remix` | write | models | Create Video Remix. |
| GET | `v3/podcasts` | read | podcasts | List Podcasts. |
| POST | `v3/podcasts` | write | podcasts | Create Podcast. |
| DELETE | `v3/podcasts/{id}` | write | podcasts | Delete Podcast. |
| GET | `v3/podcasts/{id}` | read | podcasts | Get Podcast. |
| GET | `v3/templates` | read | templates | List Templates. |
| POST | `v3/templates` | write | templates | Create Template from Video. |
| DELETE | `v3/templates/{id}` | write | templates | Delete Template. |
| GET | `v3/templates/{id}` | read | templates | Get Template. |
| PATCH | `v3/templates/{id}` | write | templates | Update Template. |
| POST | `v3/templates/{id}` | write | templates | Generate Video from Template. |
| PUT | `v3/templates/{id}/variables` | write | templates | Set Template Variables. |
| GET | `v1/user/me` | read | user | Get current user info, remaining credits, and billing. |
| POST | `v3/models/videos` | write | video | Create HeyGen Video. |
| GET | `v3/models/videos/{id}` | read | video | Get HeyGen Video. |
| GET | `v3/videos` | read | video | List Videos. |
| POST | `v3/videos` | write | video | Create Video. |
| GET | `v3/videos/voice-capabilities` | read | video | Get Video Voice Capabilities. |
| DELETE | `v3/videos/{id}` | write | video | Delete Video. |
| GET | `v3/videos/{id}` | read | video | Get Video. |
| POST | `v3/videos/{id}` | write | video | Edit Video. |
| POST | `v3/videos/{id}/deliveries` | write | video | Redeliver Video Files. |
| GET | `v3/videos/{id}/scenes` | read | video | Get Video Scenes. |
| POST | `v1/video_agent/generate` | write | video agent | Create a video from a prompt. |
| GET | `v3/video-agents` | read | video agent | List Video Agent Sessions. |
| POST | `v3/video-agents` | write | video agent | Create Video Agent Session. |
| GET | `v3/video-agents/styles` | read | video agent | List Video Agent Styles. |
| GET | `v3/video-agents/{id}` | read | video agent | Get Video Agent Session. |
| POST | `v3/video-agents/{id}` | write | video agent | Send Video Agent Message. |
| GET | `v3/video-agents/{id}/resources/{id}` | read | video agent | Get Session Resource. |
| POST | `v3/video-agents/{id}/stop` | write | video agent | Stop Video Agent Session. |
| GET | `v3/video-agents/{id}/videos` | read | video agent | List Session Videos. |
| GET | `v3/ai-clipping` | read | video editing | List AI Clipping. |
| POST | `v3/ai-clipping` | write | video editing | Create AI Clipping. |
| DELETE | `v3/ai-clipping/{id}` | write | video editing | Delete AI Clipping. |
| GET | `v3/ai-clipping/{id}` | read | video editing | Get AI Clipping. |
| GET | `v3/background-removals` | read | video editing | List Background Removals. |
| POST | `v3/background-removals` | write | video editing | Create Background Removal. |
| DELETE | `v3/background-removals/{id}` | write | video editing | Delete Background Removal. |
| GET | `v3/background-removals/{id}` | read | video editing | Get Background Removal. |
| POST | `v3/filler-word-removals` | write | video editing | Create Filler Word Removal. |
| GET | `v3/filler-word-removals/{id}` | read | video editing | Get Filler Word Removal. |
| GET | `v3/lipsyncs` | read | video editing | List Lipsyncs. |
| POST | `v3/lipsyncs` | write | video editing | Create Lipsync. |
| DELETE | `v3/lipsyncs/{id}` | write | video editing | Delete Lipsync. |
| GET | `v3/lipsyncs/{id}` | read | video editing | Get Lipsync. |
| PATCH | `v3/lipsyncs/{id}` | write | video editing | Update Lipsync. |
| POST | `v3/video-analyses` | write | video editing | Analyze Video. |
| GET | `v3/video-analyses/{id}` | read | video editing | Get Video Analysis. |
| GET | `v3/video-translations` | read | video editing | List Video Translations. |
| POST | `v3/video-translations` | write | video editing | Create Video Translation. |
| GET | `v3/video-translations/languages` | read | video editing | List Supported Translation Languages. |
| GET | `v3/video-translations/proofreads` | read | video editing | List Proofread Sessions. |
| POST | `v3/video-translations/proofreads` | write | video editing | Create Proofread Session. |
| DELETE | `v3/video-translations/proofreads/{id}` | write | video editing | Delete Proofread Session. |
| GET | `v3/video-translations/proofreads/{id}` | read | video editing | Get Proofread Session. |
| POST | `v3/video-translations/proofreads/{id}/generate` | write | video editing | Generate Video from Proofread. |
| GET | `v3/video-translations/proofreads/{id}/srt` | read | video editing | Download Proofread SRT. |
| PUT | `v3/video-translations/proofreads/{id}/srt` | write | video editing | Upload Proofread SRT. |
| DELETE | `v3/video-translations/{id}` | write | video editing | Delete Video Translation. |
| GET | `v3/video-translations/{id}` | read | video editing | Get Video Translation. |
| PATCH | `v3/video-translations/{id}` | write | video editing | Update Video Translation. |
| POST | `v3/video-generations` | write | video generations | Create Video Generation. |
| GET | `v3/video-generations/{id}` | read | video generations | Get Video Generation. |
| POST | `v3/video-quality/comparisons` | write | video quality | Create Video Quality Comparison. |
| POST | `v3/video-quality/comparisons/batches` | write | video quality | Create Video Quality Comparison Batch. |
| GET | `v3/video-quality/comparisons/batches/{id}` | read | video quality | Get Video Quality Comparison Batch. |
| GET | `v3/video-quality/comparisons/{id}` | read | video quality | Get Video Quality Comparison. |
| POST | `v2/video_translate` | write | video translate | Create video translation. |
| GET | `v2/video_translate/caption` | read | video translate | Get video translate caption. |
| GET | `v2/video_translate/target_languages` | read | video translate | List video translate languages. |
| POST | `v3/video-upscales` | write | video upscale | Create Video Upscale. |
| GET | `v3/video-upscales/{id}` | read | video upscale | Get Video Upscale. |
| GET | `v2/videos` | read | videos | List videos. |
| POST | `v2/videos` | write | videos | Create an avatar video. |
| DELETE | `v2/videos/{id}` | write | videos | Delete a video. |
| GET | `v2/videos/{id}` | read | videos | Get video details. |
| POST | `v3/models/audio/sts` | write | voice | Convert Speech. |
| POST | `v3/models/audio/tts` | write | voice | Generate Speech. |
| POST | `v3/models/audio/tts/stream` | write | voice | Stream Speech. |
| POST | `v3/models/audio/tts/stream-input/tokens` | write | voice | Create Speech Input Token. |
| GET | `v3/models/audio/voices` | read | voice | List Audio Voices. |
| POST | `v3/models/audio/voices` | write | voice | Create or Retrain an Audio Voice. |
| GET | `v3/models/audio/voices/languages` | read | voice | List Audio Voice Languages. |
| DELETE | `v3/models/audio/voices/{id}` | write | voice | Delete an Audio Voice. |
| GET | `v3/models/audio/voices/{id}` | read | voice | Get an Audio Voice. |
| POST | `v1/audio/text_to_speech` | write | voices | Generate speech audio from text. |
| GET | `v1/audio/voices` | read | voices | List voices for text-to-speech. |
| GET | `v3/voices` | read | voices | List Voices. |
| POST | `v3/voices` | write | voices | Design a Voice. |
| POST | `v3/voices/clone` | write | voices | Clone a Voice. |
| POST | `v3/voices/speech` | write | voices | Generate Speech. |
| DELETE | `v3/voices/{id}` | write | voices | Delete a Voice. |
| GET | `v3/voices/{id}` | read | voices | Get Voice. |
| GET | `v3/webhooks/deliveries` | read | webhooks | List Webhook Deliveries. |
| GET | `v3/webhooks/endpoints` | write | webhooks | List Webhook Endpoints. Kept out of read: returns each endpoint’s signing secret. |
| POST | `v3/webhooks/endpoints` | write | webhooks | Create Webhook Endpoint. |
| DELETE | `v3/webhooks/endpoints/{id}` | write | webhooks | Delete Webhook Endpoint. |
| PATCH | `v3/webhooks/endpoints/{id}` | write | webhooks | Update Webhook Endpoint. |
| POST | `v3/webhooks/endpoints/{id}/rotate-secret` | write | webhooks | Rotate Webhook Signing Secret. |
| GET | `v3/webhooks/event-types` | read | webhooks | List Webhook Event Types. |
| GET | `v3/webhooks/events` | read | webhooks | List Webhook Events. |
| POST | `v3/webhooks/events/{id}/redeliver` | write | webhooks | Send Webhook Event Again. |
| GET | `v1/workflows` | read | workflows | List available workflows. |
| POST | `v1/workflows/executions` | write | workflows | Create a workflow execution. |
| GET | `v1/workflows/executions/{id}` | read | workflows | Get workflow execution status. |
| POST | `v1/workflows/graph-executions` | write | workflows | Create a graph execution. |
| GET | `v3/workflow-runs` | read | workflows | List Workflow Runs. |
| POST | `v3/workflow-runs` | write | workflows | Start a workflow run. |
| GET | `v3/workflow-runs/{id}` | read | workflows | Get Workflow Run. |
| POST | `v3/workflow-runs/{id}/cancel` | write | workflows | Cancel Workflow Run. |
| GET | `v3/workflow-runs/{id}/nodes` | read | workflows | List Workflow Run Nodes. |
| GET | `v3/workflows` | read | workflows | List Workflows. |
| POST | `v3/workflows` | write | workflows | Create Workflow. |
| GET | `v3/workflows/node-types` | read | workflows | List Workflow Node Types. |
| GET | `v3/workflows/{id}` | read | workflows | Get Workflow. |
| PATCH | `v3/workflows/{id}` | write | workflows | Update Workflow Draft. |
| GET | `v3/workflows/{id}/versions` | read | workflows | List Workflow Versions. |
| POST | `v3/workflows/{id}/versions` | write | workflows | Publish Workflow Version. |
| GET | `v3/workflows/{id}/versions/{id}` | read | workflows | Get Workflow Version. |
