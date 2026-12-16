---
name: sinch-email-mailgun-inspect
description: "Inspect email content for quality and accessibility via Mailgun Inspect API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/email/mailgun/inspect.md
---
# Inspect Email (Mailgun Inspect)

Check HTML email content with Mailgun Inspect for accessibility testing, link validation, image validation, and pre-send quality checks.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--html` / `-H`: HTML content to inspect (inline or path to file) - required
- `--type` / `-t`: Inspection type: accessibility, links, images - optional, default accessibility

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for HTML content (paste or file path) and inspection type. Otherwise parse.

1. Validate: --html (non-empty or path to readable file), --type (accessibility|links|images).

2. Mailgun Inspect isn't available through the plugin's Sinch MCP server yet. Do not call the Mailgun API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not present inspection results as if Mailgun produced them.

3. Summarise what the user asked for (content source and inspection type), then point them to where they can do it: Inspect in the Mailgun dashboard at https://app.mailgun.com and the Mailgun docs at https://documentation.mailgun.com.

4. If the user wants to automate it, point them to the Mailgun API reference at https://documentation.mailgun.com; do not write the request for them with credentials filled in.

## Examples

```
/sinch:email:mailgun:inspect --html="<html><body><h1>Hello</h1></body></html>"
/sinch:email:mailgun:inspect --type=accessibility -H "<p>Content</p>"
```

## API Reference

- **Documentation**: https://documentation.mailgun.com
