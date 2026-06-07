# End-to-End Encryption

matfix fully supports Matrix E2EE (Olm + Megolm) via mautrix-go. No configuration beyond `crypto.trust_policy` is needed for most deployments.

## Trust policy

| Value | Behaviour |
|---|---|
| `tofu` | Automatically trust the first device seen for each Matrix user (Trust On First Use). Subsequent key changes emit a warning. Recommended for bots. |
| `allowlist` | Only trust devices that appear in a pre-configured allowlist. Use in high-security environments. |

## Key backup restore

If an account's `recovery_key` is set, matfix restores Megolm sessions from the homeserver's key backup at startup. This allows decryption of messages sent while the daemon was offline.

```yaml
accounts:
  - id: bot
    recovery_key: "EsT... (your SSSS recovery key)"
```

Key backup **upload** is not performed - matfix only restores from backup, it does not contribute to it.

## Undecryptable events

When an inbound event cannot be decrypted (for example, because the sender's session was established before the daemon started and no backup is available), matfix:

1. Logs the failure with the event ID and room ID.
2. Exposes the event metadata (event ID, sender, room, timestamp) without the body.
3. Does **not** crash or stop the sync loop.

---

**Previous:** [[File Attachments]] | **Next:** [[Outbound Delivery Lifecycle]]
