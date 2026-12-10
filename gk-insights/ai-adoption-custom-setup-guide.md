---
title: Custom Setup Guide for GitKraken Insights
description: "Answer a few questions about the services your organization uses to get a GitKraken Insights setup guide with only the steps you need, ready to save as a PDF."
post_date: "2026-12-02 16:13:05"
post_excerpt: "Answer a few questions about the services your organization uses to get a GitKraken Insights setup guide with only the steps you need, ready to save as a PDF."
product: GitKraken Insights
content_type: how-to
audience: admin
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, Bitbucket, Bitbucket Data Center, Azure DevOps, Azure DevOps Server, GitLab, GitLab Self-Managed, Claude Code, Claude Cowork, Codex, Cursor, GitHub Copilot, Gemini CLI, Devin, OpenCode, Jira Cloud, Jira Data Center, Linear, YouTrack, YouTrack Server, ClickUp, BambooHR]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: blue
    card_description: Answer a few questions and get setup steps for only the services you use
    card_icon: list-check
    layout: setup-guide
    nav_category: connect-your-data
    nav_label: Custom Setup Guide
    nav_order: 5
    page_type: content
    rank_math_description: "Answer a few questions about the services your organization uses to get a GitKraken Insights setup guide with only the steps you need, ready to save as a PDF."
---
<kbd>Last updated: December 2026</kbd>

Answer a few questions about the services your organization uses, and this page builds a GitKraken Insights setup guide with only the steps you need, in the order to do them. Each step says why it matters, what you need before you start, and who in your organization has that access. Save the finished guide as a PDF to share it with the people who will help.

## Before you start

Setups stall most often when the person doing the setup lacks a permission they need. Line up the right people before you begin. In larger organizations, approval for a git-provider token can take days, so request it first.

Adding data connections in **Insights → Settings → Data Connections** needs an **Owner** or **Admin** of your GitKraken organization. Anyone else sees the page as read-only.

**Who to ask.** Each step names the person who has the access it needs.

## Git hosting

**Required question.** Where does your team's code live? Choose every git provider you use.

Your git provider is the foundation of Insights: it powers every pull request, commit, contributor, and cycle-time metric. Connect it first.

### GitHub

**Why.** Syncs repositories, pull requests, and contributors from GitHub organizations on github.com, including GitHub Enterprise Cloud.

**You need.** The GitKraken Insights GitHub App installed on your organization, or a personal access token with read-only permissions. The App is recommended: it has no token to create or rotate. The App is available on request: your GitKraken account team enables it, and until then GitHub connects with a token.

**Who.** A GitHub organization owner installs the App. A member can request it, and an owner approves the request. A token needs someone who can create a token with access to the organization's repositories.

**Question.** How will you connect GitHub?

#### GitHub App, as an organization owner

**Steps.** Follow these sections of Connect GitHub, in order:

- [Start the GitHub connection](/gk-insights/ai-adoption-connect-github#github)
- [Connect with the GitHub App](/gk-insights/ai-adoption-connect-github#connect-with-the-github-app)
- [If you're an owner of the GitHub organization](/gk-insights/ai-adoption-connect-github#if-youre-an-owner-of-the-github-organization)
- [Manage a GitHub App connection](/gk-insights/ai-adoption-connect-github#manage-a-github-app-connection)

#### GitHub App, requested from an owner

**Steps.** Follow these sections of Connect GitHub, in order:

- [Start the GitHub connection](/gk-insights/ai-adoption-connect-github#github)
- [Connect with the GitHub App](/gk-insights/ai-adoption-connect-github#connect-with-the-github-app)
- [If you're an owner of the GitHub organization](/gk-insights/ai-adoption-connect-github#if-youre-an-owner-of-the-github-organization)
- [If you're not an owner of the GitHub organization](/gk-insights/ai-adoption-connect-github#if-youre-not-an-owner-of-the-github-organization)
- [Manage a GitHub App connection](/gk-insights/ai-adoption-connect-github#manage-a-github-app-connection)

#### Personal access token

**Steps.** Follow these sections of Connect GitHub, in order:

- [Start the GitHub connection](/gk-insights/ai-adoption-connect-github#github)
- [Connect with a personal access token](/gk-insights/ai-adoption-connect-github#connect-with-a-personal-access-token)
- [Fine-grained vs. classic token](/gk-insights/ai-adoption-connect-github#fine-grained-vs-classic-token)
- [Required permissions (read-only)](/gk-insights/ai-adoption-connect-github#required-permissions-read-only)

### GitHub Enterprise Server

**Why.** Syncs repositories, pull requests, and contributors from a GitHub server you run yourself.

**You need.** The server reachable from GitKraken over `https` with a publicly-trusted certificate, and a personal access token with the `repo` and `read:org` scopes.

**Who.** Whoever runs the server, to confirm GitKraken can reach it.

**Steps.** Follow this section of Connect GitHub:

- [GitHub Enterprise Server](/gk-insights/ai-adoption-connect-github#github-enterprise-server)

### Bitbucket

**Why.** Syncs repositories, pull requests, and contributors from Bitbucket Cloud workspaces.

**You need.** A scoped Atlassian API token with the Bitbucket scopes, and the Atlassian account email it was created for. Atlassian tokens expire after 365 days at most, and syncing stops when the token does.

**Who.** An admin of your Bitbucket workspace.

**Steps.** Follow these sections of Connect Bitbucket, in order:

- [Connect Bitbucket](/gk-insights/ai-adoption-connect-bitbucket#bitbucket)
- [Required token scopes](/gk-insights/ai-adoption-connect-bitbucket#required-token-scopes)

### Bitbucket Data Center

**Why.** Syncs repositories, pull requests, and contributors from a Bitbucket server you run yourself.

**You need.** The server reachable from GitKraken over `https` with a publicly-trusted certificate, and an HTTP access token with read access to the projects and repositories you want to sync.

**Who.** Whoever runs the server, to confirm GitKraken can reach it and to create the token.

**Steps.** Follow this section of Connect Bitbucket:

- [Bitbucket Data Center](/gk-insights/ai-adoption-connect-bitbucket#bitbucket-data-center)

### Azure DevOps

**Why.** Syncs repositories, pull requests, and contributors from an Azure DevOps organization, and can also sync work items from Azure Boards.

**You need.** A personal access token with **Code (Read)** and **Build (Read)**, plus **Work Items (Read)** to sync Azure Boards. Organizations often limit how long a token lasts, so note its expiration.

**Who.** An account that can see every project you want to sync.

**Steps.** Follow this section of Connect Azure DevOps:

- [Connect Azure DevOps](/gk-insights/ai-adoption-connect-azure-devops#azure-devops)

### Azure DevOps Server

**Why.** Syncs repositories, pull requests, and contributors from an Azure DevOps Server collection you run yourself.

**You need.** Azure DevOps Server 2022 or newer, reachable from GitKraken over `https` with a publicly-trusted certificate, and a personal access token with the same scopes as Azure DevOps.

**Who.** Whoever runs the server, and an account that can see every project you want to sync.

**Steps.** Follow these sections of Connect Azure DevOps, in order:

- [Create the token](/gk-insights/ai-adoption-connect-azure-devops#azure-devops)
- [Azure DevOps Server](/gk-insights/ai-adoption-connect-azure-devops#azure-devops-server)

### GitLab

**Why.** Syncs projects, merge requests, and contributors from GitLab groups on gitlab.com.

**You need.** A personal access token: a legacy token with the `read_api` scope, or a fine-grained token with the permissions listed in its section.

**Who.** An account with access to the groups you want to sync.

**Steps.** Follow these sections of Connect GitLab, in order:

- [Connect GitLab](/gk-insights/ai-adoption-connect-gitlab#gitlab)
- [Choose a token type](/gk-insights/ai-adoption-connect-gitlab#choose-a-token-type)

### GitLab Self-Managed

**Why.** Syncs projects, merge requests, and contributors from a GitLab instance you run yourself.

**You need.** The server reachable from GitKraken over `https` with a publicly-trusted certificate, and a personal access token. Fine-grained tokens need GitLab 18.10 or later.

**Who.** Whoever runs the server, and an account with access to the groups you want to sync.

**Steps.** Follow these sections of Connect GitLab, in order:

- [Choose a token type](/gk-insights/ai-adoption-connect-gitlab#choose-a-token-type)
- [GitLab Self-Managed](/gk-insights/ai-adoption-connect-gitlab#gitlab-self-managed)

## AI coding tools

**Question.** Which AI coding tools does your team use? Choose every tool you want to measure.

Insights measures AI adoption from your AI coding tools, so connect at least one. Some tools send telemetry from each developer's sessions; GitKraken reads the others centrally through their APIs.

### Enable Agent OTel Data

**Needed for.** Claude Code, Claude Cowork, OpenAI Codex, Gemini CLI, OpenCode, GitHub Copilot telemetry

**Why.** Every telemetry-based tool sends to one connection, Agent OTel Data. Turning it on creates your organization's collector endpoint and authentication token, and the setup view gives you a ready-to-paste config for each agent. Claude Cowork takes the endpoint and token instead of a config.

**You need.** Nothing beyond Owner or Admin access to your GitKraken organization. Treat the authentication token like any other secret.

**Steps.** Follow this section of Connect Agent OTel Data:

- [Enable Agent OTel Data](/gk-insights/ai-adoption-connect-otel#enable-agent-otel-data)

### Claude Code

**Why.** Sends Claude Code usage from each developer's next session after the config takes effect. There is no backfill.

**You need.** A **Claude for Teams or Enterprise** plan for the team config, or a self-hosted Claude apps gateway (Amazon Bedrock, Google Cloud Vertex AI, or Microsoft Foundry).

**Who.** The **Owner** of your Claude organization (Admins cannot change org-managed settings), or whoever runs your Claude apps gateway.

**Question.** How do your developers reach Claude Code?

#### Through a Claude for Teams or Enterprise plan

**Steps.** Follow these sections of Connect Agent OTel Data, in order:

- [Claude Code](/gk-insights/ai-adoption-connect-otel#claude-code)
- [Team config: organization-managed settings](/gk-insights/ai-adoption-connect-otel#team-config-organization-managed-settings)

#### Through a Claude apps gateway

**Steps.** Follow these sections of Connect Agent OTel Data, in order:

- [Claude Code](/gk-insights/ai-adoption-connect-otel#claude-code)
- [Claude apps gateway](/gk-insights/ai-adoption-connect-otel#claude-apps-gateway)

### Claude Cowork

**Why.** Sends Cowork activity to Insights, where it appears alongside Claude Code and is tagged as Cowork. One setting covers your whole Claude organization.

**You need.** Claude Desktop 1.1.4173 or later for local sessions, and 1.22209.3 or later for cloud sessions. Older clients send nothing.

**Who.** An **Admin** of your Claude organization.

**Steps.** Follow this section of Connect Agent OTel Data:

- [Claude Cowork](/gk-insights/ai-adoption-connect-otel#claude-cowork)

### OpenAI Codex

**Why.** Sends Codex CLI usage from each new session after the config is in place. There is no backfill.

**You need.** An `[otel]` block in each developer's `config.toml`. Your MDM can push it to every machine, or each developer adds it.

**Who.** Whoever manages your MDM, or each developer.

**Steps.** Follow this section of Connect Agent OTel Data:

- [OpenAI Codex](/gk-insights/ai-adoption-connect-otel#openai-codex)

### Gemini CLI

**Why.** Sends Gemini CLI usage from each developer's sessions. There is no backfill. Gemini CLI is available on request: your GitKraken account team enables it.

**You need.** Environment variables in each developer's shell profile, each with that developer's own email so usage is attributed to the right person.

**Who.** Whoever manages your MDM, or each developer.

**Steps.** Follow this section of Connect Agent OTel Data:

- [Gemini CLI](/gk-insights/ai-adoption-connect-otel#gemini-cli)

### OpenCode

**Why.** Sends OpenCode usage from each developer's sessions. OpenCode is available on request: your GitKraken account team enables it and provides the plugin package.

**You need.** OpenCode 1.18.0 or later and the GitKraken plugin package from your account team.

**Who.** Each developer, who adds the plugin and their own email to their OpenCode config.

**Steps.** Follow this section of Connect Agent OTel Data:

- [OpenCode](/gk-insights/ai-adoption-connect-otel#opencode)

### GitHub Copilot telemetry

**Why.** Sends per-session telemetry from each developer's Copilot CLI and VS Code, with per-model cost. It works on its own or alongside the GitHub Copilot usage metrics connection.

**You need.** A developer identity on every device: each developer's own email, the one on their Git commits.

**Who.** Whoever manages your GitHub Enterprise managed settings, or each developer.

**Question.** How will you roll out Copilot telemetry?

#### GitHub Enterprise managed settings

**Steps.** Follow these sections of Connect Agent OTel Data, in order:

- [GitHub Copilot (OpenTelemetry)](/gk-insights/ai-adoption-connect-otel#github-copilot-opentelemetry)
- [Managed settings (Enterprise)](/gk-insights/ai-adoption-connect-otel#managed-settings-enterprise)
- [Set a developer identity on every device](/gk-insights/ai-adoption-connect-otel#set-a-developer-identity-on-every-device)

#### Each developer, in the Copilot CLI

**Steps.** Follow these sections of Connect Agent OTel Data, in order:

- [GitHub Copilot (OpenTelemetry)](/gk-insights/ai-adoption-connect-otel#github-copilot-opentelemetry)
- [CLI env vars](/gk-insights/ai-adoption-connect-otel#cli-env-vars)
- [Set a developer identity on every device](/gk-insights/ai-adoption-connect-otel#set-a-developer-identity-on-every-device)

#### Each developer, in VS Code

**Steps.** Follow these sections of Connect Agent OTel Data, in order:

- [GitHub Copilot (OpenTelemetry)](/gk-insights/ai-adoption-connect-otel#github-copilot-opentelemetry)
- [CLI env vars](/gk-insights/ai-adoption-connect-otel#cli-env-vars)
- [VS Code settings](/gk-insights/ai-adoption-connect-otel#vs-code-settings)
- [Set a developer identity on every device](/gk-insights/ai-adoption-connect-otel#set-a-developer-identity-on-every-device)

### GitHub Copilot usage metrics

**Why.** Pulls GitHub's daily Copilot usage metrics for an organization or enterprise, with up to the last 90 days of history. The data always runs 2 to 3 days behind.

**You need.** The **Copilot usage metrics** policy enabled on the organization or enterprise, and a personal access token whose owner can view Copilot metrics. If your organization uses SAML single sign-on, authorize the token for it.

**Who.** An organization or enterprise owner, or a member with permission to view Copilot metrics.

**Steps.** Follow this section of Connect AI Coding Tools:

- [GitHub Copilot](/gk-insights/ai-adoption-connect-ai-tools#github-copilot)

### Cursor

**Why.** Pulls your Cursor team's usage centrally, including the last 90 days. Developers install nothing.

**You need.** A Cursor **team** API key. A personal key cannot see the team's usage.

**Who.** A Cursor team admin.

**Steps.** Follow this section of Connect AI Coding Tools:

- [Cursor (API key)](/gk-insights/ai-adoption-connect-ai-tools#cursor-api-key)

### Devin

**Why.** Pulls Devin session activity centrally, including the last 90 days. Devin is available on request: your GitKraken account team enables it.

**You need.** An API key for a Devin service user with the **Admin** role, and your Devin organization ID.

**Who.** An admin of your Devin organization.

**Steps.** Follow this section of Connect AI Coding Tools:

- [Devin](/gk-insights/ai-adoption-connect-ai-tools#devin)

## Issue tracking

**Question.** Where does your team track issues? Choose every tracker you want in Insights.

Issue trackers are optional. They add cycle-time start signals, link issues to pull requests, and supply the customer bugs behind Change Failure Rate and Mean Time to Recovery.

### Jira

**Why.** Syncs issues from Jira Cloud sites on `atlassian.net`, and can flag customer bugs for Change Failure Rate.

**You need.** An Atlassian API token made with **Create API token** (scoped tokens do not work yet), the account email it was created for, and your site URL.

**Who.** A Jira admin.

**Steps.** Follow these sections of Connect Jira & BambooHR, in order:

- [Connect Jira](/gk-insights/ai-adoption-connect-jira-bamboohr#jira)
- [Link issues to pull requests](/gk-insights/ai-adoption-connect-jira-bamboohr#link-issues-to-pull-requests)
- [Detect customer bugs for Change Failure Rate](/gk-insights/ai-adoption-connect-jira-bamboohr#configure-change-failure-rate-cfr)

### Jira Data Center

**Why.** Syncs issues from a Jira server you run yourself, and can flag customer bugs for Change Failure Rate. Jira Data Center is available on request: your GitKraken account team enables it.

**You need.** A Jira personal access token, and the server reachable from GitKraken at an `https` URL.

**Who.** A Jira admin.

**Steps.** Follow these sections of Connect Jira & BambooHR, in order:

- [Connect Jira Data Center](/gk-insights/ai-adoption-connect-jira-bamboohr#connect-jira-data-center)
- [Link issues to pull requests](/gk-insights/ai-adoption-connect-jira-bamboohr#link-issues-to-pull-requests)
- [Detect customer bugs for Change Failure Rate](/gk-insights/ai-adoption-connect-jira-bamboohr#configure-change-failure-rate-cfr)

### Linear

**Why.** Syncs issues from the Linear teams you list, and can flag defects for Change Failure Rate and Mean Time to Recovery.

**You need.** A Linear personal API key with **Read** access, your workspace URL, and the keys of the teams to sync.

**Who.** A Linear account that can see the teams you want to sync.

**Steps.** Follow these sections of Connect Linear & YouTrack, in order:

- [Connect Linear](/gk-insights/ai-adoption-connect-linear-youtrack#linear)
- [Detect defects for Change Failure Rate](/gk-insights/ai-adoption-connect-linear-youtrack#detect-defects-for-change-failure-rate)
- [Link issues to pull requests](/gk-insights/ai-adoption-connect-linear-youtrack#link-issues-to-pull-requests)
- [Verify the connection](/gk-insights/ai-adoption-connect-linear-youtrack#verify-the-connection)

### YouTrack

**Why.** Syncs issues from YouTrack Cloud or YouTrack Server projects you list, and can flag defects for Change Failure Rate and Mean Time to Recovery.

**You need.** A YouTrack permanent token with the **YouTrack** scope, your instance URL, and the short names of the projects to sync.

**Who.** A YouTrack account that can see the projects you want to sync.

**Steps.** Follow these sections of Connect Linear & YouTrack, in order:

- [Connect YouTrack](/gk-insights/ai-adoption-connect-linear-youtrack#youtrack-and-youtrack-server)
- [Detect defects for Change Failure Rate](/gk-insights/ai-adoption-connect-linear-youtrack#detect-defects-for-change-failure-rate)
- [Link issues to pull requests](/gk-insights/ai-adoption-connect-linear-youtrack#link-issues-to-pull-requests)
- [Verify the connection](/gk-insights/ai-adoption-connect-linear-youtrack#verify-the-connection)

### ClickUp

**Why.** Syncs tasks from the ClickUp spaces you list, and can flag defects for Change Failure Rate and Mean Time to Recovery.

**You need.** A ClickUp personal API token, your workspace name, and the names of the spaces to sync.

**Who.** A ClickUp account that can see every space you want to sync.

**Steps.** Follow these sections of Connect ClickUp, in order:

- [Create a ClickUp API token](/gk-insights/ai-adoption-connect-clickup#create-a-clickup-api-token)
- [Connect ClickUp](/gk-insights/ai-adoption-connect-clickup#connect-clickup)
- [Detect defects for Change Failure Rate](/gk-insights/ai-adoption-connect-clickup#detect-defects-for-change-failure-rate)
- [Link tasks to pull requests](/gk-insights/ai-adoption-connect-clickup#link-tasks-to-pull-requests)
- [When a task counts as started](/gk-insights/ai-adoption-connect-clickup#when-a-task-counts-as-started)

### Azure Boards

**Why.** Syncs work items through an Azure DevOps or Azure DevOps Server connection, and can flag defects for Change Failure Rate.

**You need.** An Azure DevOps or Azure DevOps Server connection whose token has **Work Items (Read)**.

**Who.** The person who set up the Azure DevOps connection.

**Steps.** Follow this section of Connect Azure DevOps:

- [Sync work items from Azure Boards](/gk-insights/ai-adoption-connect-azure-devops#sync-work-items-from-azure-boards)

### Track releases for Change Failure Rate

**Needed for.** Jira, Jira Data Center, Linear, YouTrack, ClickUp, Azure Boards

**Why.** Change Failure Rate is the share of releases followed by a customer bug, so Insights needs your releases as well as your tracker's defect rule. Until both are set, the Change Failure Rate cards show a setup message instead of a rate.

**You need.** The release signal each repository uses, such as GitHub releases, Git tags, or a pipeline, set in **Settings → Releases**. The defect rule is part of your tracker's own step.

**Steps.** Follow this section of Connect Jira & BambooHR:

- [Track releases for Change Failure Rate](/gk-insights/ai-adoption-connect-jira-bamboohr#track-releases-for-change-failure-rate)

## Releases from other tools

**Question.** Do you ship releases that your git provider does not record, for example from an external CI/CD system?

Insights detects releases from your git provider: releases, tags, pipelines, deployments, or release-branch merges. Releases it cannot detect can be sent through an API instead.

### Manual Releases API

**Why.** Records releases from your own tooling so Deployment Frequency, Lead Time, and Change Failure Rate count them.

**You need.** A GitKraken API key, created in the **Security settings** tab of your gitkraken.dev account, and a way to call the API from your release tooling. API keys are available on request: your GitKraken account team enables them.

**Who.** Whoever owns your release pipeline or CI/CD scripts. The API key must belong to an Owner or Admin of your GitKraken organization.

**Steps.** Follow these sections of the Manual Releases API, in order:

- [Generate an API key](/gk-insights/ai-adoption-manual-releases-api#generate-an-api-key)
- [Authenticate](/gk-insights/ai-adoption-manual-releases-api#authenticate)
- [Create a manual release](/gk-insights/ai-adoption-manual-releases-api#create-a-manual-release)

## Time off

**Question.** How should Insights learn about time off, so vacation days are left out of your metrics?

### BambooHR

**Why.** Syncs your team's paid time off from BambooHR's Who's Out calendar feed, so analytics exclude vacation days.

**You need.** The Who's Out iCal feed URL, generated by an account that sees the whole company's calendar. The URL is the credential, so treat it as a secret.

**Who.** Someone who sees the whole company's Who's Out calendar, usually an HR admin.

**Steps.** Follow this section of Connect Jira & BambooHR:

- [Connect BambooHR](/gk-insights/ai-adoption-connect-jira-bamboohr#bamboohr)

### Mark time off by hand

**Why.** Marks or clears single days of time off from the Developers page, with or without BambooHR.

**You need.** Owner or Admin access to your GitKraken organization. Team leads can also mark time off for developers on their own teams.

**Steps.** Follow this section of Connect Jira & BambooHR:

- [Mark time off by hand](/gk-insights/ai-adoption-connect-jira-bamboohr#mark-time-off-by-hand)

## Finish setup

These steps apply whatever you connected. Start them after your git provider has been syncing for a while: identity mapping works best after about 12 hours.

### Set your benchmarks

**Why.** A few business inputs, such as the developer hourly rate, let Insights translate engineering activity into ROI.

**Steps.** Follow this section of Connect Your Data:

- [Set your benchmarks](/gk-insights/ai-adoption-connect-your-data#set-your-benchmarks)

### Map developer identities

**Why.** Each developer can appear under several emails and accounts across your git provider and AI tools. Merging them gives each person 1 record, so their AI usage and their code count together.

**Steps.** Follow this section of Connect Your Data:

- [Map developer identities](/gk-insights/ai-adoption-connect-your-data#map-developer-identities)

### Organize your teams

**Why.** Teams power the By Team view, team cohorts, and the team filters across the dashboard. Set them up once and every view reuses them.

**Steps.** Follow this section of Connect Your Data:

- [Organize your teams](/gk-insights/ai-adoption-connect-your-data#organize-your-teams)

### Invite your team

**Why.** People need a role in your GitKraken organization to view Insights.

**Steps.** Follow this section of Connect Your Data:

- [Invite your team](/gk-insights/ai-adoption-connect-your-data#invite-your-team)

## What to expect

Git data and AI tool data arrive on different schedules. Give each source a full 24 hours before you treat an empty dashboard as a problem.

**Steps.** Read these sections of Connect Your Data:

- [What to expect after setup](/gk-insights/ai-adoption-connect-your-data#what-to-expect-after-setup)
- [When your AI tool data appears](/gk-insights/ai-adoption-connect-your-data#when-your-ai-tool-data-appears)
- [Troubleshooting setup](/gk-insights/ai-adoption-connect-your-data#troubleshooting-setup)
