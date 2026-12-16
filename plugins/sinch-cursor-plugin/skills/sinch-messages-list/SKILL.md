---
name: sinch-messages-list
description: "List or retrieve messages from Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/messages/list.md
---
# List Messages

List or retrieve messages for a conversation or contact using the Sinch Conversation API. Supports filtering by channel, contact, conversation, and pagination.

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--channel` / `-c`: Channel filter (SMS, RCS, WHATSAPP) - optional
- `--contact-id` / `-C`: Contact ID to list messages for - optional
- `--conversation-id` / `-i`: Conversation ID - optional
- `--page-size` / `-n`: Number of results (default 20) - optional
- `--page-token` / `-p`: Pagination token from previous response - optional
- `--format` / `-f`: Output format (table or json) - optional, default table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask if user wants to list by contact, conversation, or channel; ask for IDs if needed. Otherwise parse.

1. Validate: optional --channel, --contact-id, --conversation-id, --page-size (number), --page-token, --format (table|json).

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise what the user asked for (filters and IDs), then point them to where they can do it: the Conversation API
   area at https://dashboard.sinch.com and the Conversation API Messages docs at
   https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Messages/.

4. If the user wants to automate it, point them to the API reference link below; do not write the request for them
   with credentials filled in.

## Examples

```
/sinch:api:messages:list --channel=SMS --page-size=10
/sinch:api:messages:list --contact-id=CONTACT_ID --format=json
/sinch:api:messages:list -c WHATSAPP -n 20 -f table
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Messages/

## Notes

- messages_source parameter may be needed (DISPATCH vs CONVERSATION) depending on app configuration.
- Use page_token from response for next page.
