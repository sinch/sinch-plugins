---
name: sinch-messages-send-choice
description: "Send a choice/quick-reply message (buttons) via Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send-choice.md
---
# Send Choice Message

Send a message with suggested actions (buttons or quick replies) to a recipient via the Sinch Conversation API. Supported on RCS, WhatsApp, and other interactive channels.

**IMPORTANT: Do NOT generate script files. Use the `sinch` MCP server tools as described below.**

## Input

- `--to` / `-t`: Recipient phone number (E.164) - required
- `--message` / `-m`: Main message text shown above choices - required
- `--choices` / `-c`: Comma-separated list of choice labels (e.g., "Yes,No,Maybe") - required
- `--channel` / `-C`: Channel (RCS, WHATSAPP, SMS) - optional, default RCS for best support

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for recipient, message text, and choice labels (comma-separated). Otherwise parse.

1. Validate: --to (E.164), --message (non-empty), --choices (1 to 10 labels, comma-separated). --channel optional,
   default RCS.

2. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: send a choice message,
   - recipient, channel, sender if known, the message text and the choice labels,
   - note that the message is billable.

   Ask: "Reply **yes** to send, or anything else to cancel." Call the tool only after the user replies with an explicit
   yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were
   passed.

3. Call the `send-choice-message` tool from the `sinch` MCP server with:
   - `recipient`: the `--to` number
   - `text`: the `--message` text
   - `choiceContent`: one `{ "text": "<label>" }` entry per choice label
   - `channel`: a one-item list, e.g. `["RCS"]`

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

5. On success: "✅ Choice message sent!" with message ID. Display tool errors clearly.

## Examples

```
/sinch:api:messages:send-choice --to=+14155551234 --message="How can we help?" --choices="Sales,Support,Feedback"
/sinch:api:messages:send-choice -t +14155551234 -m "Confirm order?" -c "Yes,No"
```

## API Reference

- MCP tool: `send-choice-message` (sinch server)
- **Message type**: choice_message (text_message + choices)
- **Documentation**: https://developers.sinch.com/docs/conversation/message-types

## Notes

- Choice count and layout vary by channel (e.g. RCS supports more buttons). The tool accepts up to 10 text choices.
- The tool does not set custom postback_data for choices.
