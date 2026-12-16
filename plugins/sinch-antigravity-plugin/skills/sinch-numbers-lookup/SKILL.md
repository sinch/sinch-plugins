---
name: sinch-numbers-lookup
description: "Look up phone number details (carrier, line type, etc.) via Sinch Number Lookup API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/numbers/lookup.md
---
# Number Lookup

Retrieve details about one or more phone numbers using Sinch Number Lookup: validity, carrier, line type and related
metadata.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--numbers` / `-n`: Comma-separated E.164 numbers to look up - required
- `--format` / `-f`: Output format (table or json) - optional, default table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for phone number(s) to look up. Otherwise parse.

1. Validate: --numbers (at least one E.164 number), --format (table|json).

2. For each number, call the `number-lookup` tool from the `sinch` MCP server with `phoneNumber` (one E.164 number per
   call).

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. Format the results: table (number, carrier, line type, etc.) or JSON. Display "✅ Lookup complete". If a lookup
   fails, show the tool's error message for that number and continue with the rest.

## Examples

```
/sinch:api:numbers:lookup --numbers=+14155551234
/sinch:api:numbers:lookup -n +14155551234,+14159876543 --format=json
```

## API Reference

- **MCP tool**: `number-lookup` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/number-lookup/
