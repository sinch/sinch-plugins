---
name: sinch-config-auth
description: "Show Sinch API authentication setup guide for all products"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/config/auth.md
---
# Sinch Authentication Setup

Display a concise authentication guide for Sinch APIs used by this plugin. Do NOT generate script files. Output the guide directly.

## Instructions

**Display the following information directly - do not write code or scripts:**

1. **Sinch Dashboard**
   - Go to https://dashboard.sinch.com
   - Settings > Access Keys: note **Project ID**, create **Access Key** (Key ID + Key Secret). Store Key Secret securely — shown only once.

2. **Credential types by product**
   - **Project access key (Project ID + Key ID + Key Secret)**: Conversation API, Numbers, Number Lookup, Voice, Templates, Fax, Batch, 10DLC, Elastic SIP Trunking, Provisioning. Set: PROJECT_ID, KEY_ID, KEY_SECRET. For messaging, also set CONVERSATION_REGION and CONVERSATION_APP_ID.
   - **Application Key + Secret**: Verification API. Set: APPLICATION_KEY, APPLICATION_SECRET from the Verification app in the dashboard.
   - **Mailgun** (email tools in the `sinch` MCP server): MAILGUN_API_KEY and MAILGUN_DOMAIN; optionally MAILGUN_SENDER_ADDRESS as the default sender. Get these from https://app.mailgun.com.

3. **Agent settings**
   - Configure credentials in the environment or secret settings used by your agent client, so the `sinch` MCP server is launched with them.
   - Restart the client or its MCP server after changing credentials.
   - The legacy names CONVERSATION_PROJECT_ID, CONVERSATION_KEY_ID, and CONVERSATION_KEY_SECRET refer to the same values. The `sinch` MCP server reads only the canonical names above.
   - For step-by-step setup and troubleshooting (missing tools, 401/403 errors), use the `sinch-setup` skill (`/sinch-setup`).

4. **Links**
   - Dashboard: https://dashboard.sinch.com
   - Developer docs: https://developers.sinch.com
   - LLMs index: https://developers.sinch.com/llms.txt

Do not execute API calls in this command, and do not read or print credential values; only display the guide.
