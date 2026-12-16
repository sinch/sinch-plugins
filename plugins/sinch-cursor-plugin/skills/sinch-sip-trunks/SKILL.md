---
name: sinch-sip-trunks
description: "List or create SIP trunks via Sinch Elastic SIP Trunking API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/sip/trunks.md
---
# Elastic SIP Trunking — Trunks

List or create SIP trunks with Sinch Elastic SIP Trunking. Trunks are the top-level resource for SIP connectivity.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--action` / `-a`: list or create - optional, default list
- `--name` / `-n`: Trunk name (for create) - required if action=create
- `--host-name` / `-h`: SIP hostname for the trunk (for create) - optional
- `--format` / `-f`: Output format (table or json) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask "List trunks or create one?" and for create get name, hostname. Otherwise parse.

1. Validate: --action (list|create), for create require --name.

2. Managing SIP trunks isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Do not say or imply that a trunk was listed or created.

3. Summarise what the user asked for (action, and for create the trunk name and hostname), then point them to where they can do it: the Elastic SIP Trunking section of the Sinch dashboard at https://dashboard.sinch.com and the Elastic SIP Trunking docs at https://developers.sinch.com/docs/elastic-sip-trunking/. Note: SIP INVITEs should use the trunk-specific hostname (e.g. {trunk-hostname}.pstn.sinch.com), not the generic trunk.pstn.sinch.com.

4. If the user wants to automate it, point them to the Elastic SIP Trunking API reference at https://developers.sinch.com/docs/elastic-sip-trunking/; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:sip:trunks
/sinch:api:sip:trunks --action=create --name="Production" --host-name=sip.example.com
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/elastic-sip-trunking/
