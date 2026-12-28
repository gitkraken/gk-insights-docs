---
title: DORA & Quality Metrics in GitKraken Insights
description: "GitKraken Insights tracks the four DORA metrics from your releases and customer bugs, and shows Deployment Frequency, Lead Time, and CFR on Board Metrics."
post_date: "2026-06-10 11:41:46"
post_excerpt: "GitKraken Insights tracks the four DORA metrics from your releases and customer bugs, and shows Deployment Frequency, Lead Time, and CFR on Board Metrics."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, GitLab, GitLab Self-Managed, Bitbucket, Azure DevOps, Azure DevOps Server, Jira Cloud]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: Deploy Frequency, Lead Time, CFR, and MTTR
    card_icon: shield-check
    nav_category: metrics
    nav_label: DORA & Quality
    nav_order: 40
    nav_parent: ai-adoption-metrics
    page_type: index
    rank_math_description: "GitKraken Insights tracks the four DORA metrics from your releases and customer bugs, and shows Deployment Frequency, Lead Time, and CFR on Board Metrics."
---
<kbd>Last updated: December 2026</kbd>

The DORA & Quality family in GitKraken Insights measures delivery speed and stability with the four industry-standard DORA metrics (Deployment Frequency, Lead Time for Changes, Change Failure Rate, and Mean Time to Recovery), plus the customer-bug volume that powers CFR and MTTR.

---

DORA emerged from the DevOps Research & Assessment program at Google and is the common language for engineering delivery health at the leadership level. When you present to a CTO, a board, or an external stakeholder, these are the metrics they already know.

---

## The four DORA metrics

| Metric | Bucket | What it captures |
| --- | --- | --- |
| [**Deployment Frequency**](/gk-insights/ai-adoption-dora-deployment-frequency) | Velocity | How often you ship to production. |
| [**Lead Time for Changes**](/gk-insights/ai-adoption-dora-lead-time) | Velocity | How long it takes from when work on a change starts to that change reaching production. |
| [**Change Failure Rate (CFR)**](/gk-insights/ai-adoption-dora-change-failure-rate) | Stability | What percent of releases produce a customer-reported bug. |
| [**Mean Time to Recovery (MTTR)**](/gk-insights/ai-adoption-dora-mttr) | Stability | How long it takes to recover from a production incident. MTTR is not on the standard Insights pages, but you can add it to a report you own. |

DORA splits these into two velocity metrics and two stability metrics. A high-performing team scores well on **both** sides — fast and reliable. A team that is fast but unreliable, or reliable but slow, has unfinished work to do.

---

## How DORA in this dashboard differs from the original framing

GitKraken Insights adapts the original DORA definitions in these ways:

* **Deployment Frequency** counts release events per window, using each repo's configured [release signal](/gk-insights/ai-adoption-dora-deployment-frequency#release-signals-by-provider). You need release detection configured for each repo — without it, the metric shows an empty state.
* **Lead Time** measures from _work start_ to _delivering release_. The [Cycle Time Start Signal](/gk-insights/ai-adoption-settings#cycle-time-start-signal) setting decides when work starts, for Lead Time and Cycle Time alike. While it is not set, Lead Time starts at the first commit, not at issue creation. An admin can choose **In progress** to start the clock when the linked issue moves to in progress, if that comes before the first commit.
* **CFR** is the rate of _releases that produced a customer-reported bug_, not the rate of all bugs. The signal is the customer bugs from your connected issue tracker — Jira, Linear, YouTrack, Azure Boards, or [ClickUp](/gk-insights/ai-adoption-connect-clickup) — identified by that connection's defect detection. Internal bugs caught in QA do not count, so CFR reflects only bugs that shipped and reached customers.
* **MTTR** measures median hours from a customer bug being opened to resolved. It uses the same customer bugs from your connected issue tracker as CFR. MTTR is not on the standard Insights pages; to see it, add **Mean Time to Recover** to a report you own with **Add metric**. See [Edit a report](/gk-insights/ai-adoption-reports#edit-a-report).

---

## Read this family

The classic DORA reading pattern:

1. **Start with the velocity pair.** Are you shipping often enough? Is Lead Time stable or drifting?
2. **Then the stability pair.** Is CFR creeping? Are recovery times stable?
3. **The interesting question is usually how they trade off.** A team where Deployment Frequency just doubled but CFR also doubled has not actually improved delivery. A team where Deployment Frequency doubled while CFR stayed flat has — that's the real win.

For AI adoption analysis, DORA is the metric set most likely to show "AI is paying off" at a board-level credible scale. Healthy AI rollouts trend Deployment Frequency ↑, Lead Time ↓, CFR flat or ↓, MTTR flat or ↓.

If Deployment Frequency rises while CFR also rises, AI is enabling faster but worse shipping — a known anti-pattern that needs investigation.

---

## Where this family shows up

* **Board Metrics report** — Deployment Frequency, Change Lead Time, and CFR in one leadership view. See [Board Metrics report](#board-metrics-report).
* **Throughput & Quality report** — the **Customer Bugs** card, with Customer Bugs & Change Failure Rate under **Totals** and the Customer Bugs breakdown under **Trends**.
* **/insights/ai-impact** — Customer Bugs by AI Tier.
* **Executive View report** — the **Deploy Freq** KPI card, the **Deploy Frequency** chart, and the customer bugs chart (**Customer Bugs by Team** by default).
* **A report you own** — add these metrics, or **Mean Time to Recover**, with **Add metric**. See [Edit a report](/gk-insights/ai-adoption-reports#edit-a-report).

---

## Board Metrics report

The **Board Metrics** report collects engineering health indicators for leadership reporting in one place. Open the **Board Metrics** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Board Metrics** report, create one from the template:

1. On the **All reports** page, click the arrow beside **Create new report**.
2. Under **From template**, click **Create** beside **Board Metrics**.
3. Click **Create report**.

For the dialog's other options, see [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

Set **Timeframe**, **Granularity**, and **Filters** (including **Team**) at the top. **Filters** → **Linked to an issue** counts only pull requests linked to an issue and leaves direct commits out; see [Set the scope first](/gk-insights/ai-adoption-first-dashboard#set-the-scope-first).

The KPI tiles across the top show **Cycle Time**, **Change Lead Time**, **Deployment Frequency**, **CFR** (with "N failed / M releases"), **Agent Adoption**, and **PRs / Dev / Week**, each against the previous period. Several tiles open the data behind them: select the **Deployment Frequency** value to list every release in the period, the **CFR** value to list the failed releases, or the **Agent Adoption** subtitle to list the developers actively using AI.

The charts below show:

* **Cycle Time** (**PR Cycle Time** when [Cycle Time Unit of Work](/gk-insights/ai-adoption-settings#cycle-time-unit-of-work) is set to **Issue**) — the median of each PR's own cycle time, from work start to merge. The header shows the median and the PR count; select the PR count, or a point on the chart, to open the PRs behind it. A previous-period point opens that period's PRs.
* **Change Lead Time** — the median time from a change's work start to the release that delivered it. Select a point to see the changes behind it, with each change's merge and release dates and lead time. When Cycle Time Unit of Work is set to **Issue**, a point opens the releases behind it instead.
* **Deployment Frequency** — production releases in each period of the selected granularity, against the previous period. Select a bar to list the releases in that period, or a **Previous Period** bar to list the releases of the matching earlier period.
* **Customer Bugs & Change Failure Rate** — the change failure rate with failed and total releases, then Customer Bugs by Priority (Highest, High, Medium, Low, and Other). When your organization has more than one defect definition, a definition picker (**All definitions** by default) narrows the card to one; the CFR tile always counts them all. Select the rate to see the failed releases and the customer bugs behind each, or a priority count to see those bugs.
* **Avg Changes / Developer** — average merged PRs plus direct commits per active developer per week, compared against the previous period. With [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) off in Settings → General (it is on by default), it counts merged PRs only. The **PRs / Dev / Week** tile follows the same setting. With **Linked to an issue** on, the chart counts only merged PRs linked to an issue. Select the counts in the header, or a bar, to open the changes behind it.
* **Agent Adoption** — how many developers fall in each AI tier. Select a tier to open a list of that tier's developers, such as **Power User developers**, which links on to By Developer.

MTTR is not on the Board Metrics report. To see it beside these charts, add **Mean Time to Recover** to a report you own with **Add metric**.

<figure>
  <img src="/wp-content/uploads/gki-board-metrics-page-01-v6@2x.png" class="help-center-img img-bordered" alt="The Board Metrics report in GitKraken Insights with Timeframe, Granularity and Filters controls, KPI tiles for Cycle Time, Change Lead Time, Deployment Frequency, CFR, Agent Adoption and PRs / Dev / Week, then the Cycle Time, Change Lead Time (with a dashed alert line) and Deployment Frequency charts, and a row with Customer Bugs & Change Failure Rate, Avg Changes / Developer and Agent Adoption (5 Power User, 5 Regular)." />
  <figcaption>The Board Metrics report — KPI tiles, then the Cycle Time, Change Lead Time, Deployment Frequency, Customer Bugs & Change Failure Rate, Avg Changes / Developer, and Agent Adoption charts.</figcaption>
</figure>

---

## Required integrations

* **CFR & MTTR** require defect detection on a connected issue tracker (Jira, Linear, YouTrack, Azure Boards, or [ClickUp](/gk-insights/ai-adoption-connect-clickup)): select **Enable defect detection** on the connection and choose how to **Match by**. Without it, both metrics show an empty state. See [Configure Change Failure Rate (CFR)](/gk-insights/ai-adoption-connect-jira-bamboohr#configure-change-failure-rate-cfr).
* **Lead Time and Deployment Frequency** require tracked releases for each repo. Without them, both metrics show an empty state. Releases come from either source:
  * release detection, a release signal set per repo in **Settings → Releases** (see [Release signals by provider](/gk-insights/ai-adoption-dora-deployment-frequency#release-signals-by-provider))
  * releases you push with the [Manual Releases API](/gk-insights/ai-adoption-manual-releases-api)
