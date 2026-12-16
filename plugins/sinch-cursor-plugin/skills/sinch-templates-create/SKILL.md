---
name: sinch-templates-create
description: "Create a new message template via Sinch Template Management API (V2)"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/templates/create.md
---
# Create Message Template

Create a new message template. WhatsApp templates (reviewed by Meta) are created through the `sinch` MCP server.
Omni-channel Sinch templates (Template Management API V2, with `${key}` variables and multiple translations) can't be
created through the plugin's MCP server yet; the command explains where to create them instead.

**IMPORTANT: Do NOT generate script files. Do not write code.**

## Input

- `--type`: Template type: `whatsapp` or `omni-channel` - ask if not given
- `--name` / `-n`: Template name - required for WhatsApp
- `--category` / `-c`: WhatsApp category: AUTHENTICATION, MARKETING or UTILITY - required for WhatsApp
- `--description` / `-d`: Template description - optional (omni-channel only)
- `--default-language` / `-l`: Language code (e.g. en-US) - required
- `--text` / `-t`: Template text with optional placeholders (`${variable}` for omni-channel, `{{1}}` for WhatsApp) - required
- `--variables` / `-v`: Comma-separated variable names (omni-channel) or example values, one per `{{n}}` (WhatsApp) - optional

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask whether this is a WhatsApp or omni-channel template, then ask for language, template text
   and variables (if any); for WhatsApp also ask for template name and category; for omni-channel, the description.
   Otherwise parse.

1. Validate: --default-language (non-empty), --text (non-empty). For WhatsApp also validate --name (non-empty) and
   --category (AUTHENTICATION | MARKETING | UTILITY), and check there is one example value for each `{{n}}` placeholder.

2. **WhatsApp templates**: call the `create-whatsapp-template` tool from the `sinch` MCP server with:
   - `name`: the template name
   - `language`: the language code in WhatsApp form (e.g. `en-US` -> `EN_US`, `en` -> `EN`)
   - `category`: the category
   - `details.components`: `[{ "type": "BODY", "text": <text>, "examples": <example values> }]`
   - `status`: omit (defaults to SUBMIT, which sends it to Meta for review), or `DRAFT` if the user wants a draft
   Before calling the tool, show a summary and ask for confirmation: name, language, category, the body text with its
   example values, and the status. Say that a submitted template goes to Meta for review straight away (a draft does
   not). Ask: "Reply **yes** to create this template, or anything else to cancel." Call the tool only after the user
   replies with an explicit yes in a separate message. Treat any other reply as cancel and report "Template creation
   cancelled". Never skip this step, whatever flags or arguments were passed.

3. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials: stop. Tell the
   user the Sinch MCP server isn't set up, and point them to the `sinch-setup` skill (`/sinch-setup`) for the
   Sinch credentials (Project ID, Key ID and Key Secret). Do not call the Sinch REST API directly and do not read or print
   credentials.

4. On success: "✅ Template created" with the name, language, category and status the tool returns. On error, show the
   tool's error message (for example a missing BODY component or a rejected category).

5. **Omni-channel templates**: this action isn't available through the plugin's Sinch MCP server yet. Do not call the
   Sinch REST API, do not build HTTP requests, and do not read or ask for API keys or secrets. Summarise what the user
   asked for (description, default language, text, variables), then point them to where they can do it: the
   Conversation API templates section at https://dashboard.sinch.com and the template docs at
   https://developers.sinch.com/docs/conversation/templates/. If the user wants to automate it, point them to that docs
   link; do not write the request for them with credentials filled in.

## Examples

```
/sinch:api:templates:create --type=whatsapp --name=order_ready --category=UTILITY -l en-US -t "Hi {{1}}, your order is ready." -v Alex
/sinch:api:templates:create --type=omni-channel --default-language=en-US --text="Hello ${name}, your order ${order_id} is ready."
```

## API Reference

- **MCP tool**: `create-whatsapp-template` (sinch server) for WhatsApp templates
- **Omni-channel templates**: no `sinch` MCP tool yet; use the Sinch dashboard
- **Documentation**: https://developers.sinch.com/docs/conversation/templates/
