---
name: sinch-voice-callout
description: "Make an outbound voice call (TTS callout) via Sinch Voice API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/voice/callout.md
---
# Voice Callout (TTS Call)

Place an outbound voice call that speaks a text-to-speech (TTS) message to a phone number, using the `tts-callout` tool from the `sinch` MCP server.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--to` / `-t`: Destination phone number (E.164) - required
- `--text` / `-T`: Text to be spoken (TTS), up to 600 characters - required
- `--cli` / `-c`: Caller ID / CLI (E.164, an active Sinch Voice number) - optional
- `--locale` / `-l`: TTS locale (e.g. en-US) - optional; see step 2

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for destination number, text to speak, and optional caller ID. Otherwise parse.

1. Validate: --to (E.164), --text (non-empty, max 600 characters). Optional: --cli (E.164).

2. The `tts-callout` tool has no locale parameter. If --locale was given, tell the user the call uses the default Sinch TTS voice unless they name a specific Sinch TTS voice (`voiceName`); do not invent a voice name.

3. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: place an outbound TTS voice call,
   - destination number, caller ID (or "default caller ID" if --cli is omitted), and the text to be spoken,
   - note that the call is billable.

   Ask: "Reply **yes** to place the call, or anything else to cancel." Call the tool only after the user replies with an explicit yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were passed.

4. Call the `tts-callout` tool from the `sinch` MCP server with `phoneNumber` = --to, `message` = --text, and `from` = --cli if given (plus `voiceName` only if the user named one).

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print credentials.

6. On success: "✅ Call initiated" with the returned session ID. To see call IDs and call state, the user can use the `get-session-information` tool with that session ID. On a tool error, show the error message clearly.

## Examples

```
/sinch:api:voice:callout --to=+14155551234 --text="Hello, this is a test call from Sinch."
/sinch:api:voice:callout -t +14155551234 -T "Your verification code is 1 2 3 4" --cli=+14155550100
```

## API Reference

- **MCP tool**: `tts-callout` (sinch server); follow-up: `get-session-information`, `get-call-information`
- **Documentation**: https://developers.sinch.com/docs/voice/
