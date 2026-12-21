---
title: Connect Agent OTel Data to GitKraken Insights
description: "One Agent OTel Data connection in GitKraken Insights collects usage from Claude Code, Claude Cowork, OpenAI Codex, GitHub Copilot, Gemini CLI, and OpenCode."
post_date: "2026-10-15 18:15:10"
post_excerpt: "One Agent OTel Data connection in GitKraken Insights collects usage from Claude Code, Claude Cowork, OpenAI Codex, GitHub Copilot, Gemini CLI, and OpenCode."
product: GitKraken Insights
content_type: how-to
audience: admin
plan_required: GitKraken Insights
integrations: [Claude Code, Claude Cowork, Codex, GitHub Copilot, Gemini CLI, OpenCode]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: blue
    card_description: Claude Code, Claude Cowork, OpenAI Codex, GitHub Copilot, Gemini CLI, and OpenCode telemetry
    anchor_map: ["what-gitkraken-collects-from-agent-telemetry|ai-adoption-data-collection#what-gitkraken-collects-from-agent-telemetry", "whats-collected|ai-adoption-data-collection#agent-telemetry-collected", "what-is-not-collected|ai-adoption-data-collection#agent-telemetry-not-collected", "how-identity-is-handled|ai-adoption-data-collection#agent-telemetry-identity", "how-the-data-is-used|ai-adoption-data-collection#how-agent-telemetry-is-used"]
    card_icon: broadcast
    nav_category: connect-your-data
    nav_label: Agent OTel Data
    nav_order: 55
    page_type: content
    rank_math_description: "One Agent OTel Data connection in GitKraken Insights collects usage from Claude Code, Claude Cowork, OpenAI Codex, GitHub Copilot, Gemini CLI, and OpenCode."
---
<kbd>Last updated: December 2026</kbd>

Claude Code, Claude Cowork, OpenAI Codex, GitHub Copilot, and Gemini CLI report usage to GitKraken Insights through OpenTelemetry (OTel), and so does [OpenCode](#opencode) where it's enabled on request. They all share one connection, **Agent OTel Data**, with one collector endpoint and one organization auth token. GitKraken generates a ready-to-paste config for each agent; you roll it out once, and usage flows in as developers work.

> **Before you start:** make sure you have the right access. See the [prerequisites table](/gk-insights/ai-adoption-connect-your-data#before-you-start-gather-access) on the Connect Your Data overview.

---

## Enable Agent OTel Data

1. In gitkraken.dev, open **Insights → Settings → Data connections**.
2. Under **Add data source**, in the **AI Coding Agents** group, click **+** next to **Agent OTel Data**.
3. Click **Enable**. GitKraken generates your collector endpoint and token and opens the **Agent OTel Data setup** view.

To come back to the setup view later, click **View setup** on the Agent OTel Data connection.

The setup view has 3 parts:

- **Your org auth token** — the **Collector endpoint** telemetry is sent to, and the **Authentication token** for your organization. One token is shared by every agent, so if you've already set up one agent, the others reuse the same credential.
- **Choose your agent** — pick **Claude Code**, **OpenAI Codex**, **OpenCode** (if it's enabled for your organization), **GitHub Copilot**, or **Gemini CLI** to see its config. Each card also shows that agent's sync status. The **Claude Code** card reads **Includes Cowork**.
- **The agent's config** — a ready-to-paste snippet with your endpoint and token already filled in. The token is masked on screen; **Show token** reveals it, and **Copy** copies the complete snippet. Claude Code and GitHub Copilot offer more than one setup method. Pick the method above the snippet. Claude Cowork uses the same endpoint and token as Claude Code. The **Cowork** section under the Claude Code config gives the values to enter in claude.ai (see [Claude Cowork](#claude-cowork)).

<figure>
  <img src="/wp-content/uploads/claude-code-codex-setup.png" class="help-center-img img-bordered" alt="The Claude Code and Codex setup page in GitKraken Insights, showing the shared org auth token with its Collector endpoint and masked Authentication token, followed by a masked Claude Code config field and a masked OpenAI Codex config field, each with reveal and copy buttons" />
  <figcaption>The setup page — one org auth token, plus a ready-to-copy config for each agent.</figcaption>
</figure>

Always copy the real snippet from the setup view rather than retyping the examples on this page.

> **Keep the auth token private.** It authenticates telemetry for your whole organization. Treat it like any other secret credential.

> **Data appears on the next fresh session.** There's no backfill. Usage starts flowing the next time each developer runs the agent after the config is applied, and can take up to 24 hours to reach your dashboards. (Claude Code OTel instrumentation began March 5, 2026; activity before that date is not available.) See [When your AI tool data appears](/gk-insights/ai-adoption-connect-your-data#when-your-ai-tool-data-appears).

---

## Claude Code

Set up Claude Code telemetry one of two ways: a **Team config** that an organization Owner applies once, or a **Claude apps gateway** that your developers already sign in through. Pick the method in the setup view. To capture Claude Cowork too, see [Claude Cowork](#claude-cowork).

### Team config — organization-managed settings

The recommended rollout is server-managed settings in claude.ai: an Owner pastes the snippet once and every developer's Claude Code picks it up automatically. This requires a **Claude for Teams or Enterprise** plan.

1. In the setup view, choose **Claude Code → Team config** and copy the **Claude Code config** snippet.
2. As an organization Owner, go to **Organization settings → Claude Code → Managed settings** ([claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code)).
3. Paste the snippet into the managed settings JSON. If managed settings already exist, **merge the `"env"` keys** into the existing `"env"` block rather than replacing the configuration. Managed settings apply to the whole organization.
4. Save.

The snippet looks like this, with your own token filled in:

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_EXPORTER_OTLP_LOGS_ENDPOINT": "https://otel-devex.gitkraken.com/v1/logs",
    "OTEL_EXPORTER_OTLP_LOGS_HEADERS": "Authorization=Basic <YOUR_ORG_AUTH_TOKEN>",
    "OTEL_EXPORTER_OTLP_LOGS_PROTOCOL": "http/protobuf",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_LOG_ASSISTANT_RESPONSES": "0",
    "OTEL_LOG_RAW_API_BODIES": "0",
    "OTEL_LOG_TOOL_CONTENT": "0",
    "OTEL_LOG_TOOL_DETAILS": "0",
    "OTEL_LOG_USER_PROMPTS": "0"
  }
}
```

> **This requires the Claude Code organization Owner.** Admins do not have permission to change org-managed settings. If the Managed settings link redirects you elsewhere, your account does not have the Owner role.

> **Clients need a restart.** Claude Code picks up other managed settings while it runs, but the OpenTelemetry settings take effect only after a full restart.

> **Heads-up for your developers — warn them first.** The moment org telemetry settings change, Anthropic notifies *every developer* on their next Claude Code session that organization settings were modified, and the notice uses deliberately cautious wording (it warns that changed settings *could* run code). Custom environment variables require a one-time security approval, so accepting it is expected and required. This is Anthropic's standard behavior, not GitKraken's. Send your team a quick message ahead of time so no one is surprised. Suggested note:
>
> > *"Heads up — we're turning on Claude Code usage telemetry for the team so we can measure AI adoption. On your next Claude Code session you'll see a notice that org settings changed; that's expected — go ahead and accept it. We are not collecting your prompts."*

> **Privacy:** the snippet sends usage metadata, not prompt content, responses, or code. Its `OTEL_LOG_` settings, each set to `"0"`, keep Claude Code's content logging off. See [What GitKraken collects from agent telemetry](/gk-insights/ai-adoption-data-collection#what-gitkraken-collects-from-agent-telemetry).

> Managed settings take precedence over developers' own user and project settings, so individual configs cannot turn the telemetry off by accident.

> **If your organization already sends Claude Code metrics to another vendor,** contact GitKraken support for a combined example.

**Using Amazon Bedrock, Google Cloud Vertex AI, or Microsoft Foundry?** If your developers reach Claude Code through a self-hosted Claude apps gateway, use the [Claude apps gateway](#claude-apps-gateway) method (Preview) instead.

### Claude Code cloud sessions

Claude Code sessions that run in Anthropic's cloud environments send nothing to Insights until two things are in place: the Claude Code config in your organization's managed settings, and network access to the Insights host. Cloud sessions are the ones started from claude.ai/code, the **Code** tab in the Claude mobile app, a **Cloud** environment in the Claude desktop app, `claude --cloud` in the terminal, and cloud scheduled tasks. Sessions on a developer's own machine are not affected.

1. Add the Claude Code config to your organization's managed settings, as in [Team config](#team-config-organization-managed-settings). If it's already there, skip this step.
2. Allow the Insights host, `otel-devex.gitkraken.com`, in every cloud environment your developers use. In the environment's settings, under **Network access**, choose **Limited** and add the host to **Allowed domains** on a line of its own. An Owner edits the organization's shared environments, on the **Cloud environments** page of Claude admin settings. Each developer edits their own environments, from the environment selector on claude.ai/code.
3. Start new sessions. Claude Code applies OpenTelemetry settings only when a session starts.

Environments with **Full** network access already reach Insights, and environments with **None** cannot send telemetry. New usage can take up to 24 hours to appear on the [Developers](/gk-insights/ai-adoption-developers) page.

### Claude apps gateway

> **Note — Preview.** The Claude apps gateway method is in Preview.

If your developers use Claude Code through a self-hosted Claude apps gateway (Amazon Bedrock, Google Cloud Vertex AI, or Microsoft Foundry), configure telemetry once on the gateway instead of on each developer's machine. Developers do not configure anything.

1. In the setup view, choose **Claude Code → Claude apps gateway** and copy the **gateway.yaml telemetry block**.
2. Add the block to your gateway's `gateway.yaml`. If `gateway.yaml` already has a `telemetry.forward_to` list, add this as another entry in that list rather than replacing it.
3. Restart the gateway.
4. Each developer approves the gateway's telemetry settings once, in their next Claude Code session.

The block looks like this, with your own token filled in:

```yaml
telemetry:
  forward_to:
    - url: https://otel-devex.gitkraken.com
      headers:
        Authorization: Basic <YOUR_ORG_AUTH_TOKEN>
      metrics: false
      logs: true
```

Reference: [Anthropic — Claude apps gateway telemetry](https://code.claude.com/docs/en/claude-apps-gateway-config#telemetry).

### Claude Cowork

Claude Cowork has OpenTelemetry export built in. An organization **Admin** configures it once, for the whole organization, in the Claude admin console. There's nothing to install or set on developers' machines. One configuration covers every Cowork surface listed in the admin console: **Cowork**, **Cowork in the cloud**, and **Unified chat and Cowork**.

Cowork events use the same schema as Claude Code, so Cowork usage appears in Insights alongside Claude Code and is tagged as Cowork activity. After Cowork data arrives, the **Filters** menu on the Teams and Developers pages offers a **Claude** filter with **Claude Code** and **Cowork**. Choosing one adds a chip, such as **Claude: Cowork**, and narrows the expanded developer detail, including its Adoption, Autonomy, and tier scores. Output and the list and team tables still include all activity. Clear the chip to see all activity again. See [Developers](/gk-insights/ai-adoption-developers).

Under **Choose your agent**, the **Claude Code** card covers Cowork and reads **Includes Cowork**. Cowork takes the same endpoint and token as the Claude Code config, entered into 4 fields instead of pasted as JSON. The **Cowork** section below the Claude Code config shows the first 3 values ready to copy:

| Field | Value |
| --- | --- |
| **OTLP endpoint** | `https://otel-devex.gitkraken.com` |
| **OTLP protocol** | `http/protobuf` |
| **OTLP headers** | `Authorization=Basic <YOUR_ORG_AUTH_TOKEN>` |
| **Resource attributes** | Leave blank |

The **OTLP headers** value is the same string as `OTEL_EXPORTER_OTLP_LOGS_HEADERS` in the Claude Code config snippet. Its token is masked until you reveal it. Always copy the values from the setup view rather than retyping them.

1. In the Agent OTel Data setup view, choose **Claude Code**.
2. In the **Cowork** section below the Claude Code config, copy the **OTLP endpoint**, **OTLP protocol**, and **OTLP headers** values.
3. As an organization Admin, open **Admin Settings → Cowork** in claude.ai ([claude.ai/admin-settings/cowork](https://claude.ai/admin-settings/cowork)).
4. Scroll to **Monitoring** and click **Manage** in **Data and privacy**.
5. Under **Monitoring**, open the **Cowork, Cowork in the cloud, and unified chat and Cowork** section.
6. Fill in the 4 fields from the table.
7. Save.

Every member of your Claude organization who uses Cowork is connected. Developers do not need to change anything.

> **Minimum Claude Desktop version.** Anthropic requires Claude Desktop **1.1.4173** or later for local desktop sessions, and **1.22209.3** or later for cloud sessions. Older clients send nothing.

> **Data appears as people use Cowork.** There's no backfill: events start flowing after the settings are saved, so nothing appears until people use Cowork. Activity usually reaches your dashboards within about half a day. Allow a full 24 hours before treating an empty dashboard as a problem. If there's still nothing after 24 hours of active Cowork use, check the Claude Desktop versions above, then contact your GitKraken account team.

---

## OpenAI Codex

The Codex CLI reads its settings from a `config.toml` file in a `.codex` directory in the user's home folder:

| Platform | Path |
| --- | --- |
| macOS | `~/.codex/config.toml` |
| Linux | `~/.codex/config.toml` |
| Windows | `%USERPROFILE%\.codex\config.toml` |

Create the directory and file if they do not exist. If the file already has other settings, **append** the `[otel]` block rather than overwriting the file. The snippet is the same on every platform; only the location differs:

```toml
[otel]
environment = "prod"

# Logs
exporter = { otlp-http = {
  endpoint = "https://otel-devex.gitkraken.com/v1/logs",
  protocol = "binary",
  headers = { Authorization = "Basic <YOUR_ORG_AUTH_TOKEN>" }
}}
```

**Option A — managed rollout via MDM (recommended for organizations).** Because the token is the same for the whole organization, a single managed configuration works for every developer on a given platform:

1. In the setup view, choose **OpenAI Codex** and copy the **OpenAI Codex config** snippet.
2. Package it as a managed file deployed to the per-user Codex path: `~/.codex/config.toml` on macOS and Linux, `%USERPROFILE%\.codex\config.toml` on Windows. Merge it into an existing `config.toml` if your developers already use one.
3. Push the profile to your fleet with your MDM tool: Jamf, Kandji, or Intune for macOS; Intune, Group Policy, or your endpoint manager for Windows.
4. Confirm the file landed on a sample machine.

**Option B — individual developer setup.** Any developer can connect their own machine.

On macOS or Linux:

```bash
mkdir -p ~/.codex
nano ~/.codex/config.toml   # or: open -e ~/.codex/config.toml on macOS
```

On Windows, in PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex" | Out-Null
notepad "$env:USERPROFILE\.codex\config.toml"
```

Paste the snippet, then save. New Codex sessions start sending telemetry automatically. A session that was already running when the config was added does not report.

> **Windows — watch the file extension.** In Notepad's Save dialog, set **Save as type** to *All Files* so the file is saved as `config.toml` and not `config.toml.txt`.

---

## Gemini CLI

Gemini CLI reports through environment variables that each developer sets once on their machine.

1. In the setup view, choose **Gemini CLI**.
2. Above the **Gemini CLI config** snippet, pick the developer's operating system: **Windows** (selected first), **macOS**, or **Linux**. Copy the snippet.
3. Replace `DEVELOPER_EMAIL` with each developer's own email. If you leave one shared email, all of their usage is attributed to the same person.
4. Set the variables on each developer's machine, or push them to every machine through MDM:
   - **Windows:** run the commands in PowerShell.
   - **macOS:** add the lines to `~/.zshrc`, or to the profile of the shell the developer uses.
   - **Linux:** add the lines to `~/.bashrc`, or to the profile of the shell the developer uses.
5. Restart the terminal so Gemini CLI loads the variables.
6. For scripts and CI, also set `GEMINI_CLI_TRUST_WORKSPACE=true`.

The macOS and Linux snippet looks like this, with your own token filled in. The Windows tab gives the same variables as one PowerShell command each.

```bash
export GEMINI_TELEMETRY_ENABLED="true"
export GEMINI_TELEMETRY_TARGET="local"
export GEMINI_TELEMETRY_OTLP_ENDPOINT="https://otel-devex.gitkraken.com"
export GEMINI_TELEMETRY_OTLP_PROTOCOL="http"
export GEMINI_TELEMETRY_LOG_PROMPTS="false"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic <YOUR_ORG_AUTH_TOKEN>"
export OTEL_RESOURCE_ATTRIBUTES="user.email=DEVELOPER_EMAIL"
```

Keep `GEMINI_TELEMETRY_LOG_PROMPTS=false`. For what Gemini CLI sends with it, see [What GitKraken collects from agent telemetry](/gk-insights/ai-adoption-data-collection#what-gitkraken-collects-from-agent-telemetry).

---

## OpenCode

> **Note — available on request.** OpenCode telemetry is not turned on for every organization. To enable it, contact your GitKraken account team. After it is enabled, **OpenCode** appears under **Choose your agent** in the Agent OTel Data setup view.

OpenCode reports through a GitKraken plugin. **Setup is a per-developer action:** there is no team-wide rollout, so each developer installs the plugin and adds the configuration on their own machine, with their own email. When your account team enables OpenCode, they provide the plugin package and its install steps.

Requires OpenCode 1.18.0 or later.

1. Install the plugin package from your account team, following the install steps that come with it.
2. In the setup view, choose **OpenCode** and copy the **OpenCode config** snippet.
3. Add it to your global OpenCode config: `~/.config/opencode/opencode.json` on macOS and Linux, `%USERPROFILE%\.config\opencode\opencode.json` on Windows. Create the file if it does not exist; if it does, merge the `plugin` entry into it rather than replacing the file.
4. Replace `YOUR_EMAIL` with your own email address, so your usage is attributed to you.
5. Start a new OpenCode session.

The snippet looks like this, with your own token filled in. If the plugin's install steps tell you to reference it by its installed location instead of by name, use that path as the first entry in the `plugin` list:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    [
      "@gitkraken/opencode-otel-plugin",
      {
        "debug": true,
        "endpoint": "https://otel-devex.gitkraken.com",
        "headers": {
          "Authorization": "Basic <YOUR_ORG_AUTH_TOKEN>"
        },
        "userEmail": "YOUR_EMAIL"
      }
    ]
  ]
}
```

---

## GitHub Copilot (OpenTelemetry)

GitHub Copilot can send its own telemetry from each developer's Copilot CLI, Copilot desktop app, and VS Code. Set it up one of two ways: deploy **managed settings** across the organization (GitHub Enterprise), or have each developer configure the **CLI** and **VS Code**. Either way, every device must identify its developer. See [Set a developer identity on every device](#set-a-developer-identity-on-every-device).

In the setup view, choose **GitHub Copilot**, then pick a method: **Managed settings (Enterprise)**, **CLI env vars**, or **VS Code settings**.

### Managed settings (Enterprise)

Deploy the **Managed settings JSON** through GitHub Enterprise managed settings to configure Copilot across the organization. Managed settings cover both VS Code and the Copilot CLI, and take precedence over developers' own environment and user settings.

```json
{
  "telemetry": {
    "captureContent": false,
    "enabled": true,
    "endpoint": "https://otel-devex.gitkraken.com",
    "headers": {
      "Authorization": "Basic <YOUR_ORG_AUTH_TOKEN>"
    },
    "lockCaptureContent": true,
    "protocol": "http/protobuf"
  }
}
```

The managed settings deliberately carry no developer identity. Each device still needs its own. See [Set a developer identity on every device](#set-a-developer-identity-on-every-device).

### CLI env vars

Each developer sets the **CLI environment block** once on their machine, before starting Copilot CLI. The Copilot desktop app and VS Code need the same variables. Replace `DEVELOPER_EMAIL` with that developer's work email, the one their Git commits use, so the telemetry joins the same developer record.

Above the block, pick the developer's operating system: **Windows** (selected first), **macOS**, or **Linux**. Each tab says where the block goes:

- **Windows:** run the commands in PowerShell. They save the variables to the developer's Windows user account, so they apply to every app the developer starts, including other apps that send OpenTelemetry data. To remove a variable, run `[Environment]::SetEnvironmentVariable('VARIABLE_NAME', $null, 'User')`.
- **macOS:** add the lines to `~/.zshrc`, or to the profile of the shell the developer uses.
- **Linux:** add the lines to `~/.bashrc`, or to the profile of the shell the developer uses.

WSL has its own environment. If Copilot runs on both Windows and WSL, set the variables inside WSL too.

The macOS and Linux block looks like this, with your own token filled in. The Windows tab gives the same variables as one PowerShell command each.

```bash
export COPILOT_OTEL_ENABLED="true"
export OTEL_EXPORTER_OTLP_ENDPOINT="https://otel-devex.gitkraken.com"
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic <YOUR_ORG_AUTH_TOKEN>"
export OTEL_RESOURCE_ATTRIBUTES="user.email=DEVELOPER_EMAIL"
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT="false"
```

Afterwards, restart the terminal, Copilot CLI, the Copilot desktop app, and VS Code so they load the variables. Copilot CLI and desktop app sessions appear together in Insights.

To check the setup, open a new terminal and run `echo $COPILOT_OTEL_ENABLED` and `echo $OTEL_RESOURCE_ATTRIBUTES` (in PowerShell, `$env:COPILOT_OTEL_ENABLED` and `$env:OTEL_RESOURCE_ATTRIBUTES`). They should print `true` and `user.email=` followed by the developer's own address. If you still see `DEVELOPER_EMAIL`, the placeholder was not replaced.

### VS Code settings

Add the **VS Code config** setting to VS Code's settings, set the same environment variables as the [CLI env vars](#cli-env-vars) block, then restart VS Code. Quit VS Code completely and start it again; reloading the window is not enough.

```json
{
  "github.copilot.chat.otel.enabled": true
}
```

> **The setting alone sends nothing.** It only turns telemetry on. The endpoint, auth token, and developer identity come from the environment variables, so VS Code must start in an environment where they're set.

### Set a developer identity on every device

> **Every device must set its own developer identity**, either through manual config or your MDM. Set `OTEL_RESOURCE_ATTRIBUTES` to include `user.email=<developer email>` (replace `DEVELOPER_EMAIL` in the snippet), using the email on the developer's Git commits. Do not put one shared email in managed settings, or every event will be attributed to the same person.

### Copilot telemetry and the GitHub Copilot connection

GitHub Copilot has two separate connections, and you can connect either or both:

| | **GitHub Copilot** connection (API) | **Agent OTel Data** — GitHub Copilot |
| --- | --- | --- |
| **Set up with** | A personal access token (classic, or fine-grained for an organization), in the **GitHub Copilot** tile | The Copilot config from the Agent OTel Data setup view, on each device or through managed settings |
| **What it reports** | GitHub's daily Copilot usage metrics for an organization or enterprise | Telemetry from each developer's Copilot CLI, Copilot desktop app, and VS Code, grouped into sessions |
| **History** | Up to the last 90 days | None: data starts with each developer's next session |
| **Cost** | An estimate: a daily share of the seat price plus AI credits, with CLI tokens priced only on days without credits. No per-model Copilot spend is shown | Per-model cost for the usage it captures. By default, this cost replaces the API connection's estimate for developers who report it; to pick one source for everyone, see [Copilot cost source](/gk-insights/ai-adoption-settings#copilot-cost-source) |
| **[AI Sessions](/gk-insights/ai-adoption-ai-sessions)** | Not grouped into sessions, so its activity appears on the other Insights pages | Included |

Both report as **GitHub Copilot** in Insights. To set up the API connection, see [GitHub Copilot](/gk-insights/ai-adoption-connect-ai-tools#github-copilot) on the AI Coding Tools page.

---

## Link AI sessions to pull requests

The GitKraken CLI links Claude Code and GitHub Copilot CLI sessions to their pull requests, commits, and issues on [AI Sessions](/gk-insights/ai-adoption-ai-sessions). Agent telemetry alone records what happened in a session, not which repository, branch, or commit it worked on. Each developer sets up the GitKraken CLI on their own machine. First, [enable Agent OTel Data](#enable-agent-otel-data) for your organization. The AI tool's own telemetry must already reach Insights through it.

1. Install the GitKraken CLI with `npm install -g @gitkraken/gk`. This needs Node.js and npm.
2. Install the GitKraken hook for each AI tool the developer uses: `gk ai hook install claude-code` for Claude Code, and `gk ai hook install copilot` for GitHub Copilot CLI.
3. Run `gk insights setup --token <YOUR_ORG_AUTH_TOKEN> --email <DEVELOPER_EMAIL>`. Use the **Authentication token** from the Agent OTel Data setup view and the email the developer uses in Insights. Setup also configures telemetry for the supported AI tools it finds on the machine and sends a test record to Insights.
4. Check the setup with `gk insights status --check`. The **Git context** line in its output shows whether git context is sent to Insights, and for which AI tools.
5. Start a new Claude Code or Copilot CLI session.

Only sessions started after setup are linked. Earlier sessions stay unlinked. Allow up to 24 hours for links to appear. A session is linked once the pull request or commit it worked on has also synced from your git provider.

---

## Troubleshooting

If an agent sends no telemetry, find the symptom below:

| Symptom | What's happening | Fix |
| --- | --- | --- |
| **Cannot change Claude Code org settings** | You're an admin, not the org Owner | Only the Anthropic org **Owner** can apply the telemetry snippet |
| **Claude Code settings applied but no telemetry** | Clients pick up OTel config only on a full restart | Have developers fully restart Claude Code |
| **No Claude Code telemetry through the gateway** | The gateway has not been restarted, or developers have not approved its telemetry settings yet | Restart the gateway after editing `gateway.yaml`, and have developers start a new Claude Code session and approve the settings |
| **No Claude Cowork telemetry** | Claude Desktop is older than the minimum version, or no one has used Cowork since the settings were saved | Update Claude Desktop (1.1.4173 or later for local sessions, 1.22209.3 or later for cloud sessions), and allow 24 hours of active Cowork use |
| **No Codex telemetry** | The snippet is in the wrong path, Notepad saved it as `config.toml.txt`, or the developer is running a pre-release build of the Codex desktop app | Verify the per-OS `config.toml` path and the file extension, and have developers run a stable Codex build. Pre-release and alpha builds can drop OTel events |
| **All Copilot telemetry is attributed to one person** | One shared email was set for every device | Set `OTEL_RESOURCE_ATTRIBUTES` to `user.email=<developer email>` per device, not in managed settings |
| **No Copilot telemetry from VS Code** | Only the settings toggle is set, or VS Code was not restarted | Set the environment variables where VS Code starts, restart the terminal and Copilot CLI, then quit VS Code completely and start it again |

For general connection troubleshooting, see [Troubleshooting setup](/gk-insights/ai-adoption-connect-your-data#troubleshooting-setup) on the Connect Your Data overview.

---

## After connecting

After your connection is active, continue with the remaining setup steps on the [Connect Your Data](/gk-insights/ai-adoption-connect-your-data) overview:

- [Set your benchmarks](/gk-insights/ai-adoption-connect-your-data#set-your-benchmarks)
- [Map developer identities](/gk-insights/ai-adoption-connect-your-data#map-developer-identities)
- [Invite your team](/gk-insights/ai-adoption-connect-your-data#invite-your-team)
