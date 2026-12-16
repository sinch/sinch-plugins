---
description: "List faxes (sent/received) via Sinch Fax API"
---
# List Faxes

List faxes (sent and received) for your Sinch project.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--format` / `-f`: Output format (table or json) - optional, default table
- `--page-size` / `-n`: Number of results - optional

Arguments: $ARGUMENTS

## Instructions

**Follow these steps - do not write code or scripts:**

0. If $ARGUMENTS empty: use defaults (table format). Otherwise parse.

1. Listing faxes isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets.

2. Summarise what the user asked for, then point them to where they can do it: the Fax section of the Sinch dashboard at https://dashboard.sinch.com and the Fax docs at https://developers.sinch.com/docs/fax/.

3. If the user wants to automate it, point them to the Fax API reference at https://developers.sinch.com/docs/fax/; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:fax:list
/sinch:api:fax:list --format=json
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/fax/
