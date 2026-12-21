---
name: sinch-help
description: "Show overview of all Sinch commands and product guides available in this plugin"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/help.md
---
# Sinch Command and Guide Overview

Display a concise overview of all Sinch commands and product guides available in this plugin. Do NOT generate script files. Output the overview directly.

## Instructions

**Display the following structure directly - do not write code or scripts:**

1. **Messaging (Conversation API)**
   - /sinch:api:messages:send — Send text (SMS/RCS)
   - /sinch:api:messages:send-media — Send media (image, video, document)
   - /sinch:api:messages:send-choice — Send choice/buttons
   - /sinch:api:messages:send-location — Send location

2. **Webhooks**
   - /sinch:api:webhooks:create — Create a webhook
   - /sinch:api:webhooks:update — Change a webhook's target URL or triggers
   - /sinch:api:webhooks:delete — Delete a webhook

3. **Templates**
   - /sinch:api:templates:create — Create a WhatsApp or omni-channel template
   - /sinch:api:templates:delete — Delete a template

4. **Voice & Verification**
   - /sinch:api:voice:callout — TTS outbound call
   - /sinch:api:verification:start — Start SMS phone verification

5. **Email**
   - /sinch:email:mailgun:send — Send an email with Mailgun

6. **Everything else: just ask**
   - Lookups need no command. Ask in plain words to list webhooks, templates, calls, or rented numbers, search for available numbers, look up a number, or check a verification code; the agent calls the `sinch` MCP server tools directly.
   - Fax, 10DLC, SIP trunks, and email validation, inspection and optimisation have no tool in the `sinch` MCP server. The product guides below explain how to use those APIs; the Sinch dashboard works too.

7. **Product guides (full skill catalogue)**
   - Messaging: sinch-conversation-api (omnichannel messaging); sinch-sms (SMS sender IDs, encoding, opt-out behaviour); sinch-mms (MMS media in the US, Canada, and Australia); sinch-rcs (rich cards, carousels, SMS fallback); sinch-whatsapp (WhatsApp Business and template messages)
   - Voice and verification: sinch-voice-api (Voice API v1, TTS, IVR, conferencing, SVAML); sinch-voice-api-v2 (Voice API v2 public preview, SVAML v2, Voice Relay); sinch-in-app-calling (in-app voice/video SDKs); sinch-elastic-sip-trunking (SIP trunks and PSTN routing); sinch-verification-api (SMS, flashcall, call, data, and WhatsApp verification)
   - Numbers and provisioning: sinch-numbers-api (search, rent, manage, release); sinch-number-order-api (KYC number orders); sinch-number-lookup-api (carrier, line type, SIM swap checks); sinch-porting-api (port-in orders and activation); sinch-imported-numbers-hosting-orders (import and text-enable non-Sinch numbers); sinch-10dlc (US 10DLC registration); sinch-provisioning-api (WhatsApp, RCS, and KakaoTalk senders and templates)
   - Fax: sinch-fax-api (send/receive faxes, fax-to-email, cover pages)
   - Email: sinch-mailgun (send, receive, track); sinch-mailgun-validate (verification and list hygiene); sinch-mailgun-inspect (pre-send quality and accessibility); sinch-mailgun-optimize (inbox placement and deliverability)
   - Functions and CLI: sinch-functions (Functions beta platform); sinch-functions-node (Node.js/TypeScript runtime); sinch-functions-dotnet (C#/.NET runtime); sinch-cli (`sinch` terminal commands)
   - SDKs and authentication: sinch-sdks (Node.js, Python, Java, and .NET client initialisation); sinch-authentication (OAuth2, Basic auth, application signing, API keys)

8. **Setup & Help**
   - Use the `sinch-setup` skill (`/sinch-setup`) to configure credentials and fix missing tools or 401/403 errors
   - /sinch:help — This overview

**Tip**: Run any command with no arguments for interactive mode.
