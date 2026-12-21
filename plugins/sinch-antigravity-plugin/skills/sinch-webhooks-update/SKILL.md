---
name: sinch-webhooks-update
description: "Update an existing webhook configuration"
license: Apache-2.0
argument-hint: --id=<webhook-id> [--target=<url>] [--triggers=<trigger1,trigger2,...>]
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/webhooks/update.md
---
# Update Webhook

Update an existing webhook's target URL or triggers.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--id` / `-i`: Webhook ID to update (required)
- `--target` / `-t`: New target URL (optional)
- `--triggers` / `-T`: New comma-separated list of triggers (optional; replaces the current list)
- `--secret` / `-s`: Not supported by the `sinch` MCP server. If the user passes it, tell them the signing secret is
  changed in the Sinch dashboard (https://dashboard.sinch.com), and that changing it invalidates the old secret.

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty or no meaningful arguments provided, enter interactive mode:
     * Ask: "🆔 What is the webhook ID you want to update?"
     * Ask: "What would you like to update? (target/triggers/both)"
     * Based on response, ask for the specific new values
     * Use the provided answers as the arguments for the following steps
   - If arguments are provided, proceed directly to step 1

1. Parse and validate arguments from the request or interactive input:
   - Validate that `--id` is provided and non-empty
   - At least one of `--target` or `--triggers` must be provided; otherwise report: "Please provide at least one
     field to update (--target or --triggers)"
   - If `--target` is provided, validate it's a valid HTTPS URL
   - If `--triggers` is provided, parse and validate each trigger against the values the `update-webhook` tool
     accepts

2. Call the `get-webhook` tool from the `sinch` MCP server with `webhookId` to read the current configuration. If it is
   not found, report: "Webhook with ID '{webhook_id}' not found" and stop.

3. Before calling the update tool, show a summary and ask for confirmation:
   - what will happen: update webhook `{webhook_id}` (this overwrites its current configuration),
   - current vs. new target URL (if changing),
   - current vs. new triggers (if changing; the new list replaces the old one completely, and an empty list clears all
     triggers so the webhook stops receiving events).
   Ask: "Reply **yes** to update this webhook, or anything else to cancel." Call the tool only after the user replies
   with an explicit yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or
   arguments were passed.

4. Call the `update-webhook` tool from the `sinch` MCP server with `webhookId`, plus `target` and/or `triggers` (array)
   for the fields being changed. Pass `region` only if the user supplied it.

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

6. Display the updated webhook (ID, target, triggers) and any `warning` the tool returns. If the tool returns
   `success: false`, display its error message.

## Examples

Update webhook target URL:
```
/sinch:api:webhooks:update --id=01E9WEBHOOK123 --target=https://newurl.com/webhook
```

Update webhook triggers:
```
/sinch:api:webhooks:update -i 01E9WEBHOOK123 -T MESSAGE_DELIVERY,MESSAGE_INBOUND,CONVERSATION_START
```

Update both fields:
```
/sinch:api:webhooks:update --id=01E9WEBHOOK123 --target=https://newurl.com/webhook --triggers=MESSAGE_INBOUND
```

## API Reference

- **MCP tool**: `update-webhook` (sinch server); `get-webhook` (sinch server) to read the current configuration
- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Webhooks/#tag/Webhooks/operation/Webhooks_UpdateWebhook

## Notes

- Only the fields you specify will be updated
- Unspecified fields retain their current values
- When updating triggers, you must provide the complete list (not incremental)
- Signing secrets are changed in the Sinch dashboard; changing one invalidates the old secret immediately
- Target URL must be publicly accessible and use HTTPS
