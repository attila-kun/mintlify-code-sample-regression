This repo contains a minimal reproduction for a Mintlify generated code sample regression. The problem is that a property (`platform`) marked as required in the yaml is omitted from the automatically generated cURL code sample.

## What this repo contains

1. `docs.json` wires Mintlify to one local OpenAPI file.
2. `openapi.yaml` defines one endpoint: `POST /items`.
3. The request body has an array of `oneOf` items with discriminator `propertyName: platform`.

## Reproduction

Run with the current hosted Mintlify client version that reproduced the issue:

```bash
mint dev --client-version 0.0.2986
```

Open:

```text
http://localhost:3000/api-reference/post-items
```

## Expected

The automatically generated cURL request sample should include the required discriminator field (`platform`):

```json
{
  "targets": [
    {
      "platform": "ALPHA",
      "id": "<string>"
    }
  ]
}
```

## Actual with client `0.0.2986`

The generated cURL request body omits `platform`, even though the body schema shows it as required:

```json
{
  "targets": [
    {
      "id": "<string>"
    }
  ]
}
```

## Older client `0.0.2727` works correctly!
With older local client `0.0.2727`, the generated sample includes `platform`. If you run the project with:

```bash
mint dev --client-version 0.0.2727
```

Then the generated sample is correct:

```json
{
  "targets": [
    {
      "platform": "ALPHA",
      "id": "<string>"
    }
  ]
}
```

Therefore, this must be a regression between versions `0.0.2727` and `0.0.2986`.