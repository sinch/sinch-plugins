---
name: sinch-provisioning-setup
description: "List or manage WhatsApp/RCS senders via Sinch Provisioning API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/provisioning/setup.md
---
# Provisioning — Senders (WhatsApp, RCS)

List senders (WhatsApp Business, RCS agents) or get setup guidance for the Sinch Provisioning API. Senders must be provisioned before sending messages on those channels.

**IMPORTANT: Do NOT generate script files. Use the `sinch` MCP server tools as described below.**

## Input

- `--action` / `-a`: list, get, or help - optional, default list
- `--sender-id` / `-i`: Sender ID (for get) - optional
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask "List senders, get one by ID, or show setup help?" Otherwise parse.

1. Validate: --action (list|get|help), --sender-id required for get.

2. If list:
   - RCS: call the `list-rcs-senders` tool from the `sinch` MCP server (pass `pageToken` from a previous response to
     get the next page). Display a table (id, state, region, useCase) or JSON.
   - WhatsApp: the `sinch` MCP server has no tool that lists WhatsApp senders. Call the `get-whatsapp-account` tool
     (no parameters) to show the WhatsApp Business Account (state, WABA ID, business details), and say that the
     sender list itself is in the WhatsApp area at https://dashboard.sinch.com.

3. If get: call the `get-rcs-sender` tool from the `sinch` MCP server with `senderId`. This works for RCS senders only.
   Show the sender details but do not print the `authToken` value (it is a credential). For a WhatsApp sender ID, say
   it isn't available through the plugin's Sinch MCP server yet and point to the WhatsApp area at
   https://dashboard.sinch.com.

4. If help: display short guidance (no tool call): create the sender via Meta Embedded Sign-Up (WhatsApp) or the RCS
   sender flow in the dashboard, verify the number, register the sender; link to the Sinch docs below.

5. If the `sinch` MCP server or a tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

6. "✅ Senders listed" or "✅ Sender details". Display tool errors (not found, permission denied) clearly.

## Examples

```
/sinch:api:provisioning:setup
/sinch:api:provisioning:setup --action=get --sender-id=SENDER_ID
/sinch:api:provisioning:setup --action=help
```

## API Reference

- MCP tools: `list-rcs-senders`, `get-rcs-sender`, `get-whatsapp-account` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/provisioning/
