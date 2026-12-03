# Gamma

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `gamma`
**Upstream base URL:** `public-api.gamma.app`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `public-api.gamma.app/v1.0/me`
- Gateway: `api.maton.ai/gamma/v1.0/me`

`maton connection create gamma` connects with OAuth: the user signs in to Gamma and picks one workspace, and the gateway sends the token as a Bearer `Authorization` header. With `--method API_KEY`, the connection holds a Gamma API key instead, created at https://gamma.app/settings/api-keys (it starts with `sk-gamma-`), and the gateway sends it as the `X-API-KEY` header. Both spend the connected user's credits in that workspace, on every Gamma plan including Free, and reach the same endpoints except one: deleting a gamma (`DELETE v1.0/gammas/{gamma_id}`) needs an API-key connection; over OAuth Gamma returns `403` "You must be a workspace admin". Archive the gamma instead, or delete it with an API-key connection. An API-key connection, and an OAuth one with the default `generate` scope, has full access to the workspace. An OAuth connection with only `gamma:read` reads just the user (`v1.0/me`) and a gamma by its ID; every other endpoint returns `403` `insufficient_scope`. For other narrower access, set an access policy on the connection. The connection's metadata names the user and workspace (`user_id`, `email`, `name`, `workspace_id`, `workspace_name`, `plan`), read from `v1.0/me`.

Paths start with `v1.0/`. Generation, image, edit, and export jobs run in the background: the create call returns an ID, and you poll its status endpoint until `status` is `completed` or `failed`.

### Account

#### Get Me

```bash
maton api '/gamma/v1.0/me'
```

**Response:**
```json
{
  "userId": "usr_8Kq2mXf4",
  "workspaceId": "wks_3Lp9nRt7",
  "email": "alex@example.com",
  "displayName": "Alex Kim",
  "profileImageUrl": "https://cdn.gamma.app/avatars/usr_8Kq2mXf4.png",
  "workspaceName": "Alex's Workspace",
  "planTier": "free",
  "maxGenerateCards": 10,
  "availableImageModels": ["ideogram-v3-turbo", "flux-1-quick", "flux-kontext-fast", "gpt-image-1-mini-low", "gpt-image-2-mini", "flux-2-klein"],
  "availableQualities": ["lite", "standard"],
  "creditsRemaining": 397,
  "imagePolicy": null
}
```

Free to call. `creditsRemaining` is read live; `maxGenerateCards`, `availableImageModels`, and `availableQualities` say what the plan allows.

### Workspace

#### List Themes

```bash
maton api '/gamma/v1.0/themes?limit=20'
```

**Response:**
```json
{
  "data": [
    {
      "id": "thm_alien",
      "name": "Alien",
      "type": "standard",
      "colorKeywords": ["Green", "neon green", "dark", "vibrant"],
      "toneKeywords": ["playful", "bold", "futuristic", "modern"]
    }
  ],
  "hasMore": true,
  "nextCursor": "eyJvZmZzZXQiOjIwfQ"
}
```

Pass a theme's `id` as `themeId` when generating.

#### List Folders

```bash
maton api '/gamma/v1.0/folders?limit=20'
```

Returns `data` (each folder's `id` and name), `hasMore`, and `nextCursor`. Pass a folder's `id` as `folderId` when generating or moving a gamma.

### Generations

#### Create a Generation

```bash
maton api '/gamma/v1.0/generations' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{
  "inputText": "Quarterly update: revenue grew 12%, two new hires, launch planned for March.",
  "textMode": "generate",
  "format": "presentation",
  "numCards": 5,
  "cardSplit": "auto",
  "imageOptions": {"source": "noImages"},
  "title": "Q1 Update"
}
JSON
```

**Body fields:**
- `inputText` (string, required): The source content, up to 400,000 characters.
- `textMode` (string): `generate` (expand the input), `condense` (summarize it), or `preserve` (keep the text as written).
- `format` (string): `presentation`, `document`, `social`, or `webpage`.
- `numCards` (number): Target number of cards, up to the plan's `maxGenerateCards`.
- `cardSplit` (string): `auto`, or `inputTextBreaks` to split cards where the input has `\n---\n` breaks.
- `imageOptions` (object): `source` (`aiGenerated`, `noImages`, `pexels`, `giphy`, `webFreeToUse`, `placeholder`, and others), plus `model` and `style` for AI images. AI images cost extra credits per image.
- `title`, `additionalInstructions`, `themeId`, `folderId`, `textOptions`, `cardOptions` (optional).
- `exportAs` (optional): `pdf`, `png`, or `pptx` to also produce a file.
- `sharingOptions` (optional): `workspaceAccess`, `externalAccess`, and `emailOptions` (see the risk callout).

**Response:**
```json
{"generationId": "gen_7Rk2pQx9Lm"}
```

#### Get a Generation

```bash
maton api '/gamma/v1.0/generations/{generation_id}'
```

**Response** (completed):
```json
{
  "generationId": "gen_7Rk2pQx9Lm",
  "status": "completed",
  "gammaId": "gm_4Hd8sWq2Zt",
  "gammaUrl": "https://gamma.app/docs/gm_4Hd8sWq2Zt",
  "credits": {"deducted": 3, "remaining": 397}
}
```

`status` is `pending`, `completed`, or `failed` (with `error.message` and `error.statusCode`). `exportUrl` appears when `exportAs` was set. Poll every few seconds; a one-card document without images took under a minute and cost 3 credits.

#### Create from a Template

```bash
maton api '/gamma/v1.0/generations/from-template' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"gammaId": "{template_gamma_id}", "prompt": "Fill this in for Acme's March product launch.", "title": "Acme Launch"}
JSON
```

`gammaId` is a one-page workspace gamma marked as a template; `prompt` (required) describes the changes. Optional `themeId`, `folderId`, `exportAs`, `imageOptions` (`model`, `style`), and `sharingOptions`. Returns `generationId`; poll `v1.0/generations/{generation_id}`.

#### Search Templates

```bash
maton api '/gamma/v1.0/templates/search?q=pitch'
```

**Response:**
```json
{
  "workspaceTemplates": [],
  "exploreTemplates": [
    {"id": "tpl_pitchnight", "title": "Pitch Night", "url": "https://gamma.app/templates/pitch-night", "thumbnailUrl": "https://cdn.gamma.app/t/pitch-night.png", "previewUrl": "https://gamma.app/embed/pitch-night"}
  ]
}
```

### Agent

The agent builds or edits a gamma from a prompt, source URLs, and files, choosing the structure itself. It is priced by the work it does, following `quality` (`lite`, `standard`, `max`).

#### Create an Agent Generation

```bash
maton api '/gamma/v1.0/agent/generations' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"prompt": "A 6-card sales deck for a bike-sharing startup.", "format": "presentation", "numCards": 6, "quality": "standard"}
JSON
```

**Body fields:** `prompt` (required, up to 400,000 characters), `format`, `numCards` (1-100, capped by plan), `additionalInstructions`, `title`, `themeId` or `templateId`, `quality`, `pace` (`standard` or `relaxed`), `sourceUrls` (up to 10), `files` (up to 50, each `{"uploadId", "filename"}` from `v1.0/uploads`, optionally `"purpose": "import"` for one), `folderId`, `sharingOptions`, `exportAs`, `disableConnectors`.

**Response:**
```json
{"generationId": "gen_Q2w8Er5Ty1", "status": "pending", "warnings": []}
```

#### Get an Agent Generation

```bash
maton api '/gamma/v1.0/agent/generations/{generation_id}'
```

While `pending`, the response carries `progress` (`stages`, `done`, `total`, `percent`). When `completed`, the gamma is in `gamma` (`gammaId`, `gammaUrl`, `title`), a summary in `result.summary`, plus `credits` and an optional `exportUrl`. When `failed`, `error.reason` (such as `insufficient_credits` or `timeout`) explains why.

#### Edit a Gamma

```bash
maton api '/gamma/v1.0/agent/gammas/{gamma_id}/edits' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"prompt": "Shorten every card to three bullet points.", "quality": "lite"}
JSON
```

Optional `cardIds` (limit the edit to those cards), `files`, `sourceUrls`, `quality`, `pace`, `disableConnectors`. Returns `editId` and `gammaUrl`; poll `v1.0/agent/edits/{edit_id}`, whose final status reports `credits`. Only one edit runs per gamma at a time (`409` `edit_in_progress`).

#### Upload a File

`v1.0/uploads` takes the raw file bytes as `application/octet-stream`, with a `mimeType` query parameter and the filename in an `x-harness-upload-name` header, and returns `uploadId` and `filename` for `files` or `referenceImages`. Each upload attaches to one job only.

### Images

#### Create an Image

```bash
maton api '/gamma/v1.0/images' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"prompt": "A watercolor city skyline at dawn", "type": "illustration", "sizePreset": "slide"}
JSON
```

`type` is `abstract`, `illustration`, `photo`, or `scene`; `sizePreset` is `banner`, `slide`, `social-portrait`, `social-square`, or `story`. Optional `referenceImages` (up to 4, by `url` or upload) and `themeId`. Returns `imageGenerationId`; poll `v1.0/images/{image_id}` until `completed`, which returns the image URL and a `savedMediaId`. `POST v1.0/images/media/{saved_media_id}/archive` archives a saved image.

### Gammas

#### List Gammas

```bash
maton api '/gamma/v1.0/gammas?limit=20&createdByMe=true'
```

**Query parameters:** `query` (title substring, 3+ characters), `limit` (1-50), `after` (the previous `nextCursor`), `type` (`all`, `regular`, `template`), `createdByMe`.

**Response:**
```json
{
  "data": [
    {
      "id": "gm_4Hd8sWq2Zt",
      "title": "Q1 Update",
      "type": "regular",
      "url": "https://gamma.app/docs/gm_4Hd8sWq2Zt",
      "thumbnailUrl": "https://cdn.gamma.app/thumbs/gm_4Hd8sWq2Zt.png",
      "themeId": null,
      "folderId": null,
      "createdTime": "2026-12-01T21:40:12.000Z",
      "updatedTime": "2026-12-01T21:41:03.000Z"
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```

Archived gammas are left out; search with `includeArchived` to find them. Thumbnail URLs expire after about a week.

#### Search Gammas

```bash
maton api '/gamma/v1.0/gammas/search?q=quarterly'
```

#### Get a Gamma and Its Comments

```bash
maton api '/gamma/v1.0/gammas/{gamma_id}'
maton api '/gamma/v1.0/gammas/{gamma_id}/comments'
```

`gamma_id` is the file ID, or the ID in a `gamma.app/docs/{id}` URL.

#### Rename, Move, Duplicate, Archive

```bash
maton api '/gamma/v1.0/gammas/{gamma_id}/rename' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"title": "Q1 Update (final)"}
JSON
```

`POST .../folder` moves the gamma to a folder, `POST .../duplicate` copies it, and `POST .../archive` and `POST .../unarchive` hide and restore it.

#### Export a Gamma

```bash
maton api '/gamma/v1.0/gammas/{gamma_id}/export' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{"exportAs": "pdf"}
JSON
```

`exportAs` is `pdf`, `png`, or `pptx`. Returns `exportId`; poll `v1.0/exports/{export_id}` until `completed` for the download link.

#### Delete a Gamma

```bash
maton api '/gamma/v1.0/gammas/{gamma_id}' -X DELETE
```

**Response:**
```json
{"gammaId": "gm_4Hd8sWq2Zt", "status": "deleted", "message": "Gamma deleted."}
```

### Analytics

```bash
maton api '/gamma/v1.0/gammas/{gamma_id}/analytics'
maton api '/gamma/v1.0/gammas/{gamma_id}/analytics/cards'
maton api '/gamma/v1.0/gammas/{gamma_id}/analytics/viewers'
maton api '/gamma/v1.0/gammas/{gamma_id}/analytics/viewers/{user_id}'
```

The summary returns `totalViews`, `uniqueViewers`, `uniqueEditors`, `cardCount`, `lastOpened`, and `dailyViews`; `scope` is `all` with manage permission, otherwise `self`. The other endpoints break it down per card and per viewer. Analytics need the Pro plan or higher and at least edit permission on the gamma.

### Notes

- **Plans:** Free allows up to 10 cards per gamma, `lite` and `standard` quality, and 2 agent jobs at once per workspace; paid plans raise the card limit (100 on Plus and above) and allow 10 agent jobs at once. `max` quality and analytics need Pro or higher.
- **Credits:** classic generations cost 1-3 credits per card plus image credits (about 2-15 per standard image, more for premium models); agent jobs are priced by the work done. Every finished job reports `credits.deducted` and `credits.remaining`.
- **Errors:** `401` means the key or token is missing, wrong, or revoked; a failed job with `error.reason` `insufficient_credits` means the workspace is out of credits; `403` means the plan or permission doesn't allow the feature; `429` `workspace_concurrency_limit_exceeded` (with `Retry-After`) means too many jobs are running; wait before retrying. Validation errors are `400` with a `message` such as `property query should not exist` (the search endpoints take `q`, not `query`).
- **Pagination:** lists return `hasMore` and `nextCursor`; pass the cursor as `after`.
- Deleting the API key in Gamma's settings breaks an API-key connection; reauthorize it with a new key. An OAuth connection that stops working is fixed the same way, by signing in again.
- Connecting the same Gamma account again revokes the earlier OAuth connection: Gamma keeps one live authorization per user, so the older connection stops working within about an hour, when its token next refreshes. Reauthorize it if it is still needed.

### Resources

- [Gamma API documentation](https://developers.gamma.app)
- [API keys](https://gamma.app/settings/api-keys)
- [Maton CLI Manual](https://cli.maton.ai/manual)
