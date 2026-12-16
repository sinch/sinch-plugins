---
name: sinch-messages-send
description: "Send a text message via Sinch Conversation API (SMS/RCS only)"
license: Apache-2.0
argument-hint: --to=<phone> --message=<text> [--channel=SMS|RCS]
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send.md
---
# Send Message

Send a text message to a recipient using the Sinch Conversation API. Currently supports SMS and RCS channels.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--to` / `-t`: Recipient phone number (E.164 format, e.g., +14155551234) - required
- `--message` / `-m`: Text content - required
- `--channel` / `-c`: Channel (SMS or RCS) - optional, defaults to SMS

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty or no meaningful arguments provided, enter interactive mode:
     * Ask: "📱 What is the recipient's phone number? (E.164 format, e.g., +14155551234)"
     * Ask: "💬 What message do you want to send?"
     * Ask: "📡 Which channel? (SMS or RCS, default: SMS)"
     * Use the provided answers as the arguments for the following steps
   - If arguments are provided, proceed directly to step 1

1. Parse and validate arguments from the request or interactive input:
   - Validate that `--to` is provided and in E.164 format (e.g., +14155551234)
   - Validate that `--message` is provided and non-empty
   - If `--channel` is not provided, default to "SMS"
   - Normalize channel to uppercase (sms → SMS, rcs → RCS)
   - Validate that channel is either "SMS" or "RCS" (reject other channels)

2. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: send a text message,
   - recipient, channel, sender if known, and the message text (or a short preview if it is long),
   - note that the message is billable.

   Ask: "Reply **yes** to send, or anything else to cancel." Call the tool only after the user replies with an explicit
   yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were
   passed.

3. Call the `send-text-message` tool from the `sinch` MCP server with:
   - `recipient`: the `--to` number
   - `message`: the `--message` text
   - `channel`: a one-item list with the channel, e.g. `["SMS"]`

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

5. Report the result:
   - On success: "✅ Message sent successfully!" with the message ID, recipient and channel
   - Include the message ID for status tracking

6. Handle errors gracefully:
   - If validation fails, provide clear error messages about what needs to be fixed
   - If the tool returns an error, display it clearly
   - If channel not configured: "Channel not configured in your Conversation app. Please configure the channel in Sinch Dashboard."

## Examples

Send an SMS message:
```
/sinch:api:messages:send --to=+14155551234 --message="Hello"
```

Send an RCS message:
```
/sinch:api:messages:send --to=+14155551234 --message="Hello" --channel=RCS
```

## API Reference

- MCP tool: `send-text-message` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Messages/#tag/Messages/operation/Messages_SendMessage

## Notes

- Phone numbers must be in E.164 format (+country_code + number)
- Ensure your Conversation app has the appropriate channel configured
- SMS is the default channel if not specified
- RCS requires RCS capability to be enabled in your app
- The `send-text-message` tool from the `sinch` MCP server handles API authentication and message sending
