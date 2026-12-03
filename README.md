# Sinch Plugins

This repository contains Sinch plugins and related artifacts for AI developer tools.

## MCP Servers

Claude Code, Cursor, Gemini CLI, and Antigravity each ship two MCP servers. The Codex plugin ships only the Docs MCP.

| Server | Key | Transport | Purpose |
|---|---|---|---|
| **Sinch Build MCP** | `sinch` | stdio (`npx -y @sinch/mcp@0.0.1-alpha.6`) | Call Sinch Conversation API tools (send messages, manage webhooks, list senders). Requires credentials. |
| **Sinch Docs MCP** | `sinch-docs` | remote HTTP (`https://developers.sinch.com/mcp`) | Search and read Sinch developer documentation. No credentials required. |

Config field names differ by client: Cursor uses `url`, Claude Code uses `type` + `url`, Gemini CLI uses `httpUrl`, Antigravity uses `serverUrl`. Codex uses `type` + `url` in the compatibility `.mcp.json`, and `"type": "streamable-http"` plus `url` in the portable `mcp.json`.

## Claude Code

A Claude Code plugin that integrates the Sinch Conversation API, allowing you to send SMS messages, manage webhooks, and inspect your Sinch configuration directly from your terminal.

### Features

- **Send Messages**: Send text messages via SMS.
- **Manage Webhooks**: Create, list, update, and delete webhooks for your Conversation API app.
- **List Senders**: View active phone numbers and senders.
- **MCP Integration**: Built on top of the Model Context Protocol (MCP).

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) installed.
- A [Sinch Customer Dashboard](https://dashboard.sinch.com/?utm_source=github&utm_medium=sinch-plugins-repo) account.
- A Conversation API app with credentials (Project ID, Key ID, Key Secret, App ID, App Region).

### Installation

To install this plugin in Claude Code, you typically install it from a marketplace or a local source.

```bash
/plugin marketplace add https://github.com/sinch/sinch-plugins.git
/plugin install sinch-claude-plugin
```

### Configuration

This plugin includes the Sinch Build MCP (`sinch`) and the Sinch Docs MCP (`sinch-docs`). The Build MCP requires specific environment variables to authenticate with the Sinch API; these must be set in your Claude Code settings. The Docs MCP needs no credentials.

### Required Environment Variables

You need to configure the following variables:

- `PROJECT_ID`: Your Sinch Project ID.
- `KEY_ID`: Your Access Key ID.
- `KEY_SECRET`: Your Access Key Secret.
- `CONVERSATION_REGION`: The region for your app (e.g., `us`, `eu`, `br`).
- `CONVERSATION_APP_ID`: The specific Conversation App ID you want to use.

### Get Your Sinch Credentials

Get access and create your access key: You will need a Sinch Build account ([see here for instructions on setting up an account](https://community.sinch.com/t5/Build-Dashboard/How-to-sign-up-for-your-free-Sinch-account/ta-p/8058?utm_source=github&utm_medium=sinch-plugins-repo)). Once you have created an account and logged in, select [Conversation API](https://dashboard.sinch.com/convapi/overview?utm_source=github&utm_medium=sinch-plugins-repo) from the left menu. Review the terms and conditions, select the I agree to the terms and conditions check box, and click GET ACCESS to proceed.
Then, create your access key. Access keys are used to authenticate calls when using Conversation API. Access keys are generated in the [Sinch Build Dashboard](https://dashboard.sinch.com/settings/access-keys?utm_source=github&utm_medium=sinch-plugins-repo). If you need assistance, you can [review our Community article on access key creation](https://community.sinch.com/t5/Conversation-API/How-to-get-your-access-key-for-Conversation-API/ta-p/8120?utm_source=github&utm_medium=sinch-plugins-repo).

### Setup Methods

#### Option 1: Automated Setup (Recommended)

We provide setup scripts to help you configure these variables interactively.

**macOS / Linux:**
Run the shell script located in the plugin configuration folder:

```bash
./plugins/sinch-claude-plugin/commands/config/init_mcp_cred.sh
```

#### Option 2: Manual Configuration

1. Open your Claude Code settings file. On macOS/Linux, this is usually `~/.claude/settings.json`.
2. Add or update the `env` object with your credentials:

```json
{
  "env": {
    "PROJECT_ID": "your-project-id",
    "KEY_ID": "your-key-id",
    "KEY_SECRET": "your-key-secret",
    "CONVERSATION_REGION": "your-app-region (e.g., us, eu, br)",
    "CONVERSATION_APP_ID": "your-app-id"
  }
}
```

3. **Restart Claude Code** for the changes to take effect.

### Usage

Once installed and configured, you can use natural language or specific slash commands to interact with the API.

### Common Commands

- **Setup Help**:

  ```
  /sinch-claude-plugin:sinch-help
  ```

- **Send a Message**:

  ```
  /sinch-claude-plugin:api:messages:send --to=+15551234567 --message="Hello from Claude!"
  ```

- **List Webhooks**:

  ```
  /sinch-claude-plugin:api:webhooks:list
  ```

- **List Active Senders**:
  ```
  /sinch-claude-plugin:api:senders:list
  ```

### Architecture

This plugin leverages the [Sinch Build MCP Server](https://github.com/sinch/sinch-mcp-server) (`@sinch/mcp`) to communicate with the Sinch Conversation API, plus the [Sinch Docs MCP](https://developers.sinch.com/mcp) for developer documentation. It defines a set of tools and prompts that Claude Code uses to perform actions on your behalf.

## Skills

Skills are natural-language workflows that guide Claude through common tasks.

### Source repository

The skills catalog is maintained at [github.com/sinch/skills](https://github.com/sinch/skills).

### Install with npx

```bash
npx skills add sinch/skills
```

- Skills live under [plugins/sinch-claude-plugin/skills](plugins/sinch-claude-plugin/skills/).
- Skills are shared from [sinch-skills](https://github.com/sinch/sinch-plugins) via git submodule
- Skills are also published as a standalone artifact in this repository's Releases.

Available product skills:

- **Messaging**: conversation-api, sms, mms, rcs, whatsapp, in-app-calling
- **Phone numbers**: numbers, number-order, porting, imported-numbers-hosting-orders, number-lookup, 10dlc, elastic-sip-trunking
- **Voice & Verification**: voice-api, voice-api-v2, verification-api
- **Fax**: fax
- **Email**: mailgun, mailgun-inspect, mailgun-optimize, mailgun-validate
- **Provisioning**: provisioning-api
- **Serverless & CLI**: functions, functions-node, functions-dotnet, cli
- **Auth & SDKs**: authentication, sdks

Product-oriented skills (from sinch-skills): conversation-api, voice-api, verification-api, numbers, 10dlc, fax, mailgun, mailjet, and more.

## Cursor IDE

A Cursor IDE plugin that integrates the Sinch Conversation API, allowing you to send SMS and RCS messages, manage webhooks, and interact with your Sinch configuration directly from Cursor IDE.

### Features

- **Send Messages**: Send text, media, location, choice, and template messages via SMS and RCS.
- **Multi-channel Messaging**: Automatic channel fallback (e.g., RCS → SMS).
- **Manage Webhooks**: Create, list, update, and delete webhooks for your Conversation API app.
- **List Senders**: View active phone numbers and senders.
- **MCP Integration**: Built on top of the Model Context Protocol (MCP).

### Prerequisites

- [Cursor IDE](https://cursor.sh/) installed.
- A [Sinch Customer Dashboard](https://dashboard.sinch.com/?utm_source=github&utm_medium=sinch-plugins-repo) account.
- A Conversation API app with credentials (Project ID, Key ID, Key Secret, App ID, App Region).

### Installation

Install from the Cursor marketplace (recommended):

```
/add-plugin sinch-cursor-plugin
```

The `skills/` folder is populated at build time by the pipeline cloning the `sinch-skills` catalog, so end users installing from the marketplace don’t need to clone this repository.

### Configuration

This plugin includes the Sinch Build MCP (`sinch`) and the Sinch Docs MCP (`sinch-docs`). The Docs MCP needs no credentials. The Build MCP reads its credentials from `~/.sinch/mcp.env` through Cursor's `envFile` option, so it works however Cursor is launched. Run `/sinch-mcp-setup` to generate it, or create it by hand:

```bash
mkdir -p ~/.sinch && chmod 700 ~/.sinch
cat > ~/.sinch/mcp.env <<'EOF'
PROJECT_ID=your-project-id
KEY_ID=your-key-id
KEY_SECRET=your-key-secret
CONVERSATION_REGION=us
CONVERSATION_APP_ID=your-app-id
EOF
chmod 600 ~/.sinch/mcp.env
```

Then restart the `sinch` server in **Cursor Settings → MCP**, or reload the window.

### Usage

Once installed and configured, you can use commands from the command palette:

#### Common Commands

- **Send a Message**:
  ```
  /send-message --to=+15551234567 --message="Hello from Cursor!"
  ```

- **Send RCS with SMS Fallback**:
  ```
  /send-message --to=+15551234567 --message="Hello" --fallback=RCS,SMS
  ```

- **List Webhooks**:
  ```
  /list-webhooks
  ```

- **List Active Senders**:
  ```
  /list-senders
  ```

- **Create a Webhook**:
  ```
  /create-webhook --url=https://example.com/webhook --triggers=MESSAGE_DELIVERY,MESSAGE_INBOUND
  ```

- **List Available Webhook Triggers**:
  ```
  /list-webhook-triggers
  ```

For installation, use the Cursor marketplace listing for `sinch-cursor-plugin`.

## Gemini CLI

A Gemini CLI extension that integrates the Sinch Conversation API, allowing you to send SMS messages, manage webhooks, and interact with your Sinch configuration directly from Gemini CLI.

### Installation

#### Install from GitHub

```bash
gemini extensions install https://github.com/sinch/sinch-plugins
```

#### Install from Local Path

```bash
cd skills/plugins/sinch-gemini-extension
gemini extensions install .
```

### Configuration

This extension includes the Sinch Build MCP (`sinch`) and the Sinch Docs MCP (`sinch-docs` via `httpUrl`). The Docs MCP needs no credentials. During installation, Gemini CLI will automatically prompt you for your Sinch Build credentials:

- **PROJECT_ID**: Your Sinch project ID (required)
- **KEY_ID**: Your API key ID (required)
- **KEY_SECRET**: Your API key secret (required, stored securely)
- **CONVERSATION_REGION**: Your region (us, eu, or br) (required)
- **CONVERSATION_APP_ID**: Your Sinch Conversation API App ID (required)

### Verify Installation

```bash
# List installed extensions
gemini extensions list

# View extension settings
gemini extensions settings list sinch
```

### Usage

Once installed, restart Gemini CLI and use the available commands:

```bash
# Start Gemini CLI
gemini

# Send a message
/sinch:api:messages:send --to=+14155551234 --message="Hello from Sinch"

# List webhooks
/sinch:api:webhooks:list
```

### Available Commands

- `/sinch:api:messages:send` - Send SMS messages
- `/sinch:api:webhooks:list` - List webhooks
- `/sinch:api:webhooks:create` - Create webhook
- `/sinch:api:webhooks:update` - Update webhook
- `/sinch:api:webhooks:delete` - Delete webhook
- `/sinch:api:webhooks:triggers` - List available triggers
- `/sinch:api:senders:list` - List active senders

### Managing Settings

```bash
# View extension settings
gemini extensions settings list sinch

# Update a setting
gemini extensions settings set sinch "Key Secret"
```

### Extension Management

```bash
# Update extension
gemini extensions update sinch

# Disable extension
gemini extensions disable sinch

# Enable extension
gemini extensions enable sinch

# Uninstall extension
gemini extensions uninstall sinch
```

For detailed documentation, see [plugins/sinch-gemini-extension/README.md](plugins/sinch-gemini-extension/README.md).

## Antigravity CLI

An Antigravity CLI plugin that integrates the Sinch Conversation API and related products. This is the native Antigravity successor to the Gemini CLI extension above; both remain available.

### Prerequisites

- [Antigravity CLI](https://antigravity.google/docs/cli/install) (`agy`) installed and authenticated with Google.
- A [Sinch Customer Dashboard](https://dashboard.sinch.com/?utm_source=github&utm_medium=sinch-plugins-repo) account.
- Conversation API credentials (Project ID, Key ID, Key Secret, App ID, Region).

### Installation

```bash
# From a local checkout
agy plugin install ./plugins/sinch-antigravity-plugin

# Or from the monorepo (installs every plugin under plugins/)
agy plugin install https://github.com/sinch/sinch-plugins
```

Validate first:

```bash
agy plugin validate ./plugins/sinch-antigravity-plugin
```

If you already use the Gemini extension:

```bash
agy plugin import gemini
```

### Configuration

Antigravity does **not** prompt for credentials at install time. The Docs MCP (`sinch-docs`) needs none; for the Build MCP (`sinch`), export environment variables before starting `agy`:

```bash
export PROJECT_ID="your-project-id"
export KEY_ID="your-key-id"
export KEY_SECRET="your-key-secret"
export CONVERSATION_REGION="us"
export CONVERSATION_APP_ID="your-app-id"
```

Antigravity uses `serverUrl` for remote MCP servers, not Gemini's `httpUrl` or Cursor's `url`.

### Usage

```bash
agy
```

Examples:

```
/sinch-help
/sinch-api-messages-send --to=+15551234567 --message="Hello from Antigravity"
/sinch-api-webhooks-list
/sinch-api-senders-list
```

Antigravity has no runtime command primitive, so the Gemini CLI slash commands were migrated to skills under `skills/<name>/SKILL.md` (for example `skills/sinch-api-messages-send/`). Antigravity registers each skill as a slash command of the same name.

For full details, see [plugins/sinch-antigravity-plugin/README.md](plugins/sinch-antigravity-plugin/README.md).

## OpenAI Codex

A Codex plugin that bundles the Sinch Build skills catalog with the hosted, no-auth Sinch Docs MCP. It is read-only: Codex can search Sinch developer documentation and follow product guides. It does not include the credentialed Build MCP, and no Sinch credentials are required.

### Installation

```bash
codex plugin marketplace add sinch/sinch-plugins
```

From a local checkout of this repository:

```bash
codex plugin marketplace add .
```

Then install `sinch-codex-plugin` from the Sinch marketplace in Codex.

### Configuration

No credentials or environment variables are required. After install, the Docs MCP (`sinch-docs` at `https://developers.sinch.com/mcp`) is available without further setup.

### Usage

Ask Codex in natural language, for example:

```
Use Sinch Build to show me how to send an RCS message with SMS fallback.
Use Sinch Build to explain what I need to register a 10DLC brand and campaign.
```

For full details, see [plugins/sinch-codex-plugin/README.md](plugins/sinch-codex-plugin/README.md).

## License

Apache-2.0

Copyright Sinch AB, [https://sinch.com](https://sinch.com/?utm_source=github&utm_medium=sinch-plugins-repo)

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## Further Reading

Developer Documentation: [https://developers.sinch.com/docs/conversation/](https://developers.sinch.com/docs/conversation/?utm_source=github&utm_medium=sinch-plugins-repo)

---

## Feedback, Issues and Support

We love hearing feedback, and we are here to help if you run into any issues.

- For any Sinch Conversation API related issues, or support you require, head over to the [Sinch Help Centre](https://sinch.com/help-center/?utm_source=github&utm_medium=sinch-plugins-repo)

We will continue to enhance this product with new features in future.

From all of us at Sinch, happy coding!

## Use of Sinch Services

**Use of Sinch Services**

*This repository provides developers with a way to interact with Sinch APIs and services from supported developer tools or environments. Use of Sinch services requires a valid Sinch account and is subject to the applicable Sinch Terms of Service available at:* [https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/terms-of-service/](https://sinch.com/legal/terms-and-conditions/other-sinch-terms-conditions/terms-of-service/?utm_source=github&utm_medium=sinch-plugins-repo)

*This repository may be used in conjunction with third-party developer tools, IDEs, platforms, or environments that are not operated or controlled by Sinch. Such third-party tools or platforms are subject to their own terms and policies.*

*The plugins in this repository are provided on an "as-is" basis, and Sinch is not responsible for the operation, availability, performance, or security of any third-party tools or platforms.*
