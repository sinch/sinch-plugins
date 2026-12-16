---
name: sinch-email-mailgun-send
description: "Send an email via Mailgun (Sinch) API"
license: Apache-2.0
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/email/mailgun/send.md
---
# Send Email via Mailgun

Send a transactional email through Mailgun, using the `send-email` tool from the `sinch` MCP server.

**IMPORTANT: Do NOT generate script files or write code.**

## Input

- `--from` / `-f`: Sender (e.g. "Sender <sender@yourdomain.com>") - optional if the MCP server has a default sender address
- `--to` / `-t`: Recipient email address - required
- `--subject` / `-s`: Email subject - required
- `--text` / `-T`: Plain text body - optional (use with or without --html)
- `--html` / `-H`: HTML body - optional
- `--domain` / `-d`: Sending domain (must be verified in Mailgun) - optional if the MCP server has a default domain

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Follow these steps - do not write code or scripts:**

0. If the request has no details: ask for from, to, subject, and text or html body. Otherwise parse.

1. Validate: --to, --subject; at least one of --text or --html.

2. The `send-email` tool takes a single `body` (sent as the HTML part) and sends through Mailgun's US region. If both --html and --text are given, use --html as the body and tell the user the plain-text part is not sent separately. If only --text is given, it is still sent as HTML, so wrap paragraphs in `<p>` and turn line breaks into `<br>` to keep the layout. If the user's domain is in Mailgun's EU region, tell them this tool can't send from it and point them to https://app.mailgun.com instead.

3. Before calling the tool, show a summary and ask for confirmation:
   - what will happen: send an email,
   - recipient, sender (or "server default sender"), sending domain (or "server default domain"), subject, and a short preview of the body,
   - note that the email is billable.

   Ask: "Reply **yes** to send the email, or anything else to cancel." Call the tool only after the user replies with an explicit yes in a separate message. Treat any other reply as cancel. Never skip this step, whatever flags or arguments were passed.

4. Call the `send-email` tool from the `sinch` MCP server with `recipient` = --to, `subject` = --subject, `body` = --html or --text, and `sender` = --from and `domain` = --domain when given.

5. If the `sinch` MCP server or the tool isn't available, or it reports missing or invalid credentials, a missing domain, or a missing sender: stop. Tell the user the Sinch MCP server isn't set up for email; it needs the Mailgun API key and sending domain in the environment it is launched with. Point them to the `sinch-setup` skill (`/sinch-setup`) and `/sinch:config:auth`. Do not call the Mailgun REST API directly and do not read or print credentials.

6. On success: "✅ Email sent" with the returned message ID. On a tool error, show the error message clearly.

## Examples

```
/sinch:email:mailgun:send --from="Sender <sender@mydomain.com>" --to=recipient@example.com --subject="Hello" --text="Hello from Mailgun"
/sinch:email:mailgun:send -f "Me <me@mydomain.com>" -t user@example.com -s "Test" --html="<p>Hi</p>"
```

## API Reference

- **MCP tool**: `send-email` (sinch server)
- **Documentation**: https://documentation.mailgun.com
