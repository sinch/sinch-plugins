---
name: sinch-webhooks-list
description: "List all webhooks configured for your Sinch Conversation app"
license: Apache-2.0
argument-hint: [--format=json|table]
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/webhooks/list.md
---
# List Webhooks

List all webhooks configured for your Sinch Conversation app. Webhooks allow you to receive real-time notifications about message events and other activities.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--format` / `-f`: Output format (json or table) - optional, defaults to table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty or no meaningful arguments provided, use default format (table)
   - If user specifies a format preference, use that
   - Proceed to step 1

1. Parse and validate arguments from the request or use defaults:
   - If `--format` is not provided, default to "table"
   - Validate that format is either "json" or "table"
   - Normalize format to lowercase

2. Call the `list-webhooks` tool from the `sinch` MCP server. Pass `appId` or `region` only if the user supplied them;
   otherwise the server's configured Conversation app and region are used. To show a single webhook by ID, call the
   `get-webhook` tool from the `sinch` MCP server with `webhookId` instead.

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. Display the results based on the requested format:
   - **Table format**: Display a formatted table with columns: ID, Target URL, Triggers (comma-separated), Target Type
   - **JSON format**: Display the tool's JSON result

5. Handle errors gracefully:
   - If the tool returns `success: false`, display its error message (it may include a region hint)
   - If no webhooks are found, display: "No webhooks found for this app."

## Examples

List webhooks in table format:
```
/sinch:api:webhooks:list
```

List webhooks in JSON format:
```
/sinch:api:webhooks:list --format=json
```

Using short flag:
```
/sinch:api:webhooks:list -f json
```

## API Reference

- **MCP tool**: `list-webhooks` (sinch server); `get-webhook` (sinch server) for a single webhook
- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Webhooks/#tag/Webhooks/operation/Webhooks_ListWebhooks

## Response Structure

Each webhook object contains:
- `id`: Unique webhook identifier
- `target`: Target URL where events are sent
- `triggers`: Array of event types that trigger the webhook
- `target_type`: Type of target (HTTP, etc.)

## Notes

- Webhooks are scoped to the Conversation app level
- Each webhook can have multiple triggers configured
- Signing secrets are not returned; manage them in the Sinch dashboard (https://dashboard.sinch.com)
- Table format provides a cleaner, easier-to-read view
- JSON format is useful for programmatic processing or detailed inspection
