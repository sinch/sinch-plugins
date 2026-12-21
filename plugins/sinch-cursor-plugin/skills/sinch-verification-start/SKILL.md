---
name: sinch-verification-start
description: "Start a phone verification (SMS, Flashcall, or Call) via Sinch Verification API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/verification/start.md
---
# Start Phone Verification

Start a phone number verification using Sinch Verification. SMS (PIN code) verification runs through the `sinch` MCP
server. Flashcall (missed call) and Callout (voice TTS) can't be started through the plugin's MCP server yet; the
command explains where to do them instead.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--to` / `-t`: Phone number to verify (E.164) - required
- `--method` / `-m`: Verification method: sms, flashcall, or callout - optional (default sms)

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for phone number and method (sms, flashcall, callout). Otherwise parse.

1. Validate: --to (E.164), --method (sms | flashcall | callout). Normalize method to lowercase.

2. **Flashcall or callout**: this action isn't available through the plugin's Sinch MCP server yet. Do not call the
   Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Summarise what the user
   asked for (number and method), then point them to where they can do it: the Verification section at
   https://dashboard.sinch.com and the Verification docs at https://developers.sinch.com/docs/verification/. Stop here.

3. **SMS**: before calling the tool, show a summary and ask for confirmation:
   - what will happen: send an SMS verification code,
   - recipient: the phone number,
   - channel: SMS (sender chosen by Sinch Verification),
   - note that the SMS is billable.
   Ask: "Reply **yes** to send the verification SMS, or anything else to cancel." Call the tool only after the user
   replies with an explicit yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever
   flags or arguments were passed.

4. Call the `start-sms-verification` tool from the `sinch` MCP server with `phoneNumber` (E.164).

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`): SMS
   verification needs APPLICATION_KEY and APPLICATION_SECRET from the Verification app in the dashboard. Do not call
   the Sinch REST API directly and do not read or print credentials.

6. On success: "✅ Verification started" with the verification ID and phone number. Tell the user to ask the end user
   for the code, then share it here so you can check it with the `report-sms-verification` tool from the `sinch` MCP
   server. If a tool returns an error, show it clearly.

## Examples

```
/sinch:api:verification:start --to=+14155551234 --method=sms
/sinch:api:verification:start -t +14155551234
```

## API Reference

- **MCP tool**: `start-sms-verification` (sinch server) for SMS
- **Flashcall / callout**: no `sinch` MCP tool yet; use the Sinch dashboard
- **Documentation**: https://developers.sinch.com/docs/verification/
