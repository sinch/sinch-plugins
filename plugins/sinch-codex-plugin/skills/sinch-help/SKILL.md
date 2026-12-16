---
name: sinch-help
description: Show an overview of the full Sinch Build product guide catalogue and documentation search available in this plugin
---

# Sinch Build for Codex

Display a concise overview of what this plugin provides. Output the overview directly; do not write scripts or files.

## Instructions

Display the following structure directly:

1. **Documentation search (Sinch Docs MCP)**
   - Search and read Sinch developer documentation. No credentials required.

2. **Messaging**
   - sinch-conversation-api — Omnichannel messaging across SMS, MMS, RCS, WhatsApp, Viber, Messenger, and other channels
   - sinch-sms — SMS via Conversation API: sender IDs, encoding, concatenated messages, and opt-out behaviour
   - sinch-mms — MMS media messages (images, video, audio, PDFs, vCards) in the US, Canada, and Australia
   - sinch-rcs — RCS rich cards, carousels, suggested actions, capability checks, and SMS fallback
   - sinch-whatsapp — WhatsApp Business text, media, interactive, and template messages

3. **Voice, calling, and verification**
   - sinch-voice-api — Voice API v1: calls, text-to-speech, IVR menus, DTMF input, conferencing, recording, and SVAML
   - sinch-voice-api-v2 — Voice API v2 (public preview): calls, SVAML v2, bridging, recording, and Voice Relay streaming
   - sinch-in-app-calling — In-app voice and video SDKs for Android, iOS, and JavaScript
   - sinch-elastic-sip-trunking — SIP trunks, endpoints, ACLs, credential lists, and PSTN routing
   - sinch-verification-api — SMS, flashcall, phone call, data, and WhatsApp verification

4. **Phone numbers and provisioning**
   - sinch-numbers-api — Search, rent, manage, and release numbers
   - sinch-number-order-api — Multi-step number orders with KYC and regulatory compliance checks
   - sinch-number-lookup-api — Carrier, line type, porting status, SIM swap, and reassigned-number checks
   - sinch-porting-api — Port numbers in: portability checks, port-in orders, LOA documents, and activation
   - sinch-imported-numbers-hosting-orders — Import, host, qualify, and text-enable non-Sinch numbers
   - sinch-10dlc — US 10DLC brand and campaign registration
   - sinch-provisioning-api — WhatsApp, RCS, and KakaoTalk sender, template, webhook, and bundle provisioning

5. **Fax**
   - sinch-fax-api — Send and receive faxes, fax-to-email delivery, cover pages, and fax webhooks

6. **Email**
   - sinch-mailgun — Send, receive, and track email
   - sinch-mailgun-validate — Email verification and list hygiene
   - sinch-mailgun-inspect — Pre-send email quality, compatibility, and accessibility checks
   - sinch-mailgun-optimize — Inbox placement, blocklist, and deliverability monitoring

7. **Functions and CLI**
   - sinch-functions — Sinch Functions (beta) serverless platform: deployment model and Node.js or C# runtime choice
   - sinch-functions-node — Node.js/TypeScript Functions: call control, messaging webhooks, and HTTP endpoints
   - sinch-functions-dotnet — C#/.NET Functions: call control, messaging webhooks, and HTTP endpoints
   - sinch-cli — `sinch` terminal commands for login, Functions, numbers, messaging, calls, fax, SIP, secrets, and templates

8. **SDKs and authentication**
   - sinch-sdks — SDK installation and client initialisation for Node.js, Python, Java, and .NET
   - sinch-authentication — OAuth2, Basic auth, application signing, and API keys

**Note**: This plugin is read-only and docs-only. It provides documentation search via the Sinch Docs MCP and the product guides above; it has no credentialed MCP, accepts no Sinch credentials for live actions, and does not call Sinch APIs on your behalf. Create a Sinch account at https://dashboard.sinch.com/?utm_source=codex&utm_medium=sinch-codex-plugin to start building.
