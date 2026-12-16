---
name: sinch-fax-send
description: "Send a fax via Sinch Fax API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/fax/send.md
---
# Send Fax

Send a fax to a recipient using the Sinch Fax API. The document must be available at a public URL (PDF or other supported format).

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--to` / `-t`: Recipient fax number (E.164 or national format) - required
- `--content-url` / `-u`: Public URL of the document to fax (e.g. PDF) - required
- `--callback-url` / `-c`: Optional webhook URL for status callbacks

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for recipient fax number and document URL. Otherwise parse.

1. Validate: --to (non-empty), --content-url (valid HTTPS URL), optional --callback-url.

2. Sending a fax isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not say or imply that the fax was sent.

3. Summarise what the user asked for (recipient, document URL, callback URL if any), then point them to where they can do it: the Fax section of the Sinch dashboard at https://dashboard.sinch.com and the Fax docs at https://developers.sinch.com/docs/fax/.

4. If the user wants to automate it, point them to the Fax API reference at https://developers.sinch.com/docs/fax/; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:fax:send --to=+14155551234 --content-url=https://example.com/document.pdf
/sinch:api:fax:send -t +14155551234 -u https://example.com/doc.pdf
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/fax/
