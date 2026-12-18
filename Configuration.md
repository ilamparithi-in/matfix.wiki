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
  # Default: /run/matfix/admin.sock (Linux), /tmp/matfix/admin.sock (macOS), \\.\pipe\matfix-admin (Windows)
  socket_path: /run/matfix/admin.sock

queue:
  concurrency: 4

crypto:
  trust_policy: tofu

logging:
  level: info
  format: json
  # file: ""  # Optional log file path (recommended for Windows Services)
```

Relative paths for `database.path` (excluding `:memory:` and `file:` URIs), `logging.file`, and `webhooks.file` are resolved against the configuration file's directory. Missing parent directories for `database.path` and `logging.file` are created automatically on startup.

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

The full, annotated reference configuration is maintained directly in [`config.example.yaml`](https://github.com/ilamparithi-in/matfix/blob/main/config.example.yaml).

> **Important:** Make sure you are viewing the version of `config.example.yaml` that corresponds to the specific release tag or commit of matfix you have deployed (switch the branch or tag selector on GitHub if running a version other than latest `main`).

## Environment variable overrides

Each variable is checked only when set; unset variables leave the file value (or default) intact.

| Environment variable | Config field |
|---|---|
| `MATFIX_SERVER_BIND_ADDR` | `server.bind_addr` |
| `MATFIX_DATABASE_DRIVER` | `database.driver` |
| `MATFIX_DATABASE_PATH` | `database.path` |
| `MATFIX_ADMIN_SOCKET_PATH` | `admin.socket_path` |
| `MATFIX_LOGGING_LEVEL` | `logging.level` |
| `MATFIX_LOGGING_FORMAT` | `logging.format` |
| `MATFIX_LOGGING_FILE` | `logging.file` |
| `MATFIX_OBSERVABILITY_METRICS_BIND` | `observability.metrics_bind` |
| `MATFIX_OBSERVABILITY_HEALTH_PATH` | `observability.health_path` |
| `MATFIX_WEBHOOKS_FILE` | `webhooks.file` |

---

**Previous:** [[Overview and Installation]] | **Next:** [[Running the Daemon]]
