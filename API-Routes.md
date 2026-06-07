# API Routes

Base URL: `http://<bind_addr>` (plain HTTP; add TLS via reverse proxy).

All request and response bodies are JSON. Successful mutations return `202 Accepted`; reads return `200 OK`. Errors always return a body of the form:

```json
{ "error": "human-readable message", "code": "machine_readable_code" }
```

## POST /v1/send

Submit an outbound message. The message is persisted to the durable queue and returned immediately with a job ID; delivery happens asynchronously.

**Authentication:** required. Key must have the `send` route permission.

### Request body

```json
{
  "account_id": "bot",
  "destination": "!room:example.org",
  "idempotency_key": "optional-client-chosen-key",
  "message": { ... }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `account_id` | string | yes | ID of the configured account to send from |
| `destination` | string | yes | Room ID (`!id:server`), room alias (`#alias:server`), or user ID (`@user:server`) for a DM |
| `idempotency_key` | string | no | Client-chosen key; submitting the same key twice returns the original job ID without re-sending |
| `message` | object | yes | Message payload (see [[Message Types]]) |

### Response - 202 Accepted

```json
{ "job_id": "01924e3f-..." }
```

### Example

```sh
curl -X POST http://localhost:8080/v1/send \
  -H "Authorization: Bearer <key>" \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "bot",
    "destination": "!abc123:example.org",
    "message": { "type": "text", "body": "Hello, world!" }
  }'
```

## POST /v1/receive

Long-poll for inbound Matrix events. The request blocks until the first matching event arrives, the limit is reached, or the timeout expires. Returns `200 OK` in all cases; `timed_out: true` means the window closed with no events.

**Authentication:** required. Key must have the `receive` route permission.

### Request body

```json
{
  "account_id": "bot",
  "filter": {
    "room_id": "!room:example.org",
    "sender_id": "@user:example.org",
    "event_type": "inbound.message",
    "in_reply_to": "$eventID",
    "body_regex": "hello.*"
  },
  "timeout_seconds": 30,
  "limit": 10
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `account_id` | string | yes | Account whose sync stream to subscribe to |
| `filter` | object | no | Event matching criteria (see [[Inbound Event Filters]]) |
| `timeout_seconds` | integer | yes | How long to wait (must be > 0) |
| `limit` | integer | no | Maximum number of events to collect before returning; 0 = unlimited |

### Response - 200 OK

```json
{
  "events": [
    {
      "event_id": "$abc:example.org",
      "account_id": "bot",
      "room_id": "!room:example.org",
      "sender_id": "@user:example.org",
      "type": "inbound.message",
      "body": "Hello back!",
      "timestamp": 1716600000000,
      "attachment": null
    }
  ],
  "timed_out": false
}
```

When `timed_out` is `true` the `events` array is empty.

## POST /v1/ask

Send a message and wait for a correlated reply in a single request. Internally this submits the message via the queue and registers a correlation subscription. When a matching inbound event arrives it is returned inline.

Default correlation strategy: the inbound event must have an `m.in_reply_to` relation pointing at the sent event.

**Authentication:** required. Key must have the `ask` route permission.

### Request body

```json
{
  "account_id": "bot",
  "destination": "!room:example.org",
  "idempotency_key": "optional",
  "message": { "type": "text", "body": "What is 2 + 2?" },
  "filter": {
    "sender_id": "@bot2:example.org"
  },
  "timeout_seconds": 60
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `account_id` | string | yes | Account to send from |
| `destination` | string | yes | Room ID, alias, or user ID |
| `idempotency_key` | string | no | Submission idempotency key |
| `message` | object | yes | Outbound message payload |
| `filter` | object | no | Restricts which inbound events are considered a match |
| `timeout_seconds` | integer | yes | How long to wait for a reply |

### Response - 200 OK

```json
{
  "job_id": "01924e3f-...",
  "matched_event": { ... },
  "timed_out": false
}
```

When `timed_out` is `true`, `matched_event` is null - the outbound message was still sent.

## GET /v1/admin/queue

Return queue depth by state across all accounts.

**Authentication:** required. Key must have the `admin` route permission.

### Response - 200 OK

```json
{
  "queued": 12,
  "sending": 2,
  "failed": 1,
  "dead_letter": 0
}
```

| Field | Description |
|---|---|
| `queued` | Jobs waiting for a worker |
| `sending` | Jobs actively being delivered |
| `failed` | Jobs that failed and will be retried |
| `dead_letter` | Jobs that exhausted all retries |

## GET /v1/admin/accounts

Return availability status of all configured accounts.

**Authentication:** required. Key must have the `admin` route permission.

### Response - 200 OK

```json
{
  "accounts": [
    { "id": "bot", "available": true },
    { "id": "backup", "available": false, "error": "connection refused" }
  ]
}
```

## GET /v1/admin/subscriptions

Return the count of active long-poll subscriptions.

**Authentication:** required. Key must have the `admin` route permission.

### Response - 200 OK

```json
{
  "asks": 3,
  "receives": 7
}
```

## GET /health/live

Liveness check. Returns `200 OK` as long as the process is running. Suitable for a Kubernetes `livenessProbe`.

**Authentication:** none.

### Response - 200 OK

```json
{ "status": "ok" }
```

## GET /health/ready

Readiness check. Returns `200 OK` when at least one Matrix account is available; `503 Service Unavailable` otherwise. Suitable for a Kubernetes `readinessProbe`.

**Authentication:** none.

### Response - 200 OK

```json
{
  "status": "ready",
  "accounts": {
    "bot": "available",
    "backup": "failed"
  }
}
```

### Response - 503 Service Unavailable

```json
{
  "status": "not_ready",
  "accounts": { "bot": "failed" }
}
```

## GET /metrics

Prometheus scrape endpoint. Returns metrics in the standard text exposition format.

**Authentication:** none.

---

**Previous:** [[Authentication and Authorization]] | **Next:** [[Admin Socket Routes]]
