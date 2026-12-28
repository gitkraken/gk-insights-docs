---
title: Flow & Cycle Time Metrics in GitKraken Insights
description: "When work slows, Flow & Cycle Time metrics in GitKraken Insights show where it gets stuck, and Throughput & Quality charts them beside PR volume and CFR."
post_date: "2026-06-09 22:49:39"
post_excerpt: "When work slows, Flow & Cycle Time metrics in GitKraken Insights show where it gets stuck, and Throughput & Quality charts them beside PR volume and CFR."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, GitLab, Bitbucket, Azure DevOps, Azure DevOps Server, Jira Cloud]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: Cycle Time, Review Cycles, First-Pass Rate, WIP
    card_icon: clock
    nav_category: metrics
    nav_label: Flow & Cycle Time
    nav_order: 30
    nav_parent: ai-adoption-metrics
    page_type: index
    rank_math_description: "When work slows, Flow & Cycle Time metrics in GitKraken Insights show where it gets stuck, and Throughput & Quality charts them beside PR volume and CFR."
---
<kbd>Last updated: December 2026</kbd>

GitKraken Insights tracks how fast work moves through your system, and where it gets stuck, with four flow metrics: Cycle Time, Review Cycles, First-Pass Rate, and WIP.

Where the Output family asks "how much shipped?", Flow asks "how smooth was the journey from idea to merge?" These are the operational metrics — the ones team leads watch weekly and engineering leaders read for systemic patterns.

---

## The metrics

| Metric | What it captures |
| --- | --- |
| [**Cycle Time**](/gk-insights/ai-adoption-flow-cycle-time) | Median hours from work start to merge — the headline flow metric. Charts break it into phases: Coding, Pickup, and Review. |
| [**Review Cycles**](/gk-insights/ai-adoption-flow-review-cycles) | Average rounds of "changes requested" per PR before merge. A signal of PR size and review fit. |
| [**First-Pass Rate**](/gk-insights/ai-adoption-flow-first-pass-rate) | Percent of PRs merged with zero "changes requested" reviews. The clean-merge rate. |
| [**WIP**](/gk-insights/ai-adoption-flow-wip) | Number of currently open PRs. The work-in-progress backlog. |

---

## The cycle phases

When you see Cycle Time broken down, these are the phases:

| Phase | What it measures |
| --- | --- |
| **Coding** | Work start to PR open. The "writing the code" time. |
| **Pickup** | PR open to first review. The "PR sitting unattended" time. |
| **Review** | First review to merge. The "back and forth" time. |

Reading Cycle Time _by phase_ tells you more than reading the total. A 5-day Cycle Time that is 80% Pickup tells you something very different than a 5-day Cycle Time that is 80% Coding.

---

## Read this family

Three common patterns:

1. **Long Pickup phase** → review queue is over-committed. Symptoms: WIP rising, fewer reviewers active. Fix: review-clearing ritual, reviewer rotation.
2. **Long Review phase** → PRs too big, or reviewers asking for too many changes. Symptoms: high Review Cycles, low First-Pass Rate. Fix: split PRs, write better PR descriptions.
3. **Long Coding phase** → could be deep work (fine) or stalled work (not fine). Cross-check with WIP and developer-level activity to tell which.

---

## Throughput & Quality report

The **Throughput & Quality** report brings Cycle Time together with review speed, PR volume, and change-failure trends. Open the **Throughput & Quality** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Throughput & Quality** report, create one from the template:

1. On the **All reports** page, click the arrow beside **Create new report**.
2. Under **From template**, click **Create** beside **Throughput & Quality**.
3. Click **Create report**.

For the dialog's other options, see [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

The filter bar at the top sets the timeframe, granularity, and scope for the cards; **Issue Cycle Time** takes the timeframe and granularity but not the scope filters. To count only pull requests linked to an issue, choose **Filters** → **Linked to an issue**; see [Set the scope first](/gk-insights/ai-adoption-first-dashboard#set-the-scope-first).

<figure>
  <img src="/wp-content/uploads/gki-throughput-quality-page-01-v5@2x.png" class="help-center-img img-bordered" alt="The Throughput & Quality report in GitKraken Insights with Timeframe, Granularity and Filters controls, a Cycle Time chart stacked by Coding, Pickup and Review beside a Cycle Time trend against the previous period with a Totals / Trends switch, and the Issue Cycle Time chart of Backlog and Active time with All trackers and All issue types pickers." />
  <figcaption>The top of the Throughput & Quality report: the two Cycle Time cards and Issue Cycle Time.</figcaption>
</figure>

From top to bottom, the report shows these cards:

| Card | What it shows |
| --- | --- |
| **Cycle Time** (trend) | Median PR [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) per bucket, stacked into Coding, Pickup, and Review. |
| **Cycle Time** (breakdown) | Cycle Time split by a dimension you choose from the card's **⋯** menu → **View**, with a **Totals / Trends** switch. |
| [**Issue Cycle Time**](/gk-insights/ai-adoption-flow-cycle-time#issue-cycle-time) | Median time from issue creation to resolution, split into Backlog and Active phases; click a point or the issue count to list the issues behind it. Org-scoped: the team and repository filters do not apply. |
| **First Response Time** | Median hours from PR open to its first review (a comment, approval, or change request), leaving out PRs not yet reviewed. Lower means faster review pickup. |
| **Avg Changes / Developer** | Average PRs opened and merged per active developer per bucket, with direct commits as a separate series while [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) is on in Settings → General (the default) and **Linked to an issue** is off. With **Linked to an issue** on, only linked PRs count. |
| **PR Volume** (breakdown) | PR volume split by a dimension you choose, with a **Totals / Trends** switch. |
| **Customer Bugs** | A **Totals / Trends** switch. **Totals** shows **Customer Bugs & Change Failure Rate**: the [Change Failure Rate](/gk-insights/ai-adoption-dora-change-failure-rate) trend with the customer bugs behind it. **Trends** shows customer bug counts over time, grouped by a dimension you pick on the card. |
| **PR Review Count** | Average reviews per PR per bucket, over non-draft PRs, leaving out PRs by excluded developers (most bot accounts are excluded automatically). Percentile bands show how the trend compares to the full window. |
| **Merged Without Review** | Share of PRs merged in the window without an approval or a request for changes (comments alone do not count as a review). Higher is worse. |

Click a point on a Cycle Time or PR volume chart to open the PRs behind it, or a point on the Issue Cycle Time chart to open the issues behind it. On **First Response Time**, click a point or the **PRs reviewed** count in the header to list the PRs opened in that period, on **Reviewed** and **Not reviewed** tabs, with each PR's first response and response time.

<figure>
  <img src="/wp-content/uploads/gki-first-response-drilldown-01-v2@2x.png" class="help-center-img img-bordered" alt="The All PRs First Response Time drill-down with a 3.2h median for Jun 1 - Jun 28, 2026, a note that first response time runs from when a PR is opened to its first review (a comment, approval, or change request), the Reviewed (189) and Not reviewed (6) tabs, a search box, and a table of Repo, PR, Author, Opened, First response and Response time with pagination" />
  <figcaption>The First Response Time drill-down, with reviewed and not-reviewed PRs on separate tabs.</figcaption>
</figure>

On **PR Review Count**, click a bar or pick a period under **View PRs by period** to list the PRs opened in that period. The list splits them into **Reviewed** and **Without review** tabs and shows each PR's reviews and reviewers. Click **N without review** in the header to open the PRs without a review for the whole window. On **Merged Without Review**, click the percentage, a bar, or a period under **View PRs by period** to list the PRs merged without an approval or change request.

<figure>
  <img src="/wp-content/uploads/gki-pr-review-count-drilldown-01-v2@2x.png" class="help-center-img img-bordered" alt="The Opened PRs drill-down for the Jun 8 – Jun 14, 2026 week of PR Review Count, with Reviewed (36) and Without review (2) tabs, a note that Review Count includes every review event, a search box, an All authors filter, Export CSV, and a table of Repo, PR, Reviews, Reviewers, Author and Opened" />
  <figcaption>The PR Review Count drill-down, with reviewed PRs and PRs without review on separate tabs.</figcaption>
</figure>

Every chart card has a **⋯** menu for exporting its data and adding annotations. On the Cycle Time, PR volume, First Response Time, PR Review Count, and Merged Without Review charts, you can also create [alerts](/gk-insights/ai-adoption-alerts) from the chart. See [Working with charts](/gk-insights/ai-adoption-metrics#working-with-charts).

---

## Where this family shows up

* **Throughput & Quality report** — the cards described above.
* **Team Lead Insights report** — flow KPI cards and the Cycle Time chart by phase, then the **Developer Activity** card with each developer's activity, AI tier, and tier trend, and the **Open PRs** card with open pull requests, oldest first; see [The Team Lead Insights report](/gk-insights/ai-adoption-for-team-leads#the-team-lead-insights-report). The **Linked to an issue** filter narrows the PR-based cards to linked PRs, except **Developer Activity**, which it leaves unchanged.
* **/insights/ai-impact** — the **Cycle Time by Dimension** chart, broken down by AI tier.
* **/insights/teams** — expanded team rows show the Cycle Time trend and phase breakdown on the System Metrics tab. The team table itself has no Cycle Time column.
* **Executive View report** — Cycle Time as a KPI card and the Cycle Time breakdown card, with its **Totals / Trends** switch and **⋯** → **View** picker. The picker includes AI dimensions: **By AI Tier**, **By Agent Adoption Score**, **By Agent Autonomy Score**, and **By AI Provider**, plus **By Day Opened**.
* **/insights/developers** — per-developer cycle time in the expanded developer detail.
* **PR drill-down tables** — selecting a Cycle Time or PR Volume chart point opens a table with per-PR **Effort**, **Coding**, **Pickup**, **Review**, **Unattributed**, **Cycles** (review cycles), and **Total** columns. A Cycle Time drill-down adds a scatterplot of each PR's cycle time, and a PR Volume drill-down adds a Lead time column. PRs a coding agent created carry an **Agent** badge; hover it to see which agent created the PR. Expand a GitHub or Bitbucket PR to change its **Category**, or set **Report** to **Included** or **Excluded** to keep it in or out of reports. From a Cycle Time card's PR count or a point on its trend, the list holds only the PRs Cycle Time counts: merged in the period, within [Cycle Time Max Days](/gk-insights/ai-adoption-settings#cycle-time-max-days), and not set to **Report** → **Excluded**. Select the history button beside **Report** to open **PR decision history**: who changed whether the PR counts in reports or in [Output Score](/gk-insights/ai-adoption-output-output-score#settings-that-affect-it), when, and their comment.

---

## Choose what Cycle Time measures

Two settings in **Settings → General** decide what the headline Cycle Time measures on every page:

* [**Cycle Time Start Signal**](/gk-insights/ai-adoption-settings#cycle-time-start-signal) sets when the clock starts. **In progress** is the earlier of the first commit and the linked issue moving to in progress, which gives a fuller picture of "time from commitment to ship" but needs a consistent in-progress workflow in your tracker. **First commit** starts at the PR's first commit, and **Created** at the PR's creation. While the setting is not set, Cycle Time starts at in progress.
* [**Cycle Time Unit of Work**](/gk-insights/ai-adoption-settings#cycle-time-unit-of-work) sets whether the headline Cycle Time times each pull request (the default) or each resolved issue across its linked PRs. Breakdowns, drill-downs, and scores always use pull requests.

If your team does not use an issue tracker, or your in-progress workflow is inconsistent, ask your admin to choose **First commit**.
