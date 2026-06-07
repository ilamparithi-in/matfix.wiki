# Outbound Delivery Lifecycle

Every outbound message moves through the following states:

```mermaid
stateDiagram-v2
    [*] --> accepted

    accepted --> queued

    queued --> sending

    sending --> sent
    sending --> failed

    failed --> queued : retry scheduled
    failed --> dead_letter : retries exhausted

    sent --> acknowledged

    acknowledged --> [*]
    dead_letter --> [*]
```

| State | Description |
|---|---|
| `accepted` | Job created by the submission manager |
| `queued` | Waiting for a worker |
| `sending` | Being delivered to the homeserver |
| `sent` | Homeserver accepted the event |
| `acknowledged` | Delivery confirmed |
| `failed` | Delivery attempt failed; scheduled for retry |
| `dead_letter` | Exhausted all retries; manual intervention required |

Jobs in `sending` at the time of a crash are automatically reset to `queued` at next startup.

Idempotency keys prevent duplicate submissions: if you submit a request with an `idempotency_key` that already exists in the database, the original `job_id` is returned immediately without creating a new job.

---

**Previous:** [[End-to-End Encryption]] | **Next:** [[Troubleshooting]]
