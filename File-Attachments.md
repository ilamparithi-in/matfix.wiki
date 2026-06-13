# File Attachments

## Sending a file

Set `message.type` to `"file"` and include a `file` object:

```json
{
  "type": "file",
  "body": "Quarterly report",
  "file": {
    "data":      "<standard base64, no line breaks>",
    "mime_type": "application/pdf",
    "filename":  "report.pdf"
  }
}
```

`body` is optional for file attachments and is sent as the visible Matrix media
caption. `formatted_body` is also supported for HTML-formatted captions, but it
must be paired with `body`. When no caption is provided, matfix keeps the
previous behavior and uses `filename` as the Matrix `body` fallback.

Optional metadata fields for images and video:

```json
{
  "width":    1920,
  "height":   1080,
  "duration": 3600
}
```

`duration` is in **milliseconds**.

**Hard limit:** decoded file size must not exceed **50 MiB** (52 428 800 bytes). Requests exceeding this limit receive `400 Bad Request` before the job is queued.

matfix infers the Matrix message type from the MIME type:

| MIME prefix | Matrix type |
|---|---|
| `image/*` | `m.image` |
| `audio/*` | `m.audio` |
| `video/*` | `m.video` |
| anything else | `m.file` |

In encrypted rooms the file is encrypted client-side before upload; key material is stored in the Matrix event and remains opaque to the homeserver.

## Receiving a file

When an inbound message carries an attachment, the `attachment` field is populated:

```json
{
  "event_id":  "$abc:example.org",
  "type":      "inbound.message",
  "body":      "report.pdf",
  "attachment": {
    "url":       "mxc://example.org/abc123",
    "mime_type": "application/pdf",
    "filename":  "report.pdf",
    "size":      204800,
    "encrypted_file": null
  }
}
```

For attachments from **encrypted rooms**, `url` is null and `encrypted_file` is populated:

```json
{
  "encrypted_file": {
    "url":     "mxc://example.org/enc456",
    "key":     "<base64url AES-256-CTR key>",
    "iv":      "<base64 IV>",
    "sha256":  "<base64 ciphertext hash>",
    "version": "v2"
  }
}
```

**matfix surfaces the URL and key material only.** Your application is responsible for downloading the ciphertext from the MXC URL and decrypting it locally using the `key`, `iv`, and `sha256` fields.

---

**Previous:** [[Inbound Event Filters]] | **Next:** [[End-to-End Encryption]]
