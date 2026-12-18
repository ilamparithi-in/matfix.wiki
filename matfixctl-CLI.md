# matfixctl CLI

`matfixctl` communicates with the daemon over the admin UNIX socket or Windows named pipe. It is the recommended way to manage API keys and inspect runtime state.

```sh
matfixctl [--socket <path>] <command>
```

| Global flag | Default | Description |
|---|---|---|
| `--socket` | `/run/matfix/admin.sock` (Linux) / `/tmp/matfix/admin.sock` (macOS) / `\\.\pipe\matfix-admin` (Windows) | Path to the admin socket or named pipe |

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

Inspect and manage the outbound message queue.

### Status

```sh
matfixctl queue
```

Shows the count of outbound message jobs in `queued`, `sending`, `failed`, and `dead_letter` states.

### Dead Letter Jobs

```sh
# List dead-lettered message jobs across all accounts
matfixctl queue dead-letter

# Filter by account ID or limit results
matfixctl queue dead-letter --account bot --limit 20
```

### Redrive Dead-Letter Jobs

```sh
# Redrive a single message job by ID
matfixctl queue redrive <job-id>

# Redrive all dead-lettered message jobs (optionally by account)
matfixctl queue redrive-all
matfixctl queue redrive-all --account bot
```

## Subscriptions

```sh
matfixctl subscriptions
```

Shows the number of active `ask` and `receive` long-poll subscriptions.

## Webhooks

Manage outbound webhook forwarding rules and retry queues.

### List

```sh
matfixctl webhooks list
```

Displays a table with rule IDs, destination URLs, target room filters, and event type filters.

### Inspect

```sh
matfixctl webhooks inspect <id>
```

Prints the full JSON definition of a single configured webhook rule.

### Create or Update

```sh
matfixctl webhooks create -f <path-or-->
```

Reads a YAML or JSON file containing a single webhook rule definition (or `-` for stdin) and applies it atomically to `webhooks.yaml`.

```sh
matfixctl webhooks create -f webhook-deploy.yaml
```

### Delete

```sh
matfixctl webhooks delete <id>
```

Removes the rule from `webhooks.yaml` and unregisters it from memory.

### Reload

```sh
matfixctl webhooks reload
```

Forces an immediate reload of `webhooks.yaml` from disk.

### Queue Status

```sh
matfixctl webhooks queue
```

Shows counts of webhook jobs in `Sending`, `Failed (retrying)`, and `Dead Letter` states.

### Redrive Dead-Letter Jobs

Reschedule dead-lettered jobs for immediate retry:

```sh
# Redrive a single job by delivery ID
matfixctl webhooks redrive <delivery-id>

# Redrive all dead-lettered webhook deliveries
matfixctl webhooks redrive-all
```

---

**Previous:** [[Admin Socket Routes]] | **Next:** [[Message Types]]
