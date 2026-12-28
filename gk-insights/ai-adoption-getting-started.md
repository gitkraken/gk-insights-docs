---
title: Getting Started with AI Adoption in GitKraken Insights
description: "Find your way around GitKraken Insights, with a walkthrough of your first dashboard and quickstarts for executives, engineering leaders, team leads, and admins."
post_date: "2026-06-09 22:49:39"
post_excerpt: "Find your way around GitKraken Insights, with a walkthrough of your first dashboard and quickstarts for executives, engineering leaders, team leads, and admins."
product: GitKraken Insights
content_type: how-to
audience: all
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, GitLab, GitLab Self-Managed, Bitbucket, Bitbucket Data Center, Azure DevOps, Azure DevOps Server, Claude Code, Codex, Cursor, GitHub Copilot, Devin, OpenCode, Jira Cloud, BambooHR]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Orientation, first dashboard, and role-specific quickstarts
    card_icon: compass
    nav_category: getting-started
    nav_label: Getting Started
    nav_order: 10
    page_type: index
    rank_math_description: "Find your way around GitKraken Insights, with a walkthrough of your first dashboard and quickstarts for executives, engineering leaders, team leads, and admins."
---
<kbd>Last updated: December 2026</kbd>

GitKraken Insights is the dashboard your engineering organization uses to see, in one place, how AI tools, code delivery, and team capacity interact. Get oriented in about 10 minutes.

---

## What this product does

Insights connects your git provider, your AI coding tool telemetry, your Jira customer bugs, and your BambooHR PTO calendar, and produces a small set of numbers for engineering leadership.

## What this product does _not_ do

* Insights does not rank or compare individual developers against each other for performance reviews. The scoring framework is designed for _trend reading_ and _cohort comparison_, not for slotting people on a curve.
* It does not replace your standup, your retro, or your one-on-ones. It surfaces patterns that should become conversations.
* It does not produce real-time alerts. The numbers refresh on a window (default 14 days) and are designed for weekly / monthly / quarterly review. To hear when a metric crosses a threshold, set an [alert](/gk-insights/ai-adoption-alerts). Insights checks alerts every hour and emails a daily digest.

## Three pages that matter most

| Page | When to use it |
| --- | --- |
| **/insights/teams** | Weekly leadership review. Team-by-team adoption and delivery, side by side. |
| **/insights/developers** _(the default landing)_ | When you want to drill into individuals: who's a Power User, who's struggling to adopt, who needs onboarding. |
| **Executive View** report, under [Reports](/gk-insights/ai-adoption-reports) | Monthly or quarterly reports up the chain. Pre-shaped for execs with KPI cards and trend lines; if you do not have one yet, [create it from the Executive View template](/gk-insights/ai-adoption-reports#create-a-report). |

## Explore by developer, repository, tool, and session

The **Agent Leaderboard** pages in the sidebar each look at AI adoption from one angle:

| Page | What it shows |
| --- | --- |
| [By Developer](/gk-insights/ai-adoption-developers) | Every developer's scores, spend, and AI sessions, with a detail view for each person. |
| [By Repository](/gk-insights/ai-adoption-repositories) | How ready each repository is for agents, and which teams it belongs to. |
| [By AI Tool & Model](/gk-insights/ai-adoption-ai-tools-comparison) | Side-by-side cohorts of developers by AI tool and by model. |
| [By AI Sessions](/gk-insights/ai-adoption-ai-sessions) | Every AI coding session, and how sessions roll up into pull requests and issues. |

[Reports](/gk-insights/ai-adoption-reports) holds the reports you create or that are shared with you, including reports made from the Executive View, Board Metrics, Team Lead Insights, and Throughput & Quality templates. [Surveys](/gk-insights/ai-adoption-surveys) lists your organization's surveys and their results. Under **Data** in the sidebar, [Annotations](/gk-insights/ai-adoption-annotations) marks events such as a tool rollout on your charts, and [Alerts](/gk-insights/ai-adoption-alerts) notifies you when a metric crosses a threshold. Also under **Data**, Owners and Admins can open the [Audit Log](/gk-insights/ai-adoption-audit-log) to see who changed settings, connections, the roster, dashboards, alerts, and surveys, and when. Members without org-wide access get their own page, [GitKraken Insights for Developers](/gk-insights/ai-adoption-insights-for-developers), once an Owner or Admin turns it on.

## Adjust table columns

Most Insights tables have a **Columns** menu. To choose which columns appear, open **Columns** and select or clear each column under **Visible columns**. To bring every column back, click **Show all**. To resize a column, drag the edge of its header, or focus the edge and use the arrow keys. To undo your resizing, click **Reset widths** in the **Columns** menu. Insights remembers your column choices in this browser. On narrow screens, columns cannot be hidden or resized.

## Read the filter options

The **Team**, **Repositories**, **Org**, and **Developer** filters list every option in your organization, grouped under **Matching code activity** and **No matching code activity** for the selected period and your other filters. If you pick an option with no activity, a note under the filter bar says so, and empty cards and tables read **No activity for the selected filters**. To clear every filter but the timeframe, click **Clear filters**. For an example, see [Set the scope first](/gk-insights/ai-adoption-first-dashboard#set-the-scope-first).

## A note on benchmarks

You'll see ranges throughout the help center labeled "Strong / Fair / Needs attention." These reflect our defaults and what we see across the orgs running Insights. They are not industry benchmarks — every team's context matters too much — so treat the ranges as a starting frame, not a verdict.
