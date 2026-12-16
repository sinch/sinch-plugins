---
name: sinch-email-mailgun-validate
description: "Validate an email address via Mailgun Validate API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/email/mailgun/validate.md
---
# Validate Email Address (Mailgun)

Validate a single email address or run bulk validation with Mailgun Validate. It reports deliverability, risk, and disposable/role detection.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--address` / `-a`: Email address to validate - required
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for email address to validate. Otherwise parse.

1. Validate: --address (valid email format).

2. Mailgun Validate isn't available through the plugin's Sinch MCP server yet. Do not call the Mailgun API, do not build HTTP requests, and do not read or ask for API keys or secrets. A syntax check is not a deliverability result; do not present one as Mailgun's verdict.

3. Summarise what the user asked for (the address), then point them to where they can do it: Validate in the Mailgun dashboard at https://app.mailgun.com and the Mailgun docs at https://documentation.mailgun.com.

4. If the user wants to automate it, point them to the Mailgun API reference at https://documentation.mailgun.com; do not write the request for them with credentials filled in.

## Examples

```
/sinch:email:mailgun:validate --address=user@example.com
/sinch:email:mailgun:validate -a test@example.com --format=json
```

## API Reference

- **Documentation**: https://documentation.mailgun.com
