---
title: Data Collection in GitKraken Insights
description: "GitKraken Insights collects activity metadata, not source code, from your Git hosts, Jira, and agent telemetry, and your organization role decides who sees it."
post_date: "2026-12-04 19:13:57"
post_excerpt: "GitKraken Insights collects activity metadata, not source code, from your Git hosts, Jira, and agent telemetry, and your organization role decides who sees it."
product: GitKraken Insights
content_type: reference
audience: admin
plan_required: GitKraken Insights
integrations: [GitHub, Bitbucket, Azure DevOps, Jira Cloud, Jira Data Center, Claude Code, Codex, GitHub Copilot, Gemini CLI]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: red
    card_description: What Insights collects from each source and who can see it
    card_icon: database
    nav_category: admin
    nav_label: Data Collection
    nav_order: 40
    page_type: content
    rank_math_description: "GitKraken Insights collects activity metadata, not source code, from your Git hosts, Jira, and agent telemetry, and your organization role decides who sees it."
---
<kbd>Last updated: December 2026</kbd>

GitKraken Insights collects activity metadata from the tools you connect to power its engineering-intelligence and AI-adoption reporting. For the access each integration needs, see [Security & Permissions](/gk-insights/ai-adoption-security-permissions).

---

## How Insights secures and stores data

The following table summarizes the data Insights collects, how it is secured in transfer, where it is stored, and how it is secured in storage:

| Data | What Insights collects | Secured in transfer | Storage location | Secured in storage |
| --- | --- | --- | --- | --- |
| **GitHub, Bitbucket, and Azure DevOps** | Repository details, changed file paths, and pull request, commit, code review, and release metadata. See [Git host and Jira data collected](#git-host-and-jira-data-collected). | Encrypted with TLS | Postgres (Amazon RDS) | Encrypted at rest (AES-256) |
| **Jira** | Issue and incident metadata: key, summary, type, status, timestamps, assignee, and change history. | Encrypted with TLS | Postgres (Amazon RDS) and Amazon S3 | Encrypted at rest (AES-256) |
| **Work-type classification** | The pull request or commit title, its description text, line counts, and the list of changed file names. | Encrypted with TLS | Amazon S3 | Encrypted at rest (AES-256) |
| **Agent telemetry** (Claude Code and OpenAI Codex) | Event metadata such as event type, model, tool name, token and cost metrics, and user email. See [Agent telemetry collected](#agent-telemetry-collected). | Encrypted with TLS | Amazon S3 and Postgres (Amazon RDS) | Encrypted at rest (AES-256) |
| **Connection credentials** | The credential each data connection needs to sync. See [How credentials are protected](/gk-insights/ai-adoption-security-permissions#how-credentials-are-protected). | Encrypted with TLS | Postgres (Amazon RDS) | Encrypted with AWS Key Management Service (KMS) before storing |

---

## What GitKraken collects from Git hosts and Jira

These details apply to the GitHub, Bitbucket, Azure DevOps, and Jira connections. AI coding tools such as Claude Code and OpenAI Codex use a different path; see [What GitKraken collects from agent telemetry](#what-gitkraken-collects-from-agent-telemetry).

### Git host and Jira data collected

Insights collects the metadata and activity signals that describe how work flows. Depending on what the connected tool provides, this may include:

- Repository details such as name, primary language, default branch, and archived status
- Pull request and merge request metadata: title, status, author, source and target branches, and key timestamps (opened, first review, approved, merged, and closed)
- Change size: lines added, lines removed, and number of files changed
- Changed file paths and the line ranges of each change, without the changed code
- Commit metadata: commit ID, author, timestamp, and commit message
- Code review activity: who reviewed, the outcome (approved, changes requested, or commented), and when
- Release, tag, and deployment or build signals used to measure delivery frequency
- Jira issue and incident metadata: key, summary, type, status, timestamps, change history, and the assignee for defect and incident tracking
- Whether an AI coding assistant co-authored a commit or pull request
- For automatic work-type classification: the pull request or commit title, its description text, line counts, and the list of changed file names, used to categorize the type of work

### Git host and Jira data not stored

Insights does not store the following from your connected tools:

- Source code
- File contents, diffs, or code patches
- Code review comment threads and discussion contents
- Secrets or credentials stored in your repositories

### Git host and Jira identity

- **Author and committer identity** (name, username, and email, as the connected tool provides them) is stored so you can attribute activity within your organization.
- **Jira assignee identity** is stored to attribute defects and incidents for reliability metrics.
- **Identifiers** group and attribute activity. They are not intended to contain any code or content.

### How Git host and Jira data is used

This data powers your reporting in GitKraken Insights, including:

- AI-adoption metrics such as AI-assisted commits and pull requests
- Delivery and flow metrics such as cycle time, throughput, and DORA measures
- Reliability metrics such as change failure rate and recovery time
- Work-type and investment (CapEx) classification
- Team- and organization-level rollups

GitKraken uses this data for customer reporting and product operations. It is not intended to capture or reproduce the contents of your source code, files, or discussions.

---

## What GitKraken collects from agent telemetry

Claude Code and OpenAI Codex send limited event metadata through their built-in OpenTelemetry exporters. GitKraken collects only the fields the source CLI emits, and only while telemetry is enabled — if telemetry is turned off in the CLI, nothing is sent. For setup, see [Connect Agent OTel Data](/gk-insights/ai-adoption-connect-otel).

### Agent telemetry collected

Depending on what the CLI provides, this may include:

- Event type and timestamp
- Provider and model identifier
- Tool name, when an agent invokes a tool
- Token and cost metrics, when available
- Session or conversation identifiers, used to group related activity
- User email and, where the CLI provides them, team or organization identifiers
- Limited operational metadata, such as duration, success or failure status, and cache-related metrics

### Agent telemetry not collected

- Prompt text
- Model responses
- Tool output contents
- Source code
- File contents
- File paths
- Conversation transcripts or chat history
- Environment variables, secrets, or credentials
- Network request or response bodies exchanged with the model provider

### Agent telemetry identity

- **User email** is stored when the CLI provides it, so you can attribute usage within your organization.
- **Team or organization identifiers** are stored only when the CLI or its telemetry configuration provides them.
- **Session and conversation identifiers** group related activity. They are not intended to contain prompt or response content.

### How agent telemetry is used

The telemetry powers your reporting in GitKraken Insights and product operations:

- Adoption metrics such as active users, prompts, and sessions
- Token and cost reporting, when those values are available
- Tool usage metrics, such as invocation volume and success rates
- Team- and organization-level usage rollups

> **Note — GitHub Copilot:** the Copilot snippets GitKraken generates turn content capture off — `captureContent` is `false` in the managed settings (and locked with `lockCaptureContent`), and the CLI block sets `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false`.

> **Note — Gemini CLI:** with `GEMINI_TELEMETRY_LOG_PROMPTS=false`, as the generated snippet sets it, Gemini CLI exports usage data, not content: prompt and response text are not exported. A few fields can still hold content, such as the full command line of a headless `gemini -p` run and tool error messages that include file paths. GitKraken's collector removes these before anything is stored.

References: [Anthropic — Claude Code observability](https://code.claude.com/docs/en/agent-sdk/observability) and [OpenAI — Running Codex safely](https://openai.com/index/running-codex-safely/).

---

## Who can see Insights data

Your GitKraken organization role decides what each person can see in Insights, not their permissions in the Git provider:

- **Owners and Admins** can see repository names, commit messages, and pull request titles for all connected repositories.
- **Leads** can see the same data for all connected repositories, unless your organization limits Leads to their assigned teams.
- **Other members** can see only their own data, on their [GitKraken Insights for Developers](/gk-insights/ai-adoption-insights-for-developers) page, when an owner or admin turns it on.

> **Note — limited availability.** Limiting Leads to their assigned teams is not yet available to every organization. Where it is, an owner or admin turns on **Limit Leads' data visibility to their assigned teams' activity** in **Settings → Data visibility** and assigns each Lead's teams. Each Lead then sees data only for their assigned teams, and pages that cannot be limited to assigned teams are hidden from Leads. A Lead with no team assignments sees no team data.

No role can see file contents, which Insights never stores. For details, see [Who can view Insights](/gk-insights/ai-adoption-security-permissions#who-can-view-insights).

---

## Related pages

- [Security & Permissions](/gk-insights/ai-adoption-security-permissions): how credentials are protected and the access each integration needs.
- [Connect Your Data](/gk-insights/ai-adoption-connect-your-data): the setup guide for every data source.
- [Connect Agent OTel Data](/gk-insights/ai-adoption-connect-otel): telemetry setup for each agent.
