---
name: sinch-contacts-list
description: "List or search contacts in Sinch Conversation API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/contacts/list.md
---
# List Contacts

List or search contacts for your Sinch Conversation API project. Contacts represent end-users with channel identities (phone, WhatsApp, etc.).

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--channel` / `-c`: Filter by channel (SMS, WHATSAPP, RCS) - optional
- `--page-size` / `-n`: Results per page - optional, default 20
- `--page-token` / `-p`: Pagination token - optional
- `--format` / `-f`: Output format (table or json) - optional, default table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: use defaults (table, page-size 20). Otherwise parse.

1. Validate: optional --channel, --page-size, --page-token, --format.

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise what the user asked for (filters and page size), then point them to where they can do it: the
   Conversation API area at https://dashboard.sinch.com and the Conversation API Contacts docs at
   https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Contacts/.

4. If the user wants to automate it, point them to the API reference link below; do not write the request for them
   with credentials filled in.

## Examples

```
/sinch:api:contacts:list
/sinch:api:contacts:list --channel=WHATSAPP --page-size=50
/sinch:api:contacts:list -f json
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Contacts/
