# create_organization_post

Create a Company Page feed post (text and/or article). Requires confirm=true.

The gateway injects `credentials_json` from the connected account. Do not invent a token or paste a secret into the arguments.

## Parameters

| Name | Required | Meaning |
|---|---|---|
| `organization_urn` | yes | urn:li:organization:<id> from list_my_organizations |
| `text` | no | Post commentary (required unless article_url is set) |
| `visibility` | no | Visibility: PUBLIC or CONNECTIONS (default PUBLIC for pages) |
| `article_url` | no | Optional https article URL to share |
| `article_title` | no | Optional title for article share |
| `article_description` | no | Optional description for article share |
| `confirm` | no | Must be true to publish. Use dry_run to preview. |
| `dry_run` | no | If true, return the request payload without calling LinkedIn |

## Cases

### Typical call

Input:

```json
{
  "organization_urn": "example",
  "text": "hello",
  "dry_run": true
}
```

Output:

```json
{
  "success": true,
  "post_id": "example-id",
  "post_urn": "example",
  "organization_urn": "example",
  "visibility": "example",
  "message": "example",
  "dry_run": false,
  "request_body": "example"
}
```

### Missing `organization_urn`

The tool rejects the call and does not guess the missing value.

Input:

```json
{
  "text": "hello",
  "dry_run": true
}
```

Output:

```json
{
  "success": false,
  "error": {
    "error_code": "invalid_argument",
    "error_message": "organization_urn is required",
    "retryable": false
  }
}
```

### Preview the write

Set `dry_run` to true. The tool returns the planned change and does not send it.

Input:

```json
{
  "organization_urn": "example",
  "text": "hello",
  "dry_run": true
}
```

### Confirmed write

Set `confirm` to true. Omit `dry_run`.

Input:

```json
{
  "organization_urn": "example",
  "text": "hello",
  "confirm": true
}
```

### Write without confirm or dry_run

Input:

```json
{
  "organization_urn": "example",
  "text": "hello"
}
```

Output:

```json
{
  "success": false,
  "error_message": "confirm=true required for write tools (or dry_run=true to preview)"
}
```
