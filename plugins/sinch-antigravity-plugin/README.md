# Sinch for Antigravity

Build communication experiences with Sinch from [Antigravity](https://antigravity.google/docs/cli/plugins). The plugin adds Sinch product skills and two MCP servers: one searches the official Sinch documentation, the other calls Sinch APIs once you add credentials.

Use it across messaging, voice, verification, numbers, fax, and email:

- Build messaging experiences with SMS, MMS, RCS, WhatsApp, templates, rich content, and channel fallback.
- Create and manage webhooks, senders, and messaging applications.
- Verify users, place voice calls, and send or receive faxes.
- Search, rent, look up, port, and provision phone numbers.
- Register US 10DLC brands and campaigns, and configure SIP trunking.
- Send and validate email with Mailgun.

## Prerequisites

- [Antigravity CLI](https://antigravity.google/docs/cli/install) (`agy`), signed in.
- Node.js 20 or later on `PATH`, for the `@sinch/mcp` server started with `npx`.
- A [Sinch account](https://dashboard.sinch.com/?utm_source=agent-plugin&utm_medium=antigravity-marketplace&utm_campaign=sinch-agent-plugin) for live API actions. Documentation search does not need one.

## Installation

Find **Sinch** in the Antigravity plugin marketplace and install it, or install from GitHub:

```bash
agy plugin install https://github.com/sinch/sinch-plugins
```

Installing from the repository root installs every plugin under `plugins/` that Antigravity recognises. To review a local copy, point the installer at this folder:

```bash
agy plugin install /path/to/sinch-antigravity-plugin
```

The plugin is named `sinch`.

## Setup

Antigravity installs the plugin turned off, because the Sinch API server needs credentials. To turn it on:

1. Start `agy` and open `/plugin`.
2. Select **sinch** and turn it on.
3. Enter the values it asks for. The first three are required:

| Prompt | Where to find it |
|---|---|
| `SINCH_PROJECT_ID` | The project selector in the [Sinch dashboard](https://dashboard.sinch.com/dashboard?utm_source=agent-plugin&utm_medium=antigravity-marketplace&utm_campaign=sinch-agent-plugin) |
| `SINCH_KEY_ID` | [Settings → Access keys](https://dashboard.sinch.com/settings/access-keys?utm_source=agent-plugin&utm_medium=antigravity-marketplace&utm_campaign=sinch-agent-plugin) |
| `SINCH_KEY_SECRET` | Shown once when an access key is created |
| `SINCH_APP_ID` | Your app under [Conversation API → Apps](https://dashboard.sinch.com/convapi/apps?utm_source=agent_plugin&utm_medium=marketplace&utm_campaign=sinch_agent_plugin). Needed to send messages and manage webhooks and templates; leave empty if you have no Conversation app yet |
| `SINCH_REGION` | The region of that app, in lowercase: `us`, `eu` or `br`. Leave empty for `us` |

Antigravity passes these to `@sinch/mcp` as `PROJECT_ID`, `KEY_ID`, `KEY_SECRET`, `CONVERSATION_APP_ID`, and `CONVERSATION_REGION`. The `SINCH_` prefix keeps them apart from a Google Cloud `PROJECT_ID`.

Skills that run scripts for other products read their own credentials from your environment:

- **Voice and Verification:** `APPLICATION_KEY` and `APPLICATION_SECRET`, from the application's page in the dashboard.
- **Mailgun:** `MAILGUN_API_KEY`, plus `MAILGUN_DOMAIN` and `MAILGUN_SENDER_ADDRESS` when sending email.

Never add secrets to the plugin files or commit them to source control.

## Verify the installation

```bash
agy plugin list
```

`sinch` should be listed as enabled, with skills and 2 MCP servers. Inside an `agy` session, open `/mcp` to confirm that `sinch` and `sinch-docs` are connected.

## Usage

Ask in ordinary language. For example:

```
Show me how to send an SMS with the Sinch Conversation API in Node.js.
List the phone numbers active on my Sinch project.
Set up a webhook for inbound WhatsApp messages on my Conversation API app.
Verify +15551234567 with an SMS one-time password.
```

Each skill is also available as a slash command of the same name, for example `/sinch-help`.

## MCP servers

| Server | Purpose | Credentials |
|---|---|---|
| **Sinch Docs** (`sinch-docs`) | Search and read the official Sinch developer documentation | None |
| **Sinch Build** (`sinch`) | Call supported Sinch APIs through `@sinch/mcp` | `SINCH_PROJECT_ID`, `SINCH_KEY_ID`, `SINCH_KEY_SECRET`; `SINCH_APP_ID` and `SINCH_REGION` for messaging |

## Manage the plugin

```bash
agy plugin list
agy plugin disable sinch
agy plugin enable sinch
agy plugin uninstall sinch
```

To change the credentials, open `/plugin` in `agy` and edit the values for **sinch**.

## Help and troubleshooting

- If the plugin stays off, open `/plugin` and fill in the three required values.
- If sending a message fails because the app ID is not set, add `SINCH_APP_ID` in `/plugin`.
- If documentation works but live tools do not, check the credentials in `/plugin` and restart `agy`.
- A 401 or 403 usually means the key ID or secret is wrong, or belongs to a different project.

## Links

- [Sinch Developer Hub](https://developers.sinch.com/?utm_source=agent-plugin&utm_medium=antigravity-marketplace&utm_campaign=sinch-agent-plugin)
- [Sinch MCP Server](https://github.com/sinch/sinch-mcp-server)
- [Antigravity CLI plugins](https://antigravity.google/docs/cli/plugins)

## Use of Sinch Services

This integration is a developer tool that helps you work with Sinch APIs from within a supported environment. It is not a standalone service and does not itself provide communications services. Sinch APIs accessed through it require a Sinch account, and your use of those APIs is subject to the applicable terms governing your use of Sinch services.

## Licence

Apache-2.0. See [LICENSE](https://github.com/sinch/sinch-plugins/blob/main/LICENSE).

Copyright Sinch AB, [https://sinch.com](https://sinch.com/?utm_source=agent-plugin&utm_medium=antigravity-marketplace&utm_campaign=sinch-agent-plugin)
