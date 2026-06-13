# Message Types

The `message.type` field in send, ask, and receive requests selects the Matrix event variant.

## text

Plain-text message (`m.text`).

```json
{
  "type": "text",
  "body": "Hello, world!"
}
```

## html

HTML-formatted message (`m.text` with `format: org.matrix.custom.html`). The `body` field is the mandatory plain-text fallback.

```json
{
  "type": "html",
  "body": "Hello, world!",
  "formatted_body": "<b>Hello</b>, world!"
}
```

HTML content is sanitized before sending.

## reply

A message that quotes and replies to an existing event.

```json
{
  "type": "reply",
  "in_reply_to": "$abc123:example.org",
  "body": "I agree.",
  "formatted_body": "<b>I agree.</b>"
}
```

| Field | Required | Description |
|---|---|---|
| `in_reply_to` | yes | Event ID of the message being replied to |
| `body` | yes | Plain-text reply body |
| `formatted_body` | no | HTML-formatted reply body |

## reaction

React to an event with an emoji or text.

```json
{
  "type": "reaction",
  "target_event_id": "$abc123:example.org",
  "key": "👍"
}
```

## edit

Replace the body of a previously sent event.

```json
{
  "type": "edit",
  "target_event_id": "$abc123:example.org",
  "body": "Corrected text.",
  "formatted_body": "<i>Corrected text.</i>"
}
```

## redaction

Remove an event from the room.

```json
{
  "type": "redaction",
  "target_event_id": "$abc123:example.org",
  "reason": "Sent by mistake"
}
```

## file

Upload and send a file, image, audio clip, or video. See [[File Attachments]] for full details.

```json
{
  "type": "file",
  "body": "Photo from the site visit",
  "file": {
    "data": "<base64-encoded bytes>",
    "mime_type": "image/png",
    "filename": "screenshot.png",
    "width": 1920,
    "height": 1080
  }
}
```

For media captions, set the top-level `body` field. Optional
`formatted_body` may be used for an HTML-formatted caption when `body` is also
provided. If `body` is omitted, matfix uses `file.filename` as the Matrix
fallback body.

---

**Previous:** [[matfixctl CLI]] | **Next:** [[Inbound Event Filters]]
