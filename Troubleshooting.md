# Troubleshooting

## Daemon does not start - "config validation failed"

matfix prints every configuration problem at once. Read the full error output. Common causes:

- Missing required field (`account_id`, `homeserver_url`, `user_id`, `access_token`, `server.bind_addr`, `database.path`, `admin.socket_path`).
- `queue.concurrency` set to 0 or negative.
- `crypto.trust_policy` not `"tofu"` or `"allowlist"`.
- `logging.format` not `"json"` or `"text"`.

## Daemon exits immediately at startup

All configured accounts failed to connect. Check:

- Homeserver URL is reachable from the daemon host.
- `access_token` is valid and not expired.
- `device_id` matches the token's device.
- Network/firewall rules allow outbound HTTPS to the homeserver.

Inspect the `GET /health/ready` response (or `matfixctl accounts`) after startup to see per-account error messages.

## /health/ready returns 503

At least one account connected but the readiness check still fails when **zero** accounts are available. See the `accounts` map in the response for per-account status:

```json
{ "status": "not_ready", "accounts": { "bot": "failed" } }
```

## API request returns 401 Unauthorized

- The `Authorization: Bearer` header is missing or malformed.
- The key has been revoked (`matfixctl keys list` shows a non-null `revoked_at`).
- The key value was rotated and the old value is being used.

## API request returns 403 Forbidden

The key's `routes`, `accounts`, or `rooms` restrictions do not allow this request. Check the key's permissions with `matfixctl keys list` and recreate or rotate it with broader permissions if needed.

## POST /v1/send returns 400 "destination not found"

- Room alias `#alias:server` could not be resolved on the homeserver.
- User ID `@user:server` does not exist on the homeserver (DM creation failed).
- Double-check the destination value and homeserver reachability.

## POST /v1/send returns 400 "file attachment exceeds 50 MiB limit"

Reduce the file size or pre-compress before submitting. The hard cap is enforced before the job is enqueued.

## Messages are queued but never delivered

Check:

1. `matfixctl queue` - are jobs stuck in `sending` (possible crash recovery issue)? Restart the daemon; it will reset them to `queued`.
2. `matfixctl queue` - are jobs in `dead_letter`? All retries are exhausted. Check `matfixctl queue dead-letter` for error details.
3. `matfixctl accounts` - is the target account available? Workers cannot deliver for unavailable accounts.
4. Homeserver federation issues - the remote server may be temporarily unreachable. Jobs will retry automatically with exponential backoff.

## Dead-letter jobs

Jobs in `dead_letter` have exhausted all configured retries. To investigate and resolve:

1. Run `matfixctl queue dead-letter` to view failed jobs and their last recorded error.
2. Fix the underlying cause (homeserver unreachable, bot invited/joined to room, account token refreshed, etc.).
3. Reschedule the job for immediate retry:
   ```sh
   # Redrive a single job by ID
   matfixctl queue redrive <job-id>

   # Redrive all dead-lettered message jobs (optionally by account)
   matfixctl queue redrive-all
   matfixctl queue redrive-all --account bot
   ```

## Inbound events are not received

- Ensure the account's sync loop is running: `matfixctl accounts` should show `available: true`.
- Confirm the bot account is a member of the target room.
- For encrypted rooms, verify `crypto.trust_policy` is correct and that device sessions have been established.
- Check that `timeout_seconds` in the `receive` request is long enough.

## Encrypted messages cannot be decrypted

Possible causes:

- The daemon was offline when the Megolm session was created by the sender. Configure `recovery_key` to restore sessions from key backup.
- The sender's device has rotated its Megolm session since last contact.
- The bot account was not in the room when the session was shared.

The `undecryptable_handling: log` setting means events whose body cannot be decrypted will still appear in `receive` responses - check for a non-empty `event_id` but empty `body`.

## Admin socket / named pipe connection refused

- Check that the daemon is running.
- Verify the socket or pipe path:
  - Linux/macOS: `matfixctl --socket /path/to/admin.sock accounts`
  - Windows: `matfixctl.exe --socket \\.\pipe\matfix-admin accounts`
- On Linux/macOS, check filesystem permissions on the socket file:
  ```sh
  ls -la /run/matfix/admin.sock
  ```
  The calling user must have read and write permission.
- On Windows, run `matfixctl.exe` from an elevated Administrator prompt or under the same user account running `matfix.exe` (access is restricted by SDDL ACL to `SYSTEM`, `Administrators`, and the daemon's user SID). If the Windows Service fails to start, inspect `logging.file` or Windows Event Viewer (Application log, source `matfix`).

## Metrics endpoint is not available

The metrics server binds to `observability.metrics_bind` (default `:9090`), which is a **separate port** from the HTTP API. Ensure nothing else is bound to that port and that your Prometheus instance can reach it.

---

**Previous:** [[Outbound Delivery Lifecycle]] | [[Home]]
