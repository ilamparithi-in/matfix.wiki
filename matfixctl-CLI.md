# matfixctl CLI

`matfixctl` communicates with the daemon over the admin UNIX socket. It is the recommended way to manage API keys and inspect runtime state.

```sh
matfixctl [--socket <path>] <command>
```

| Global flag | Default | Description |
|---|---|---|
| `--socket` | `/run/matfix/admin.sock` | Path to the admin socket |

## Keys

### Create

```sh
matfixctl keys create --name <name> [options]
```

| Flag | Default | Description |
|---|---|---|
| `--name` | _(required)_ | Human-readable key label |
| `--accounts` | any | Comma-separated account IDs |
| `--routes` | any | Comma-separated routes: `send,receive,ask,admin` |
| `--rooms` | any | Comma-separated room IDs |
| `--event-types` | any | Comma-separated event types |
| `--rate-limit` | 0 (server default) | Requests/second limit |

Example:

```sh
matfixctl keys create \
  --name "webhook-service" \
  --routes send,receive \
  --accounts bot \
  --rate-limit 20
```

Output:

```
Key ID:     f47ac10b-58cc-4372-a567-0e02b2c3d479
Name:       webhook-service
Key:        a1b2c3d4e5f6...
            (save this - it will not be shown again)
Created At: 2026-05-25T10:00:00Z
```

### List

```sh
matfixctl keys list
```

Outputs a table showing key IDs, names, creation times, revocation times, and route scopes. The key value is never shown.

### Revoke

```sh
matfixctl keys revoke <id>
```

### Rotate

```sh
matfixctl keys rotate <id>
```

Outputs the new key in the same format as `keys create`.

## Accounts

```sh
matfixctl accounts
```

Shows the availability status of each configured Matrix account.

## Queue

```sh
matfixctl queue
```

Shows the count of outbound jobs in `queued`, `sending`, `failed`, and `dead_letter` states.

## Subscriptions

```sh
matfixctl subscriptions
```

Shows the number of active `ask` and `receive` long-poll subscriptions.

---

**Previous:** [[Admin Socket Routes]] | **Next:** [[Message Types]]
