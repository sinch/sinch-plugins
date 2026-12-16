---
name: sinch-templates-delete
description: "Delete a message template via Sinch Template Management API (V2)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/templates/delete.md
---
# Delete Message Template

Delete a message template. WhatsApp templates are deleted by name through the `sinch` MCP server. Omni-channel Sinch
templates (Template Management API V2, deleted by ID) can't be deleted through the plugin's MCP server yet; the command
explains where to delete them instead.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--id` / `-i`: Omni-channel template ID to delete
- `--name` / `-n`: WhatsApp template name to delete
- `--language` / `-l`: WhatsApp language code (e.g. EN_US) - optional; if omitted, all languages of the name are deleted

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask whether it is a WhatsApp template (by name) or an omni-channel template (by ID).
   Optionally list templates with the `list-whatsapp-templates` or `list-messaging-templates` tool from the `sinch`
   MCP server to help the user choose. Otherwise parse.

1. Validate: either --name (WhatsApp) or --id (omni-channel) is provided and non-empty.

2. **WhatsApp templates**: before calling the tool, show a summary and ask for confirmation:
   - what will happen: delete WhatsApp template `{name}`, either one language (`{language}`) or ALL its languages,
   - whether anything submitted to Meta will be deleted: deleting ALL languages removes drafts and submitted
     variants alike; for one language, ask if unknown whether it was submitted, and if it was, say in the summary
     that the submitted variant will be deleted (the call then passes `deleteSubmitted: true`),
   - that the name can't be reused for the same language for 30 days after an approved variant is deleted.
   Ask: "Reply **yes** to delete this template, or anything else to cancel." Call the tool only after the user replies
   with an explicit yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or
   arguments were passed.

3. After a yes:
   - with `--language`: call the `delete-single-whatsapp-template-language` tool from the `sinch` MCP server with
     `templateName`, `languageCode` and, only if the user confirmed deleting a submitted template, `deleteSubmitted: true`;
   - without `--language`: call the `delete-all-whatsapp-template-languages` tool from the `sinch` MCP server with
     `templateName`.

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

5. On success: "✅ Template deleted". On error (for example not found, or a submitted template without
   `deleteSubmitted`), show the tool's error message.

6. **Omni-channel templates (by ID)**: this action isn't available through the plugin's Sinch MCP server yet. Do not
   call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Summarise what
   the user asked for (template ID), then point them to where they can do it: the Conversation API templates section at
   https://dashboard.sinch.com and the template docs at https://developers.sinch.com/docs/conversation/templates/.

## Examples

```
/sinch:api:templates:delete --name=order_ready --language=EN_US
/sinch:api:templates:delete --name=order_ready
/sinch:api:templates:delete --id=01F8MECHZX3TBDSZ7XRADM79XE
```

## API Reference

- **MCP tool**: `delete-single-whatsapp-template-language` / `delete-all-whatsapp-template-languages` (sinch server)
- **Omni-channel templates**: no `sinch` MCP tool yet; use the Sinch dashboard
- **Documentation**: https://developers.sinch.com/docs/conversation/templates/
