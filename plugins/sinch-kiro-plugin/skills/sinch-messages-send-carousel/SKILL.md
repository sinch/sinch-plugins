---
name: sinch-messages-send-carousel
description: "Send an RCS carousel (multiple cards) via Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/send-carousel.md
---
# Send RCS Carousel Message

Send a carousel of multiple rich cards to a recipient via the Sinch Conversation API. Recipient can swipe through cards. Supported primarily on RCS.

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--to` / `-t`: Recipient phone number (E.164) - required
- `--cards` / `-c`: JSON array of card objects, or path to JSON file. Each card: title, description (optional), image_url (optional), choices (optional array of {text, postback_data})

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for recipient and cards (e.g. "Enter cards as JSON array or describe each card: title, description, image URL"). Otherwise parse.

1. Validate: --to (E.164), --cards (valid array of at least one card with title). Parse JSON or structured input into cards array.

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise the carousel the user asked for (recipient, number of cards, each card's title) and make clear that
   nothing has been sent. Then point them to where they can do it: the Conversation API area at
   https://dashboard.sinch.com and the Conversation API message types docs at
   https://developers.sinch.com/docs/conversation/message-types.

4. If the user wants to automate it, point them to the API reference link below; do not write the request for them
   with credentials filled in.

## Examples

```
/sinch:api:messages:send-carousel --to=+14155551234 --cards='[{"title":"Card 1","description":"First","image_url":"https://example.com/1.jpg"},{"title":"Card 2","description":"Second"}]'
```

## API Reference

- **Message type**: carousel_message with cards array
- **Documentation**: https://developers.sinch.com/docs/conversation/message-types
- **API reference**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Messages/

## Notes

- Carousels are best rendered on RCS. Other channels may receive a simplified version.
- Typically 2-10 cards per carousel; check channel limits.
