---
name: sinch-batch-send
description: "Send a batch of messages to up to 1000 recipients via Sinch Batch API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/batch/send.md
---
# Send Batch Messages

Send a single message definition to up to 1000 recipients in one API call using the Sinch Conversation Batch API. Supports per-recipient parameter substitution (e.g. ${name}).

**IMPORTANT: Do NOT generate script files. Do NOT write code.**

## Input

- `--message` / `-m`: Message text; use ${param} for per-recipient substitution - required
- `--recipients` / `-r`: Comma-separated E.164 numbers, or path to file with one number per line - required
- `--channel` / `-c`: Channel (SMS, RCS, etc.) - optional, default SMS
- `--params` / `-p`: Optional JSON object or file mapping recipient index to parameters for substitution

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for message text (with ${variable} placeholders if needed), recipient list (comma-separated or file), and channel. Otherwise parse.

1. Validate: --message (non-empty, may contain ${var}), --recipients (1-1000 identities), optional --params.

2. This action isn't available through the plugin's Sinch MCP server yet. Do not call the Sinch REST API, do not build
   HTTP requests, and do not read or ask for API keys or secrets.

3. Summarise the batch the user asked for (channel, recipient count, message text, parameters) and make clear that
   nothing has been sent. Then point them to where they can do it: the Conversation API area at
   https://dashboard.sinch.com and the Conversation Batch API docs at https://developers.sinch.com/docs/conversation/batch/.

4. If the user wants to automate it, point them to the Batch API docs; do not write the request for them with
   credentials filled in.

## Examples

```
/sinch:api:batch:send --message="Hello ${name}, your code is ${code}" --recipients=+15551234567,+15559876543 --params='{"0":{"name":"Alice","code":"111"},"1":{"name":"Bob","code":"222"}}'
/sinch:api:batch:send -m "Hi!" -r +15551111111,+15552222222 --channel=SMS
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/conversation/batch/

## Notes

- Max 1000 recipients per request. One message object; recipient_and_params array.
- Use ${parameter} in message text; supply parameters per recipient in recipient_and_params[].parameters.
