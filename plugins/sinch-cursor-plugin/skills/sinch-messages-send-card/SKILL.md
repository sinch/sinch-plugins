---
name: sinch-messages-send-card
description: "Send an RCS rich card message via Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send-card.md
---
# Send RCS Card Message

Send a rich card message (title, description, image, optional buttons) to a recipient via the Sinch Conversation API. Best supported on RCS; other channels may receive a transcoded version.

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--to` / `-t`: Recipient phone number (E.164) - required
- `--title` / `-T`: Card title - required
- `--description` / `-d`: Card description text - optional
- `--image-url` / `-i`: URL of card image - optional
- `--choices` / `-C`: Comma-separated button labels (e.g., "Learn More,Contact Us") - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for recipient, title, description, image URL, and optional choices. Otherwise parse arguments.

1. Validate: --to (E.164), --title (non-empty). Optional: description, image-url (HTTPS), choices (comma-separated strings).

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise the card the user asked for (recipient, title, description, image URL, buttons) and make clear that
   nothing has been sent. Then point them to where they can do it: the Conversation API area at
   https://dashboard.sinch.com and the Conversation API message types docs at
   https://developers.sinch.com/docs/conversation/message-types.

4. If the user wants to automate it, point them to the API reference link below; do not write the request for them
   with credentials filled in.

## Examples

```
/sinch:api:messages:send-card --to=+14155551234 --title="Welcome" --description="Thanks for signing up" --image-url=https://example.com/promo.jpg
/sinch:api:messages:send-card -t +14155551234 -T "Sale" -d "50% off" -C "Shop Now,Details"
```

## API Reference

- **Message type**: card_message (title, description, media_message, choices)
- **Documentation**: https://developers.sinch.com/docs/conversation/message-types
- **API reference**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Messages/

## Notes

- RCS channel recommended for full card display. SMS/other channels may get text fallback.
- Choices become clickable buttons.
