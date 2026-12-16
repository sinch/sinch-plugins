---
name: sinch-webhooks-delete
description: "Delete a webhook from your Sinch Conversation app"
license: Apache-2.0
argument-hint: --id=<webhook-id>
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/webhooks/delete.md
---
# Delete Webhook

Delete a webhook from your Sinch Conversation app. This will stop all event notifications to the webhook's target URL.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--id` / `-i`: Webhook ID to delete (required)

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty or no meaningful arguments provided, enter interactive mode:
     * First, call the `list-webhooks` tool from the `sinch` MCP server to help the user choose
     * Ask: "🆔 Which webhook ID do you want to delete?"
     * Use the provided answer as the webhook_id for the following steps
   - If arguments are provided, proceed directly to step 1

1. Parse and validate arguments from the request or interactive input:
   - Validate that `--id` is provided and non-empty

2. Call the `get-webhook` tool from the `sinch` MCP server with `webhookId` to verify the webhook exists. If it is not
   found, report: "Webhook with ID '{webhook_id}' not found" and stop.

3. Before calling the delete tool, show a summary and ask for confirmation:
   - what will happen: permanently delete this webhook; event notifications to its target URL stop immediately,
   - Webhook ID, Target URL and Triggers (from step 2).
   Ask: "Reply **yes** to delete this webhook, or anything else to cancel." Call the tool only after the user replies
   with an explicit yes in a separate message. Treat any other reply as cancel and report "Webhook deletion
   cancelled". Never skip this step, whatever flags or arguments were passed.

4. Call the `delete-webhook` tool from the `sinch` MCP server with `webhookId`. Pass `region` only if the user
   supplied it.

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

6. Report the result:
   - On success: "✅ Webhook deleted successfully" with the deleted webhook ID
   - If the tool returns `success: false`, display its error message

## Examples

Delete a webhook:
```
/sinch:api:webhooks:delete --id=01E9WEBHOOK123
```

Using short flags:
```
/sinch:api:webhooks:delete -i 01E9WEBHOOK123
```

## API Reference

- **MCP tool**: `delete-webhook` (sinch server); `get-webhook` and `list-webhooks` (sinch server) to look it up
- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Webhooks/#tag/Webhooks/operation/Webhooks_DeleteWebhook

## Confirmation Display Example

```
⚠️  You are about to permanently delete this webhook:

Webhook ID: 01E9WEBHOOK123
Target URL: https://example.com/webhook
Triggers: MESSAGE_DELIVERY, MESSAGE_INBOUND

Reply **yes** to delete this webhook, or anything else to cancel.
```

## Notes

- Deletion is permanent and cannot be undone
- All event notifications to this webhook will stop immediately
- Consider updating instead of deleting if you just need to change the configuration (an empty trigger list
  disables events without deleting the webhook)
