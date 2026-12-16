---
name: sinch-verification-check
description: "Report verification code to complete phone verification (Sinch Verification API)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/verification/check.md
---
# Check / Report Verification Code

Report the verification code entered by the user to complete a Sinch SMS verification. The `sinch` MCP server reports
the code by phone number (the number used to start the verification), not by verification ID.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--to` / `-t`: Phone number (E.164) used to start the verification - required
- `--code` / `-c`: Code entered by the user (e.g. PIN from SMS) - required
- `--id` / `-i`: Verification ID from the start command - optional, for reference only (the tool doesn't take it)
- `--method` / `-m`: Method used (sms, flashcall, callout) - optional, default sms

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for the phone number that was verified and the code the user entered. Otherwise parse; if
   only --id was given, ask for the phone number.

1. Validate: --to (E.164), --code (non-empty), optional --method (default sms).

2. **Flashcall or callout**: this action isn't available through the plugin's Sinch MCP server yet. Do not call the
   Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Summarise what the user
   asked for, then point them to the Verification section at https://dashboard.sinch.com and the Verification docs at
   https://developers.sinch.com/docs/verification/. Stop here.

3. **SMS**: call the `report-sms-verification` tool from the `sinch` MCP server with `phoneNumber` (E.164) and
   `oneTimePassword` (the code).

4. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to `/sinch:config:auth`: SMS verification
   needs APPLICATION_KEY and APPLICATION_SECRET from the Verification app in the dashboard. Do not call the Sinch REST API directly and do not read or print
   credentials.

5. Report the result using the returned `status`: "✅ Verification successful" when it reports success (e.g. `SUCCESSFUL`); otherwise
   "❌ Not verified" and show the returned status as-is (it may be pending, failed, denied or similar); do not guess the cause. If the tool returns an error, show it clearly.

## Examples

```
/sinch:api:verification:check --to=+14155551234 --code=1234
/sinch:api:verification:check -t +14155551234 -c 5678 --method=sms
```

## API Reference

- **MCP tool**: `report-sms-verification` (sinch server)
- **Documentation**: https://developers.sinch.com/docs/verification/
