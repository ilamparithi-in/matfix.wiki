# Configuration

matfix is configured by a YAML file. On startup, after the file is parsed, any `MATFIX_*` environment variables are overlaid on top. Missing required fields cause an immediate fatal error listing all problems at once.

## Minimal working example

```yaml
server:
  bind_addr: ":8080"

accounts:
  - id: bot
    homeserver_url: "https://matrix.example.org"
    user_id: "@bot:example.org"
    access_token: "syt_..."
    device_id: "ABCDEFGHIJ"

database:
  path: /var/lib/matfix/matfix.db

admin:
  socket_path: /run/matfix/admin.sock

queue:
  concurrency: 4

crypto:
  trust_policy: tofu

logging:
  level: info
  format: json
```

## Obtaining credentials

matfix does not perform login - it expects a pre-authenticated session. Obtain `access_token`, `device_id`, and `user_id` from your homeserver once and paste them into the config.

```sh
curl -s -X POST "https://matrix.example.org/_matrix/client/v3/login" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "m.login.password",
    "identifier": { "type": "m.id.user", "user": "bot" },
    "password": "your-password",
    "device_id": "MATFIX01",
    "initial_device_display_name": "matfix"
  }' | jq '{access_token, device_id, user_id}'
```

The three fields in the `jq` output map directly to `access_token`, `device_id`, and `user_id` in the config. Omit `device_id` in the request body if you want the homeserver to generate one for you - note the value it returns.

> **Note:** if the bot account does not exist yet, register it first via your homeserver's admin API (e.g. Synapse's `register_new_matrix_user`) or the Element client.

## Full configuration reference

```yaml
# HTTP API server
server:
  # TCP address to listen on. Plain HTTP only - put TLS in a reverse proxy.
  # Default: ":8080"
  bind_addr: ":8080"

# Matrix accounts. At least one is required.
accounts:
  - # Unique identifier used in API requests as account_id.
    # Required. No default.
    id: bot

    # Base URL of the Matrix homeserver.
    # Required. No default.
    homeserver_url: "https://matrix.example.org"

    # Matrix user ID (@user:server).
    # Required. No default.
    user_id: "@bot:example.org"

    # Long-lived access token (obtained via m.login or registration).
    # Required. No default.
    access_token: "syt_..."

    # Device ID associated with the access token.
    # Required. No default.
    device_id: "ABCDEFGHIJ"

    # SSSS recovery key for restoring Megolm sessions from key backup at startup.
    # Optional. When omitted, key backup restore is skipped for this account.
    recovery_key: ""

# SQLite database
database:
  # Database driver. Currently only "sqlite" is supported.
  # Default: "sqlite"
  driver: sqlite

  # Path to the SQLite database file. Created if it does not exist.
  # Default: "matfix.db"
  path: /var/lib/matfix/matfix.db

# Admin UNIX domain socket
admin:
  # Filesystem path of the UNIX socket.
  # Default: "/run/matfix/admin.sock"
  socket_path: /run/matfix/admin.sock

# Outbound retry policy
retry_policy:
  # Maximum number of delivery attempts before a job is dead-lettered.
  # Default: 5
  max_retries: 5

  # Retry interval growth strategy: "exponential" or "linear".
  # Default: "exponential"
  backoff_policy: exponential

  # Delay before the first retry.
  # Accepts Go duration strings: "500ms", "1s", "2m".
  # Default: "1s"
  initial_interval: "1s"

  # Upper bound on the retry delay.
  # Default: "5m"
  max_interval: "5m"

  # Retry count at which a job is permanently moved to the dead-letter state.
  # Ignored when max_retries is lower. Default: 5
  dead_letter_threshold: 5

# Outbound worker pool
queue:
  # Number of concurrent worker goroutines pulling from the queue.
  # Must be > 0. Default: 4
  concurrency: 4

  # Maximum number of jobs in the queue per account before new submissions
  # are rejected. Default: 1000
  depth_limit: 1000

# End-to-end encryption
crypto:
  # Device verification strategy.
  # "tofu"      - trust the first device seen for each Matrix user (recommended for bots).
  # "allowlist" - only trust devices that appear in a pre-configured list.
  # Default: "tofu"
  trust_policy: tofu

  # What to do when an inbound event cannot be decrypted.
  # "log" - log the failure and surface the undecryptable event metadata.
  # Default: "log"
  undecryptable_handling: log

# Structured logging
logging:
  # Log level: "debug", "info", "warn", "error".
  # Default: "info"
  level: info

  # Log format: "json" or "text".
  # Default: "json"
  format: json

  # Redact potentially sensitive values (access tokens, user IDs) from logs.
  # Default: true
  redact: true

# Observability
observability:
  # Address for the Prometheus metrics scrape endpoint (/metrics).
  # Default: ":9090"
  metrics_bind: ":9090"

  # Base path for health endpoints. Currently informational only.
  # Default: "/health"
  health_path: /health
```

## Environment variable overrides

Each variable is checked only when set; unset variables leave the file value (or default) intact.

| Environment variable | Config field |
|---|---|
| `MATFIX_SERVER_BIND_ADDR` | `server.bind_addr` |
| `MATFIX_DATABASE_DRIVER` | `database.driver` |
| `MATFIX_DATABASE_PATH` | `database.path` |

---

**Previous:** [[Overview and Installation]] | **Next:** [[Running the Daemon]]
