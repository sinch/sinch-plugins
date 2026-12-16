---
name: sinch-numbers-search
description: "Search available phone numbers to rent via Sinch Numbers API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/numbers/search.md
---
# Search Available Numbers

Search for available phone numbers to rent from Sinch (by region, type, capability). This only searches; it does not
rent any number.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--region` / `-r`: Region code (e.g. US, GB) - required
- `--type` / `-t`: Number type: LOCAL, MOBILE, TOLL_FREE - required by the tool; ask if not given
- `--capability` / `-c`: Capability: SMS, VOICE (comma-separated for multiple) - optional
- `--page-size` / `-n`: Maximum number of results - optional, default 10
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for region, number type, and optional capability. Otherwise parse; if --type is missing,
   ask for it.

1. Validate: --region (ISO 3166-1 alpha-2, e.g. US, GB), --type (LOCAL | MOBILE | TOLL_FREE), optional capability
   (SMS, VOICE) and page-size (positive number).

2. Call the `search-for-available-numbers` tool from the `sinch` MCP server with `regionCode`, `type`,
   `capabilities` (array, if given) and `size` (page size). If the user wants specific digits, also pass
   `searchPattern` and `patternPosition` (START, CONTAINS or END).

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. Format the result: table (number, type, region, capabilities, monthly price if returned) or JSON. Display
   "✅ Available numbers" with the count. If the tool returns an error, show it clearly.

5. Do not rent a number from this command. If the user wants to rent one, tell them it's a separate, billable step.

## Examples

```
/sinch:api:numbers:search --region=US --type=LOCAL --capability=SMS
/sinch:api:numbers:search -r US -t MOBILE -c SMS,VOICE -n 20
```

## API Reference

- **MCP tool**: `search-for-available-numbers` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/numbers/
