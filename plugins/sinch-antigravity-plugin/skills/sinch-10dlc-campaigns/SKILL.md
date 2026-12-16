---
name: sinch-10dlc-campaigns
description: "List or create 10DLC campaigns via Sinch (US A2P SMS)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/10dlc/campaigns.md
---
# 10DLC Campaigns

List or create 10DLC campaigns for a brand with Sinch. Campaigns define the use case and throughput for A2P SMS.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--action` / `-a`: list or create - optional, default list
- `--brand-id` / `-b`: Brand ID (required for create, optional filter for list) - required if action=create
- `--campaign-name` / `-n`: Campaign name (for create) - required if action=create
- `--use-case` / `-u`: Use case (e.g. MARKETING, CUSTOMER_CARE) - optional for create
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for action (list/create), and if create: brand ID, campaign name, use case. Otherwise parse.

1. Validate: --action, for create require --brand-id and --campaign-name.

2. 10DLC campaign management isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not say or imply that a campaign was listed or created.

3. Summarise what the user asked for (action, brand ID, and for create the campaign name and use case), then point them to where they can do it: the 10DLC section of the Sinch dashboard at https://dashboard.sinch.com and the 10DLC docs at https://developers.sinch.com/docs/10dlc/.

4. If the user wants to automate it, point them to the 10DLC API reference at https://developers.sinch.com/docs/10dlc/; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:10dlc:campaigns
/sinch:api:10dlc:campaigns --action=create --brand-id=BXXXX --campaign-name="Support" --use-case=CUSTOMER_CARE
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/10dlc/
