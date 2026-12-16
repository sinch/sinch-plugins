---
name: sinch-voice-calls
description: "List or get active call information via Sinch Voice API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/voice/calls.md
---
# List / Get Voice Calls

List voice calls or get details of a specific call, using the `list-calls` and `get-call-information` tools from the `sinch` MCP server.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--call-id` / `-i`: Call ID to retrieve - optional (if omitted, list recent calls)
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask "Do you have a call ID to look up, or list recent calls?" and get call-id or list preference. Otherwise parse.

1. Validate: optional --call-id, --format (table|json).

2. If --call-id provided: call the `get-call-information` tool from the `sinch` MCP server with `callId` = --call-id. This takes a call ID, not a session ID; if the user only has a session ID (from a TTS callout), call the `get-session-information` tool with `sessionId` first to get the call IDs.

3. If listing: call the `list-calls` tool from the `sinch` MCP server. It supports optional filters `serviceId`, `from`, `to`, `callType`, `startTime`, `endTime` (ISO 8601), `callResult`, `callReason`, `page` and `pageSize`; pass only filters the user asked for.

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print credentials.

5. Format output as table (call ID, from, to, status/result, duration) or JSON. On success display "✅ Call info" or a summary; for lists, mention if another page is available. On a tool error, show the error message clearly.

## Examples

```
/sinch:api:voice:calls --call-id=CALL_ID
/sinch:api:voice:calls -i CALL_ID --format=json
```

## API Reference

- **MCP tools**: `get-call-information`, `list-calls`, `get-session-information` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/voice/
