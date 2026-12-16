---
name: sinch-senders-list
description: "Interactive code generator for Sinch Numbers API"
license: Apache-2.0
argument-hint: [generate | debug | explain | pagination | freestyle]
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/senders/list.md
---
# List Senders (Numbers API)

List the virtual phone numbers (senders) on your Sinch project, or get guidance and code snippets for listing them with the Sinch Numbers API.

**IMPORTANT: Do NOT create script files. Use the `sinch` MCP server tools as described below.**

## Input

No arguments required - this is an interactive command

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write script files:**

1. If the request has no details, present an interactive menu with the following options:
   - List all numbers
   - Filter by region code
   - Filter by type (MOBILE, LOCAL, TOLL_FREE)
   - Filter by capability (SMS, VOICE)
   - Show a code example or explain the Numbers API (generate / explain / pagination)

2. To list numbers, call the `list-rented-numbers` tool from the `sinch` MCP server with the filters the user chose:
   `regionCode` (e.g. US), `type` (MOBILE, LOCAL or TOLL_FREE), `capability` (SMS or VOICE), and optionally `size`
   (maximum results). The tool has no page token; for pagination, use `size` and point to the docs below.
   For details on one number, call the `get-rented-number-configuration` tool with `phoneNumber` (E.164).

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. Display the results in a table (number, region, type, capabilities, SMS/voice configuration if returned).

5. If the user asked for a code example or explanation, show a short snippet using the Sinch SDK from the docs below,
   with placeholder values (e.g. `'your-project-id'`). Never fill in real credentials and do not run the code.

## Examples

Launch the interactive menu:
```
/sinch:api:senders:list
```

## API Reference

- MCP tools: `list-rented-numbers`, `get-rented-number-configuration` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/numbers/

## Notes

- `list-rented-numbers` shows numbers you already rent. To find numbers to buy, use `/sinch:api:numbers:search`.
- Numbers can also be managed in the Numbers area at https://dashboard.sinch.com.
