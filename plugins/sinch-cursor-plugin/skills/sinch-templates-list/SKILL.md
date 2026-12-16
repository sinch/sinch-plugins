---
name: sinch-templates-list
description: "List message templates from Sinch Template Management API (V2)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/templates/list.md
---
# List Message Templates

List the message templates for your project: omni-channel templates (managed by Sinch, Template Management API V2) and,
on request, WhatsApp channel-specific templates (managed by Meta).

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--format` / `-f`: Output format (table or json) - optional, default table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: use default format (table). Otherwise parse --format.

1. Validate: --format (table|json).

2. Call the `list-messaging-templates` tool from the `sinch` MCP server (no parameters). It returns omni-channel
   templates for the configured region only. If the user asked for WhatsApp templates or "all" templates, also call the
   `list-whatsapp-templates` tool from the `sinch` MCP server (no parameters); otherwise mention that WhatsApp templates
   are listed separately and offer to fetch them.

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. Format the result: table (id, description, default translation, version, translation count for omni-channel; name,
   language, category, state for WhatsApp) or the tool's JSON. Display "✅ Templates listed" with the count and the
   region the tool reports.

5. If a tool returns `success: false`, show its error message (it may include a region hint).

## Examples

```
/sinch:api:templates:list
/sinch:api:templates:list --format=json
```

## API Reference

- **MCP tool**: `list-messaging-templates` (sinch server); `list-whatsapp-templates` (sinch server) for WhatsApp
- **Documentation**: https://developers.sinch.com/docs/conversation/templates/
