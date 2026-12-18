# Authentication and Authorization

All API routes (except `/health/*` and `/metrics`) require an API key passed in the `Authorization` header:

```
Authorization: Bearer <api-key>
```

API keys are managed exclusively through the admin UNIX socket or Windows named pipe (see [[Admin Socket Routes]]). They are never provisioned or returned through the HTTP API.

## Permissions

A key may carry up to five independent restriction dimensions. An empty (null) value for any dimension means **unrestricted**.

| Dimension | JSON field | Effect |
|---|---|---|
| Accounts | `accounts` | Limits which `account_id` values the key may act on |
| Routes | `routes` | Limits which API routes are accessible: `send`, `receive`, `ask`, `admin` |
| Rooms | `rooms` | Limits which room IDs may be used as destinations or filters |
| Event types | `event_types` | Limits which inbound event types the key may subscribe to |
| Rate limit | `rate_limit_rps` | Per-key token-bucket rate in requests/second (default: 100 RPS; burst: 2× RPS) |

## Error codes

| HTTP status | `code` field | Meaning |
|---|---|---|
| `401 Unauthorized` | `unauthorized` | Missing or invalid API key |
| `403 Forbidden` | `forbidden` | Key exists but does not allow this route, account, or room |
| `429 Too Many Requests` | `rate_limited` | Per-key rate limit exceeded |

---

**Previous:** [[Running the Daemon]] | **Next:** [[API Routes]]
