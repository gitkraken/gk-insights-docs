---
title: GitKraken Insights Quickstart for Team Leads
description: "A 15-minute Monday review in GitKraken Insights helps team leads check flow, review health, and stale pull requests on the Teams page and Team Lead Insights."
post_date: "2026-09-01 20:10:02"
post_excerpt: "A 15-minute Monday review in GitKraken Insights helps team leads check flow, review health, and stale pull requests on the Teams page and Team Lead Insights."
product: GitKraken Insights
content_type: how-to
audience: team-lead
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Weekly pulse on flow, blockers, and review health
    card_icon: users
    nav_category: getting-started
    nav_label: For Team Leads
    nav_order: 40
    page_type: content
    rank_math_description: "A 15-minute Monday review in GitKraken Insights helps team leads check flow, review health, and stale pull requests on the Teams page and Team Lead Insights."
---
<kbd>Last updated: December 2026</kbd>

## For team leads

You run one team day-to-day, and GitKraken Insights gives you a weekly pulse on its flow, blockers, and review health from the Teams page and the Team Lead Insights report.

<figure>
  <img src="/wp-content/uploads/gki-team-lead-flow-01-v8@2x.png" class="help-center-img img-bordered" alt="The Team Lead Insights report in GitKraken Insights with Timeframe, Granularity and Filters controls, KPI cards for Throughput, Cycle Time, Review Speed, PR First Pass, WIP, CFR and AI Adoption, and the Cycle Time chart by Coding, Pickup and Review beside Changes Volume by Dimension with bars per team, each with a Totals / Trends switch and a more-options menu." />
  <figcaption>The Team Lead Insights report — flow KPI cards above the Cycle Time chart by phase and Changes Volume by Dimension, each with a Totals / Trends switch.</figcaption>
</figure>

### Your weekly home: `/insights/teams`

Open `/insights/teams` with the date range set to the last 14 days. The team table is your dashboard. Expand your team's row and you get a per-team detail view with **Repos**, **Developers**, **System Metrics**, and **Releases** tabs. The 3 you use most:

1. **Developers** — the team's developers with their scores, including **Tier**, **Agent Adoption Score**, **Agent Autonomy Score**, and **Output Score**, with direct commits in the Output Score breakdown. Hover a Tier badge to see that person's tier score composite, or **On PTO override** for someone on PTO for the whole window.
2. **System Metrics** — the **Cycle Time** chart by phase and the **Average Changes per Developer** chart, with a picker that breaks both down by a dimension such as **By Author**, **By Category**, or **By AI Tier**. The Cycle Time phase breakdown is where you spend most of your time.
3. **Repos** — per-repo readiness scores for every repository that belongs to your team. A repository belongs to the teams an admin assigned it to, or, with none assigned, to the team that contributed the most to it recently, so a shared repository can appear under several teams. Useful when one specific repo needs a config update.

Drill into deeper analyses on other pages:

* **Cycle Time breakdown** on the Team Lead Insights and Throughput & Quality reports, with a **Totals / Trends** switch and a phase-by-phase trend. To change the breakdown, open the card's **⋯** menu and choose **View**.
* **PR Volume** by a dimension such as Author, Category, or AI Tier, on the Throughput & Quality report.
* **WIP** and **PR First Pass** KPI cards on the Team Lead Insights report.
* **Customer Bugs & Change Failure Rate** on the Throughput & Quality report, once your issue tracker connection has defect detection turned on.
* **Cycle Time by Dimension**, **Changes Volume by AI Tier**, and **Customer Bugs by AI Tier** on `/insights/ai-impact`, to compare AI tiers.

Cycle Time starts when work starts, as set by the [Cycle Time Start Signal](/gk-insights/ai-adoption-settings#cycle-time-start-signal) setting.

### The Team Lead Insights report

Open the **Team Lead Insights** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Team Lead Insights** report, create one from the template:

1. On the **All reports** page, click the arrow beside **Create new report**.
2. Under **From template**, click **Create** beside **Team Lead Insights**.
3. Click **Create report**.

For the dialog's other options, see [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

Below the KPI cards, the report shows the Cycle Time chart by phase, **Avg Changes / Developer** (**Changes Volume by Dimension** when you switch it to **Totals**), **Work Distribution**, and **Customer Bugs by Team**. Then come the **Agent Adoption**, **Developer Activity**, and **Open PRs** cards.

#### Team activity

Two cards show how your team uses AI and how each developer is shipping:

* **Agent Adoption** — the share of developers actively using AI beside the share of changed lines written with AI, over a bar of developers per AI tier. Click a tier in the legend to list its developers.
* **Developer Activity** — one row per developer with their **AI Tier**, **Velocity** (merged PRs plus direct commits), **Opened PRs**, and **Reviewed** counts. The **Trend** arrow shows how the developer's composite tier score moved against the previous period; hover it for the points. A dash means there is no earlier score to compare.

<figure>
  <img src="/wp-content/uploads/gki-team-lead-team-tab-01-v3@2x.png" class="help-center-img img-bordered" alt="An Agent Adoption card showing the share of developers actively using AI and of code written with AI over a Power User, Regular, Explorer and Emerging tier bar, above the Developer Activity table listing each developer's AI Tier, Velocity (merged pull requests and direct commits), Opened PRs, Reviewed and a Trend arrow." />
  <figcaption>Agent Adoption above the Developer Activity table.</figcaption>
</figure>

#### Open PRs

The **Open PRs** card lists your team's open pull requests: non-draft pull requests opened in the selected window that are still waiting to merge, oldest first. The header counts how many are open and, when any are stale (open more than 3 days), how many. Each row shows the PR's author, age, size, **Status** (**Awaiting Review**, **In Review**, or **Changes Requested**), **Cycles** (how many times a reviewer requested changes), and category.

To see PRs opened before the window, widen the timeframe or check your repository's PR list.

<figure>
  <img src="/wp-content/uploads/gki-team-lead-review-tab-01-v3@2x.png" class="help-center-img img-bordered" alt="The Open PRs card with its open and stale (>3d) counts and a Columns menu, listing non-draft pull requests oldest first with their PR title and repository, Author, Age, Size, Status, Cycles and Category." />
  <figcaption>The Open PRs card: open PRs, oldest first, with their review status.</figcaption>
</figure>

### If your view is limited to your teams

An owner or admin can limit what Leads see in GitKraken Insights to the teams assigned to them, with **Limit Leads' data visibility to their assigned teams' activity** in [Settings → Data visibility](/gk-insights/ai-adoption-settings#data-visibility-settings). The setting is off by default. While it is on:

* **Your teams.** A **Viewing:** pill in the page header shows how many teams you see, for example **Viewing: 3 teams**. Click it to open **Your visibility**, which lists those teams, grouped by business unit and department when your organization uses them.
* **Pages you can open.** Reports (including reports made from the Executive View, Board Metrics, Team Lead Insights, and Throughput & Quality templates), the Agent Leaderboard pages, AI Impact, CapEx / OpEx, Surveys, and Data Explorer stay open and show your teams' data. On a report someone else created, a note reads **This shared report shows data for your assigned teams only.** See [If your view is limited to your teams](/gk-insights/ai-adoption-reports#if-your-view-is-limited-to-your-teams) on the Reports page. A section that cannot be limited to your teams says so. Annotations also stays open. Other pages, such as Alerts and Settings, are removed from your sidebar, and opening one shows **This page isn't available to Leads**.
* **Drill-downs.** A drill-down that can reach beyond one team or developer says **Results are limited to your assigned teams.**
* **Percentile bands.** When you select **Percentiles** on a trend chart, an **Org-wide** tag beside it shows that the bands cover every developer in your organization, not only your teams.

If no teams are assigned to you yet, the pill reads **Viewing: no teams**. Pages show **No teams are currently assigned to you** until an owner or admin updates your assignments. Annotations stays open.

### What to look at when

The metrics that matter most for a team lead, in priority order:

| Metric | Where | Why you care |
| --- | --- | --- |
| **Cycle Time phase breakdown** | /insights/teams (expanded) or the Team Lead Insights report (Cycle Time chart by phase) | Tells you _which_ phase is your bottleneck. Almost always more useful than the total. |
| **Review Cycles** | The **Cycles** column in PR drill-downs | More PRs with 2 or more cycles means PRs are getting too big or specs are too thin. |
| **First-Pass Rate** | The Team Lead Insights report (**PR First Pass** card) | The clean-merge percentage. A rising number is a strong code-quality signal. |
| **WIP** | The Team Lead Insights report (**WIP** card) | If WIP is rising while Throughput stays flat, your review queue is the constraint. |
| **AI Adoption** | /insights/teams (per-team) and /insights/developers (per-person) | Compare to peer teams of similar size and maturity, not to an absolute number. |
| **CFR** | The Team Lead Insights report (**CFR** card) or the Throughput & Quality report (**Customer Bugs & Change Failure Rate** card) | If your team is shipping fast, watch CFR alongside to make sure quality is not slipping. |

### A useful weekly ritual

A 15-minute Monday review:

1. **Open** `/insights/teams` and expand your team. Note anything visibly off — a team Tier that dropped a band, an Output Score down 30% week-over-week, an unfamiliar developer in the roster.
2. **Open the Cycle Time phase breakdown.** Which phase is biggest? If Pickup dominates, your review queue is the problem and you need a clearing ritual. If Review dominates, your PRs are too big. If Coding dominates, look at WIP and developer-level activity for stalled work.
3. **Walk your team's open PR queue** on the [Open PRs](#open-prs) card of the Team Lead Insights report, or in your repo's PR list for PRs opened before the window. Look at the oldest 5. For each, decide: ship, deadline, or close.
4. **Spot the outlier.** Did anyone have a noticeably high or low Output Score this week? Five-second mention to yourself, not a public callout. Worth a check-in if it persists into next week.

That is it. Closing 5 stale PRs per week is the single most effective flow improvement most teams can make.

### How to interpret the numbers fairly

A few rules of thumb:

| Metric | Rule of thumb |
| --- | --- |
| **Cycle Time** | Under 24h is excellent for small teams. 1–3 days is fine. 4+ days deserves investigation. |
| **First-Pass Rate** | 60–80% is healthy. Higher than 85% can mean reviewers are rubber-stamping. Lower than 50% means PRs are too big or specs are too thin. |
| **Review Cycles** | Average 0–1 is healthy. 2+ usually means PRs are too big. |
| **WIP** | Rule of thumb: 1.5–2× the number of active developers. If your team of 6 has 25 open PRs, you have a WIP problem. |
| **AI Adoption** | Compare to other teams of similar size and maturity, not to an absolute number. |

These are starting points, not laws. Your team's context can move the bar.

### What the dashboard does not tell you

* **Whether a specific PR is good or bad.** Look at the PR.
* **Whether a developer is happy.** Talk to them.
* **Whether your team is overloaded.** WIP gives a hint, but the truth lives in your standup and retro.

### Where to drill further

* **A specific cycle time problem** → [Playbook — Investigate a slow cycle time](/gk-insights/ai-adoption-playbook-slow-cycle-time)
* **A spike in customer bugs** → [Playbook — Interpret a high CFR week](/gk-insights/ai-adoption-playbook-high-cfr)
* **A developer struggling with adoption** → `/insights/developers`, filter to that person, expand the heatmap.
