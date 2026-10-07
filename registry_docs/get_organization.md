# get_organization

Fetch Company Page metadata by id or vanity name.

The gateway injects `credentials_json` from the connected account. Do not invent a token or paste a secret into the arguments.

## Parameters

| Name | Required | Meaning |
|---|---|---|
| `organization_id` | no | Numeric LinkedIn organization id |
| `vanity_name` | no | Organization vanity name (slug from linkedin.com/company/...) |

## Cases

### Typical call

Input:

```json
{}
```

Output:

```json
{
  "success": true,
  "organization": "example"
}
```
