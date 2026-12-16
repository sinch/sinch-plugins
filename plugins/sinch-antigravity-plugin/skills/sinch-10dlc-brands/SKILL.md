---
name: sinch-10dlc-brands
description: "List or create 10DLC brand registrations via Sinch (US A2P SMS)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/10dlc/brands.md
---
# 10DLC Brand Registrations

List or create 10DLC (US A2P SMS) brand registrations with Sinch. Brands must be registered before creating campaigns.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--action` / `-a`: list or create - optional, default list
- `--display-name` / `-n`: Brand display name (for create) - required if action=create
- `--entity-type` / `-e`: Entity type (PRIVATE, PUBLIC, etc.) - optional for create
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask "List brands or create a new brand?" and get action, or for create get display name. Otherwise parse.

1. Validate: --action (list|create), for create require --display-name.

2. 10DLC brand registration isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not say or imply that a brand was listed or created.

3. Summarise what the user asked for (action, and for create the display name and entity type), then point them to where they can do it: the 10DLC section of the Sinch dashboard at https://dashboard.sinch.com and the 10DLC docs at https://developers.sinch.com/docs/10dlc/.

4. If the user wants to automate it, point them to the 10DLC API reference at https://developers.sinch.com/docs/10dlc/; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:10dlc:brands
/sinch:api:10dlc:brands --action=create --display-name="Acme Corp"
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/10dlc/
