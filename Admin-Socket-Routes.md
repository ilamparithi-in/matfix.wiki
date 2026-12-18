# Admin Socket Routes

The admin server binds to a UNIX domain socket (default `/run/matfix/admin.sock` on Linux, `/tmp/matfix/admin.sock` on macOS) or a Windows named pipe (default `\\.\pipe\matfix-admin`). Access control is entirely OS-level:

- **Linux / macOS:** UNIX socket file permissions (`0660`). Only users with read/write permission on the socket file can connect.
- **Windows:** Protected SDDL security descriptor (`D:P`) granting access to `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators`, and the user account running `matfix`. If an explicit filesystem `.sock` path is configured on Windows, the same protected DACL is applied via NTFS security info.

There is no application-layer authentication.

All request and response bodies are JSON with the same error format as the HTTP API.

Use `matfixctl` (or `curl --unix-socket` on Unix) to interact with the admin server.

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

## GET /queue/dead-letter

List dead-lettered outbound message jobs. Accepts optional query parameters `account_id` and `limit` (default: 50).

### Response - 200 OK

```json
[
  {
    "id": "c1f7a4d2-0000-0000-0000-000000000000",
    "account_id": "bot",
    "room_id": "!ops:example.org",
    "retry_count": 5,
    "last_error": "M_FORBIDDEN: You are not a member of this room",
    "idempotency_key": "send-req-1234",
    "created_at": 1716600000000,
    "updated_at": 1716600300000
  }
]
```

## POST /queue/redrive/{id}

Reschedule a dead-lettered message job for immediate retry (resets state to `queued`, `retry_count` to 0, and clears `last_error`). Returns `404 Not Found` if the job does not exist or is not in `dead_letter`.

### Response - 200 OK

```json
{ "redriven": true, "id": "c1f7a4d2-..." }
```

## POST /queue/redrive-all

Reschedule all dead-lettered message jobs for immediate retry. Accepts an optional `account_id` query parameter to scope redriving to a single Matrix account.

### Response - 200 OK

```json
{ "redriven": true, "count": 3 }
```

## GET /subscriptions

Return active subscription counts. Same response shape as [[API Routes#GET /v1/admin/subscriptions]].

## GET /webhooks

List all active outbound webhook rules.

### Response - 200 OK

```json
[
  {
    "id": "deploy-trigger",
    "url": "http://127.0.0.1:9000/hooks/deploy",
    "secret": "whsec_...",
    "headers": { "Authorization": "Bearer token" },
    "timeout": "10s",
    "filter": {
      "room_id": { "include": ["!ops:example.org"] },
      "event_type": { "include": ["m.room.message"] },
      "body_regex": "^!deploy"
    },
    "retry_policy": {
      "max_retries": 5,
      "initial_interval": "5s",
      "max_interval": "5m"
    }
  }
]
```

## POST /webhooks

Create or update a webhook rule. Validates the rule, atomically updates `webhooks.yaml` on disk, and reloads in-memory rules immediately.

### Request body

JSON object with the same shape as a single rule entry in [GET /webhooks](#get-webhooks).

### Response - 200 OK

Returns the created/updated rule object.

## GET /webhooks/{id}

Get a single webhook rule by its ID. Returns `404 Not Found` if the rule does not exist.

## DELETE /webhooks/{id}

Remove a webhook rule by ID. Atomically updates `webhooks.yaml` on disk and reloads in-memory rules.

### Response - 200 OK

```json
{ "deleted": true, "id": "deploy-trigger" }
```

## POST /webhooks/reload

Force reload all webhook rules from disk (`webhooks.yaml`).

### Response - 200 OK

```json
{ "reloaded": true, "count": 2 }
```

## GET /webhooks/queue

Return depth counts for the durable webhook retry queue.

### Response - 200 OK

```json
{
  "failed": 3,
  "sending": 1,
  "dead_letter": 0
}
```

| Field | Description |
|---|---|
| `failed` | Jobs waiting for their next exponential retry attempt |
| `sending` | Jobs actively being dispatched by retry workers |
| `dead_letter` | Jobs that exceeded max retries or received non-retryable 4xx responses |

## POST /webhooks/queue/redrive/{id}

Reschedule a dead-lettered webhook job for immediate retry attempt (resets state to `failed` and `retry_count` to 0).

### Response - 200 OK

```json
{ "redriven": true, "id": "f47ac10b-..." }
```

## POST /webhooks/queue/redrive-all

Reschedule all dead-lettered webhook jobs for immediate retry attempt.

### Response - 200 OK

```json
{ "redriven": true, "count": 4 }
```

---

**Previous:** [[API Routes]] | **Next:** [[matfixctl CLI]]
