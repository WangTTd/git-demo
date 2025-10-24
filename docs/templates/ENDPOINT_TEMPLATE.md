# HTTP Endpoint Documentation Template

> Use this template for REST/RPC endpoints.

## Summary
Describe the endpoint purpose and typical use cases.

## Request
- Method: GET | POST | PUT | PATCH | DELETE
- Path: `/v1/resource/{id}`
- Auth: None | API key | OAuth2 | Cookie/session

### Path parameters
| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | yes | Resource identifier |

### Query parameters
| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| page | integer | no | 1 | Pagination |

### Headers
| Header | Required | Description |
|--------|----------|-------------|
| X-Correlation-Id | no | Trace requests |

### Request body
Describe schema with types and constraints.

```json
{
  "name": "string",
  "count": 0
}
```

## Responses

### 200 OK
```json
{
  "id": "abc123",
  "name": "string",
  "count": 0
}
```

### 4xx/5xx Errors
| Status | Error code | Message |
|--------|------------|---------|
| 400 | invalid_argument | ... |
| 401 | unauthenticated | ... |

## Examples

### cURL
```bash
curl -X GET \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-Correlation-Id: 123" \
  "https://api.example.com/v1/resource/abc123?page=1"
```

### JavaScript
```ts
const res = await fetch('https://api.example.com/v1/resource/abc123?page=1', {
  headers: { Authorization: `Bearer ${token}` }
});
if (!res.ok) throw new Error(await res.text());
const data = await res.json();
```

## Notes
- Rate limits, pagination, idempotency
- Backwards-compatibility guarantees
- Deprecation schedule if relevant
