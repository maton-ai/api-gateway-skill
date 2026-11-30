# TypeSafe AI

## API Reference

> **Safety:** All write operations (POST, PUT, PATCH, DELETE) require explicit user confirmation before execution. Verify the target resource and intended effect with the user first. See the main [SKILL.md](../../SKILL.md#security--permissions) for full security policy.

**App name:** `typesafe-ai`
**Upstream base URL:** `api.typesafe.ai`

Replace the upstream base URL with the app name. Everything after the base URL including query strings is kept as-is. Any account-specific part of the base URL and the API credentials are stored in the Maton connection, and the gateway injects both so requests never carry them. For example:

- Upstream: `api.typesafe.ai/v1/models`
- Gateway: `api.maton.ai/typesafe-ai/v1/models`

The connection holds a TypeSafe API key, which belongs to an organization in the TypeSafe console. Keys have no scopes: a key can list models and run evaluations. TypeSafe has no account endpoint, so the connection's metadata carries no account name.

TypeSafe's model is **Jev**, a "System One" model. Instead of generating text, it answers typed questions about the `state` your request supplies, and each answer comes back as typed data with probabilities:

| Question type | Asks | Answer |
|---------------|------|--------|
| `choice` | Which of the named options applies | `choice`, `confidence`, `probabilities` per option |
| `score` | Where the state falls on an ordered rubric | `score` (0 = first level, may fall between levels), `confidence`, `legend`, `probabilities` |
| `noul` | Whether a statement is true (yes/no) | `noul`: the probability of yes, from 0 to 1 |
| `box` | Where something is in an image | `box` with `top`, `bottom`, `left`, `right` as fractions of the image, `confidence` |

All questions in a request are answered in parallel against the same state, usually in about 100 ms.

### Models

#### List Models

```bash
maton api '/typesafe-ai/v1/models'
```

**Response:**
```json
{
  "models": [
    {
      "name": "jev-latest",
      "description": "The latest iteration of TypeSafe's System One Model: Jev",
      "release_date": "2026-10-22T02:00:00+00:00"
    },
    {
      "name": "jev-preview",
      "description": "Preview the next version of Jev before it gets promoted to jev-latest. Most of the time this is the same as jev-latest",
      "release_date": "2026-10-14T20:14:00+00:00"
    }
  ]
}
```

Lists the model names and aliases the account can pass as `model`. This call is not billed, so it is the one to make first to check the connection.

### System One

#### Answer Questions

```bash
maton api '/typesafe-ai/v1/systemone' -X POST -H 'Content-Type: application/json' --input - <<'JSON'
{
  "model": "jev-latest",
  "state": "I was charged twice for my subscription this month. Please refund the extra charge.",
  "questions": {
    "billing": {"type": "noul", "instructions": "Is this message about billing?"},
    "tone": {
      "type": "choice",
      "instructions": "What is the tone of this message?",
      "criteria": {"calm": "Calm and polite", "angry": "Angry or hostile"}
    },
    "urgency": {
      "type": "score",
      "instructions": "How urgent is this message?",
      "criteria": ["Can wait", "Needs attention this week", "Needs attention today"]
    }
  }
}
JSON
```

**Body fields:**
- `model` (string, required): A name or alias from `v1/models`, such as `jev-latest`. The response names the versioned model that answered (for example `jev-1.14.0`); aliases move when a new version ships, so pin a versioned name when results must stay stable.
- `state` (string, object, or array, required): The content every question refers to. Prefer a JSON object with descriptive field names over a serialized string; questions can refer to a field by its path.
- `questions` (object, required): At least one question, keyed by a name you choose; the answers come back under the same names.
  - `noul`: `instructions` (the statement or yes/no question), optional `criteria` with `true` and `false` describing what counts as each.
  - `choice`: `instructions`, `criteria` (required) mapping each option name to when it applies (an option without a description is read by its name).
  - `score`: `instructions`, `criteria` (required) as an ordered list of levels; the first level scores `0`.
  - `box`: `instructions` naming what to locate in an image asset.
  - `instructions` and `criteria` values may also be objects or arrays for structured wording.
- `assets` (object, optional): Images keyed by a placeholder string (a per-image UUID is recommended). Each asset is `{"type": "image", "format": "png", "data_base64": "..."}`; wherever the placeholder appears as or inside a string in the state or a question, the image is put there. Requires the `TypeSafe-Danger-Zone-Images: true` header.

**Response** (`billing` and `tone` from a live call; `urgency` from TypeSafe's documentation)**:**
```json
{
  "model": "jev-1.14.0",
  "answers": {
    "billing": {"type": "noul", "noul": 0.99},
    "tone": {
      "type": "choice",
      "choice": "calm",
      "confidence": 1.0,
      "probabilities": {"calm": 1.0, "angry": 0.0}
    },
    "urgency": {
      "type": "score",
      "score": 1.7,
      "confidence": 0.55,
      "legend": {"0": "Can wait", "1": "Needs attention this week", "2": "Needs attention today"},
      "probabilities": {"0": 0.1, "1": 0.1, "2": 0.8}
    }
  },
  "usage": {"input_tokens": 345, "output_tokens": 50}
}
```

Act on the probability, not on `confidence`: compare `noul`, or `probabilities[choice]` for a Choice, against thresholds the user chose, and give every outcome (including a Noul between the thresholds) a defined result in code. `confidence` summarizes uncertainty and is a signal for review, not the number to act on.

#### Locate Something in an Image

```bash
maton api '/typesafe-ai/v1/systemone' -X POST -H 'Content-Type: application/json' \
  -H 'TypeSafe-Danger-Zone-Images: true' \
  --input - <<'JSON'
{
  "model": "jev-latest",
  "state": "{image_id}",
  "questions": {
    "receipt_total": {"type": "box", "instructions": "Locate the total amount on the receipt."}
  },
  "assets": {
    "{image_id}": {"type": "image", "format": "png", "data_base64": "{base64_png}"}
  }
}
JSON
```

**Note:** `{image_id}` and `{base64_png}` stand for real values; fill them in before sending the request.

**Response** (from TypeSafe's documentation)**:**
```json
{
  "model": "jev-preview",
  "answers": {
    "receipt_total": {
      "type": "box",
      "box": {"top": 0.2, "bottom": 0.66, "left": 0.19, "right": 0.68},
      "confidence": null
    }
  },
  "usage": {"input_tokens": 285, "output_tokens": 20}
}
```

`confidence` is `null` when the model does not provide one.

Images can also be sent as `multipart/form-data`: a JSON part named `request` holding the body above, with each asset naming its image part in `part` instead of `data_base64`. Only images are supported.

### Notes

- **Context limits:** by default the state plus all questions must fit in 64k tokens, and the state plus any one question in 64k. The `TypeSafe-Danger-Zone-Long-Context: true` header raises both to 262k at the same price per token; it is slower and less accurate, so use it only when the state cannot be trimmed.
- **Request limits:** the body is at most 32 MiB of UTF-8 JSON (no BOM) with at most 64 levels of nesting in `state`, `instructions`, and `criteria`, and only finite numbers. `Content-Encoding: gzip` or `zstd` (one layer) is accepted. There is no limit on the number of questions.
- **No pagination, streaming, async jobs, or webhooks.** Every call returns its full answer synchronously.
- **Rate limits** are set per organization in tokens and requests per second, and are shown only in the TypeSafe console. A `429` means a limit was hit: back off, honouring `retry-after` if present.
- **Errors:** `400` `{"detail": ...}` (a body rule broken, or `max_tokens_exceeded` when the request is longer than the context limit), `401` (missing or invalid key, `authentication_error`), `413` (body over 32 MiB), `415` (an unsupported or doubled `Content-Encoding`), `422` (`detail` lists each invalid field with `loc`, `msg`, `type`), `429` (rate limit), `529` (TypeSafe is overloaded; retry after a short delay).
- Each response carries an `x-typesafe-request-id` header; quote it when reporting a problem to TypeSafe.
- **Design the questions, then decide in code.** Break a decision into the judgments it depends on (Noul, Choice, Score), keep all question wording and thresholds in one place, and keep arithmetic, dates, and exact lookups in code. TypeSafe's own agent skill covers these patterns in depth (see Resources).
- Keys are created in the TypeSafe console at `console.typesafe.ai/keys`. Deleting or rotating a key there breaks the connection; reauthorize it with a new key.

### Resources

- [TypeSafe documentation](https://docs.typesafe.ai/introduction)
- TypeSafe OpenAPI specification: `api.typesafe.ai/openapi.json`
- [TypeSafe agent skill](https://docs.typesafe.ai/agent-skill)
- [Maton CLI Manual](https://cli.maton.ai/manual)
