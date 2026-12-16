---
name: sinch-webhooks-create
description: "Create a new webhook for your Sinch Conversation app"
license: Apache-2.0
argument-hint: --target=<url> --triggers=<trigger1,trigger2,...>
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/webhooks/create.md
---
# Create Webhook

Create a new webhook to receive real-time notifications about message events and other activities from Sinch Conversation API.

**IMPORTANT: Do NOT generate script files. Do NOT create Python/JavaScript files. Use the `sinch` MCP server tools as described below.**

## Input

- `--target` / `-t`: Target URL where webhook events will be sent (required)
- `--triggers` / `-T`: Comma-separated list of event triggers (required)
- `--secret` / `-s`: Not supported by the `sinch` MCP server. If the user passes it, tell them the signing secret is
  configured in the Sinch dashboard (https://dashboard.sinch.com) after the webhook is created.

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. Check if the request has no details or only contains the command name:
   - If empty or no meaningful arguments provided, enter interactive mode:
     * Ask: "🌐 What is the target webhook URL? (must be HTTPS)"
     * Ask: "🔔 Which triggers do you want? (comma-separated, or type 'list' to see available triggers)"
     * If user types 'list', show the Available Triggers section, then ask again
     * Use the provided answers as the arguments for the following steps
   - If arguments are provided, proceed directly to step 1

1. Parse and validate arguments from the request or interactive input:
   - Validate that `--target` is provided and is a valid HTTPS URL
   - Validate that `--triggers` is provided and non-empty
   - Parse triggers as a comma-separated list
   - Validate each trigger against the Available Triggers section

2. Check for duplicate webhooks: call the `list-webhooks` tool from the `sinch` MCP server. If a webhook with the same
   target URL already exists, ask the user: "A webhook with target '{target}' already exists. Do you want to update it
   instead?" If they want to update, point them to `/sinch:api:webhooks:update`.

3. Before calling the create tool, show a summary and ask for confirmation:
   - what will happen: create a webhook; Sinch starts sending the selected events, which can include end-user message
     content, to the target URL straight away,
   - target URL, triggers, and the app ID or region if the user supplied them.
   Ask: "Reply **yes** to create this webhook, or anything else to cancel." Call the tool only after the user replies
   with an explicit yes in a separate message. Treat any other reply as cancel and report "Webhook creation
   cancelled". Never skip this step, whatever flags or arguments were passed.

4. Call the `create-webhook` tool from the `sinch` MCP server with `target` (the URL) and `triggers` (the array of
   trigger names). Pass `appId` or `region` only if the user supplied them; otherwise the server's configured
   Conversation app and region are used.

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

6. Display the created webhook details:
   - Webhook ID
   - Target URL
   - Configured triggers
   - Any `warning` the tool returns
   - A reminder that the signing secret is configured in the Sinch dashboard

7. Handle errors gracefully:
   - If validation fails, provide clear error messages about what needs to be fixed
   - If the tool returns `success: false`, display its error message (it may include a region hint)

## Examples

Create a webhook with multiple triggers:
```
/sinch:api:webhooks:create --target=https://example.com/webhook --triggers=MESSAGE_DELIVERY,MESSAGE_INBOUND
```

Using short flags:
```
/sinch:api:webhooks:create -t https://example.com/webhook -T MESSAGE_DELIVERY
```

## API Reference

- **MCP tool**: `create-webhook` (sinch server); `list-webhooks` (sinch server) for the duplicate check
- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Webhooks/#tag/Webhooks/operation/Webhooks_CreateWebhook

## Available Triggers

Message-related triggers:

- `MESSAGE_DELIVERY` - Delivery receipts for sent messages
- `MESSAGE_INBOUND` - Inbound messages from end users
- `MESSAGE_SUBMIT` - Message submission events
- `MESSAGE_INBOUND_SMART_CONVERSATION_REDACTION` - Smart conversation redaction events

Other triggers:

- `EVENT_DELIVERY` - Event delivery receipts
- `EVENT_INBOUND` - Inbound events from end users
- `CONVERSATION_START` - New conversation started
- `CONVERSATION_STOP` - Conversation stopped
- `CONVERSATION_DELETE` - Conversation deleted
- `CONTACT_CREATE` - Contact created
- `CONTACT_DELETE` - Contact deleted
- `CONTACT_MERGE` - Contacts merged
- `CONTACT_UPDATE` - Contact updated
- `CONTACT_IDENTITIES_DUPLICATION` - Duplicate contact identities
- `OPT_IN` - User opted in
- `OPT_OUT` - User opted out
- `CAPABILITY` - Channel capability changes
- `CHANNEL_EVENT` - Channel-specific events
- `SMART_CONVERSATIONS` - Smart conversation events
- `RECORD_NOTIFICATION` - Record notification events

## Notes

- Target URL must be publicly accessible and use HTTPS
- A Conversation app can have up to 5 webhooks
- The signing secret is set in the Sinch dashboard, not through this command
- You can configure multiple triggers for a single webhook
- Webhook requests include a signature header for verification
