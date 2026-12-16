---
name: sinch-messages-send-media
description: "Send a media message (image, video, document) via Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send-media.md
---
# Send Media Message

Send a media message (image, video, audio, or document) to a recipient using the Sinch Conversation API. Supports SMS (MMS), RCS, WhatsApp, and other channels that support media.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--to` / `-t`: Recipient phone number (E.164 format) - required
- `--url` / `-u`: Public URL of the media file - required
- `--channel` / `-c`: Channel (SMS, RCS, WHATSAPP, MMS) - optional, defaults to SMS
- `--caption` / `-C`: Optional caption text for the media (not supported by the MCP tool; see step 2)

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty, enter interactive mode: ask for recipient, media URL, channel, and optional caption
   - If arguments provided, proceed to step 1

1. Parse and validate: `--to` (E.164), `--url` (valid HTTPS URL), `--channel` (default SMS, uppercase), optional `--caption`.

2. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: send a media message,
   - recipient, channel, sender if known, and the media URL,
   - if `--caption` was given: say the `send-media-message` tool has no caption field, so the caption will not be sent,
   - note that the message is billable.

   Ask: "Reply **yes** to send, or anything else to cancel." Call the tool only after the user replies with an explicit
   yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were
   passed.

3. Call the `send-media-message` tool from the `sinch` MCP server with `recipient` (the `--to` number), `url` (the media
   URL) and `channel` (a one-item list, e.g. `["MMS"]`).

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

5. On success: display "✅ Media message sent successfully!" with message ID, recipient, channel. On a tool error,
   display the error clearly; on validation failure, say what needs to be fixed.

## Examples

```
/sinch:api:messages:send-media --to=+14155551234 --url=https://example.com/image.jpg
/sinch:api:messages:send-media -t +14155551234 -u https://example.com/video.mp4 --channel=RCS
```

## API Reference

- MCP tool: `send-media-message` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/conversation/message-types

## Notes

- Media URL must be publicly accessible (HTTPS). MMS has ~1MB limit; RCS/WhatsApp support larger files.
- Channel must support media (SMS uses MMS where available).
