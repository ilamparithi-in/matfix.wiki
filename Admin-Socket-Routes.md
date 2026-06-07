# Admin Socket Routes

The admin server binds to a UNIX domain socket (default `/run/matfix/admin.sock`). Access control is entirely OS-level: only users with read/write permission on the socket file can connect. There is no application-layer authentication.

All request and response bodies are JSON with the same error format as the HTTP API.

Use `curl --unix-socket` or `matfixctl` to interact with the socket.

```sh
curl --unix-socket /run/matfix/admin.sock http://localhost/keys
```

## POST /keys

Create a new API key. The plaintext key is returned **exactly once** and never stored; if you lose it you must rotate.

### Request body

```json
{
  "name": "my-service",
  "permissions": {
    "accounts": ["bot"],
    "routes": ["send", "receive"],
    "rooms": ["!abc:example.org"],
    "event_types": ["inbound.message"],
    "rate_limit_rps": 50
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Human-readable label |
| `permissions` | object | no | Restriction dimensions; omit for an unrestricted key |

The `permissions` object may include any combination of:

| Field | Type | Description |
|---|---|---|
| `accounts` | string[] | Account IDs this key may use |
| `routes` | string[] | Routes this key may access (`send`, `receive`, `ask`, `admin`) |
| `rooms` | string[] | Room IDs this key may target |
| `event_types` | string[] | Inbound event types this key may subscribe to |
| `rate_limit_rps` | integer | Per-key rate limit in requests/second (0 = server default: 100) |

### Response - 201 Created

```json
{
  "id": "f47ac10b-...",
  "key": "a1b2c3d4e5f6...",
  "name": "my-service",
  "created_at": 1716600000000
}
```

**Save the `key` value now. It will not be shown again.**

## GET /keys

List all keys. The key value is never included.

### Response - 200 OK

```json
{
  "keys": [
    {
      "id": "f47ac10b-...",
      "name": "my-service",
      "permissions": { "routes": ["send"] },
      "created_at": 1716600000000,
      "revoked_at": null
    }
  ]
}
```

Revoked keys remain in the list with a non-null `revoked_at`; they are rejected at authentication time.

## DELETE /keys/{id}

Permanently revoke a key. Subsequent API requests using this key receive `401 Unauthorized`.

### Response - 204 No Content

## POST /keys/{id}/rotate

Atomically revoke the existing key and issue a replacement. The old key stops working immediately; the new plaintext is returned once.

### Response - 201 Created

Same shape as [POST /keys](#post-keys) response.

## GET /accounts

Return account availability status. Same response shape as [[API Routes#GET /v1/admin/accounts]].

## GET /queue

Return queue depth. Same response shape as [[API Routes#GET /v1/admin/queue]].

## GET /subscriptions

Return active subscription counts. Same response shape as [[API Routes#GET /v1/admin/subscriptions]].

---

**Previous:** [[API Routes]] | **Next:** [[matfixctl CLI]]
