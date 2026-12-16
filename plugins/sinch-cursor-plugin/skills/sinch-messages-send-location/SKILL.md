---
name: sinch-messages-send-location
description: "Send a location message via Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send-location.md
---
# Send Location Message

Send a location (latitude, longitude, optional label) to a recipient via the Sinch Conversation API. Supported on RCS, WhatsApp, and other channels that support location sharing.

**IMPORTANT: Do NOT generate script files. Use the `sinch` MCP server tools as described below.**

## Input

- `--to` / `-t`: Recipient phone number (E.164) - required
- `--lat` / `-y`: Latitude (decimal) - required
- `--lon` / `-x`: Longitude (decimal) - required
- `--label` / `-l`: Optional label for the location (e.g. "Store downtown")
- `--channel` / `-c`: Channel (RCS, WHATSAPP) - optional, default RCS

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for recipient, latitude, longitude, and optional label. Otherwise parse.

1. Validate: --to (E.164), --lat (valid number -90 to 90), --lon (valid number -180 to 180). Optional: --label, --channel.

2. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: send a location message,
   - recipient, channel, sender if known, and the coordinates and label,
   - note that the message is billable.

   Ask: "Reply **yes** to send, or anything else to cancel." Call the tool only after the user replies with an explicit
   yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were
   passed.

3. Call the `send-location-message` tool from the `sinch` MCP server with:
   - `recipient`: the `--to` number
   - `channel`: a one-item list, e.g. `["RCS"]`
   - `address`: an object with `lat`, `long`, and `title` set to the `--label` (or "Location" if no label). The tool
     ignores the coordinates unless `title` is set, so always send it. Also set `label` when `--label` was given.

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

5. On success: "✅ Location message sent!" with message ID. Display tool errors clearly.

## Examples

```
/sinch:api:messages:send-location --to=+14155551234 --lat=37.7749 --lon=-122.4194
/sinch:api:messages:send-location -t +14155551234 -y 55.61 -x 13.00 --label="Sinch HQ"
```

## API Reference

- MCP tool: `send-location-message` (sinch server)
- **Message type**: location_message (latitude, longitude, title)
- **Documentation**: https://developers.sinch.com/docs/conversation/message-types

## Notes

- Not all channels support location; RCS and WhatsApp typically do. Unsupported channels may return an error.
