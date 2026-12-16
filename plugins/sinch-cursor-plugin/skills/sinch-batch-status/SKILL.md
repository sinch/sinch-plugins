---
name: sinch-batch-status
description: "Get status of a batch job or list batches via Sinch Batch API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/batch/status.md
---
# Batch Job Status

Get the status of a specific batch job or list batches matching metadata using the Sinch Conversation Batch API.

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--batch-id` / `-b`: Batch ID to get status for - optional (if omitted, list batches)
- `--metadata-key` / `-k`: Metadata key filter when listing - optional
- `--metadata-value` / `-v`: Metadata value filter when listing - optional
- `--format` / `-f`: Output format (table or json) - optional, default table

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask "Do you have a batch ID to check, or list recent batches?" and get batch-id or list preference. Otherwise parse.

1. Validate: optional --batch-id, --metadata-key, --metadata-value, --format (table|json).

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise what the user asked for (the batch ID, or the metadata filters for a list), then point them to where they
   can do it: the Conversation API area at https://dashboard.sinch.com and the Conversation Batch API docs at
   https://developers.sinch.com/docs/conversation/batch/.

4. If the user wants to automate it, point them to the Batch API docs; do not write the request for them with
   credentials filled in.

## Examples

```
/sinch:api:batch:status --batch-id=BATCH_ID
/sinch:api:batch:status
/sinch:api:batch:status --metadata-key=campaign --metadata-value=welcome --format=json
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/conversation/batch/
