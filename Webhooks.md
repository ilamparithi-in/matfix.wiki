# Webhooks

matfix supports outbound event webhooks to forward matching inbound Matrix events as HTTP `POST` requests to external HTTP services, eliminating the need for client-side polling loops.

## Architecture & Delivery Lifecycle

Outbound webhook dispatching operates on a zero-database happy-path model:

* **Happy path (`2xx`):** Matching inbound events trigger an immediate in-memory HTTP `POST`. If the endpoint responds with `2xx`, zero database writes occur.
* **Failure path (`5xx`, timeout, network error):** If delivery fails, the request payload, headers, and destination URL are written to SQLite (`webhook_queue`) with an initial exponential backoff timestamp.
* **Retries:** A background worker pool acquires due jobs from `webhook_queue`, transitions their state to `sending` to prevent duplicate concurrent deliveries, and retries with exponential backoff and jitter. Successful deliveries are deleted from the database.
* **Dead-letter queue:** Deliveries that exhaust `max_retries` transition to `dead_letter`. Client errors (`4xx`) are immediately dead-lettered to avoid looping on invalid URLs or bad authorization credentials. Dead-lettered jobs can be inspected and redriven via the admin API or `matfixctl`.
* **Crash recovery:** If the daemon terminates while retries are in flight (`sending`), startup recovery automatically resets them to `failed` and reschedules them.

## Configuration (`webhooks.yaml`)

Webhook rules are configured in a standalone YAML file (default `webhooks.yaml`), referenced by `webhooks.file` in `config.yaml` (resolved relative to `config.yaml`, or as an absolute path).

```yaml
webhooks:
  - id: deploy-trigger
    url: "http://127.0.0.1:9000/hooks/deploy"
    secret: "whsec_abcdef123456"
    headers:
      Authorization: "Bearer token-xyz"
      X-Environment: "production"
    timeout: "10s"
    filter:
      room_id:
        include: ["!ops:example.org"]
      event_type:
        include: ["m.room.message"]
      body_regex: "^!deploy"
    retry_policy:
      max_retries: 5
      initial_interval: "5s"
      max_interval: "5m"
```

### Rule Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Unique rule identifier |
| `url` | string | yes | Destination URL (`http://` or `https://`) |
| `secret` | string | no | HMAC key used to generate the `X-Matfix-Signature-256` header |
| `headers` | map[string]string | no | Custom HTTP headers sent with the webhook request |
| `timeout` | string | no | HTTP request timeout duration (e.g. `"5s"`, `"10s"`; default: `webhooks.default_timeout`) |
| `filter` | `FilterNode` | yes | Inbound event filter (see [[Inbound Event Filters]]) |
| `retry_policy` | object | no | Delivery backoff configuration |

### `retry_policy` Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `max_retries` | integer | `5` | Maximum number of delivery attempts |
| `initial_interval` | string | `"5s"` | Initial retry backoff interval (e.g. `"2s"`, `"5s"`) |
| `max_interval` | string | `"1h"` | Maximum retry backoff interval (e.g. `"5m"`, `"1h"`) |

## Outbound Request Format

Webhooks are delivered as HTTP `POST` requests with `Content-Type: application/json`.

### Headers

| Header | Description |
|---|---|
| `X-Matfix-Delivery-ID` | Unique UUID for the delivery attempt |
| `X-Matfix-Webhook-ID` | Configured rule ID |
| `X-Matfix-Event-Type` | Internal event type string (e.g. `inbound.message`) |
| `X-Matfix-Account-ID` | Account ID that received the event |
| `X-Matfix-Signature-256` | `sha256=<hex>` HMAC-SHA256 signature (included when `secret` is set) |
| `User-Agent` | `matfix-webhook/0.1.0` |

Custom headers defined in the rule are applied before system headers and cannot override signature or delivery metadata headers.

### Payload

The body uses the standard `EventPayload` format:

```json
{
  "event_id": "$xyz123...",
  "account_id": "bot",
  "room_id": "!ops:example.org",
  "sender_id": "@alice:example.org",
  "type": "inbound.message",
  "body": "!deploy staging",
  "timestamp": 1716600000000
}
```

## Live Reloading

External modifications to `webhooks.yaml` are detected automatically by a directory filesystem watcher (`fsnotify`) and reloaded with a 100ms debounce window. No daemon restart is required.

Rules can also be reloaded explicitly via `POST /webhooks/reload` on the admin socket or `matfixctl webhooks reload`.

---

**Previous:** [[Inbound Event Filters]] | **Next:** [[File Attachments]]
