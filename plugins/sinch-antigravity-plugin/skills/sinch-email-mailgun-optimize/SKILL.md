---
name: sinch-email-mailgun-optimize
description: "Check email deliverability and domain health via Mailgun Optimize (InboxReady)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/email/mailgun/optimize.md
---
# Mailgun Optimize (InboxReady)

Check email deliverability, blocklist status, and domain health with Mailgun Optimize (InboxReady): list monitored domains, check reputation, test inbox placement.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--action` / `-a`: Action: list-domains, check-blocklist, health - optional, default list-domains
- `--domain` / `-d`: Domain to check (for blocklist/health) - optional
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask what to do (list monitored domains, check blocklist, check domain health). Otherwise parse.

1. Validate: --action, optional --domain.

2. Mailgun Optimize isn't available through the plugin's Sinch MCP server yet. Do not call the Mailgun API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not present deliverability results as if Mailgun produced them.

3. Summarise what the user asked for (action and domain), then point them to where they can do it: Optimize in the Mailgun dashboard at https://app.mailgun.com and the Mailgun docs at https://documentation.mailgun.com.

4. If the user wants to automate it, point them to the Mailgun API reference at https://documentation.mailgun.com; do not write the request for them with credentials filled in.

## Examples

```
/sinch:email:mailgun:optimize
/sinch:email:mailgun:optimize --action=list-domains
/sinch:email:mailgun:optimize --action=check-blocklist --domain=mydomain.com
```

## API Reference

- **Documentation**: https://documentation.mailgun.com
