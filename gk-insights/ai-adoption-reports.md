---
title: Reports in GitKraken Insights
description: "Build reports in GitKraken Insights from a blank page or a template, arrange metric cards on them, and share each report with teams and members."
post_date: "2026-12-28 12:00:00"
post_excerpt: "Build reports in GitKraken Insights from a blank page or a template, arrange metric cards on them, and share each report with teams and members."
product: GitKraken Insights
feature: Reports
content_type: how-to
audience: all
plan_required: GitKraken Insights
status: GA
last_verified: 2026-12
llms_include: true
tags: [reports, report templates, metric cards, sharing, executive view, board metrics]
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Build and share reports from Insights metrics
    card_icon: report-analytics
    nav_category: getting-started
    nav_label: Reports
    nav_order: 78
    page_type: content
    rank_math_description: "Build reports in GitKraken Insights from a blank page or a template, arrange metric cards on them, and share each report with teams and members."
---
<kbd>Last updated: December 2026</kbd>

A report in GitKraken Insights puts the metrics you follow on one page. You start from a blank report or a template, add and arrange metric cards, and share the report with the people who need it.

> **Who can see it:** Reports are available to Owners, Admins, and Leads. What you can do with a report depends on your permission on it: you own the reports you create, and the people you share a report with can view it. Owners and Admins can also view every report in the organization.

---

## Open Reports

In the Insights sidebar, the **Reports** section lists the 5 newest reports you can open. Click one to open it, or click **View all** to open the **All reports** page.

The All reports page lists every report you can open, with its **Report name**, **Description**, **Last updated**, and your **Permission**: **Owner** on a report you created, **Can view** on the others, such as a report someone shared with you. Use **Search reports** to find one. The icons on each row are the actions your permission allows: an owner gets **Edit**, **Duplicate**, **Manage access**, and **Delete**, and a viewer gets **Duplicate**.

<figure>
  <img src="/wp-content/uploads/gki-reports-list-01-v2@2x.png" class="help-center-img img-bordered" alt="The All reports page in GitKraken Insights with Create new report, Search reports and a list of six reports showing each one's name, description, last update, Permission (Owner or Can view) and action icons, including Executive View, Board Metrics, Team Lead Insights and Throughput & Quality." />
  <figcaption>The All reports page, with your permission on each report.</figcaption>
</figure>

Your organization may already have reports named after the four templates, Executive View, Board Metrics, Team Lead Insights, and Throughput & Quality. They open read-only (**Can view**) for everyone except your organization's Owner, who owns them. To change one, click **Duplicate** in its row and edit your copy.

## Create a report

1. On the All reports page, click **Create new report** to start a blank report. To start from a template instead, click the arrow beside **Create new report**, then click **Create** beside the template you want under **From template**.
2. In the **Create report** dialog, enter a **Title** and, optionally, a **Description**. A report from a template starts with the template's name as its title.
3. For a template, **Metrics** lists the template's metrics. Remove any you do not need.
4. Optionally, choose people in **Share with teams and members**. See [Share a report](#share-a-report).
5. Click **Create report**. The new report opens.

The **+** beside **Reports** in the sidebar opens the same blank and template options.

Hover a template's info icon to see what it covers:

| Template | What it covers |
| --- | --- |
| **Executive View** | Engineering health at a glance for leadership. |
| **Board Metrics** | Engineering health indicators for leadership reporting. |
| **Team Lead Insights** | Flow metrics, team health, and the review queue. |
| **Throughput & Quality** | PR velocity, cycle time, review speed, and change failure rate. |

<figure>
  <img src="/wp-content/uploads/gki-report-create-01-v2@2x.png" class="help-center-img img-bordered" alt="The Create report dialog with Title set to Executive View, an empty Description, Metrics listing the template's seven metrics as removable chips (Executive KPIs, Cycle Time by dimension, PR Volume by dimension, Deployment Frequency by dimension, Customer Bugs Trend, AI-Assisted Code, Team Ranking), Share with teams and members, and Cancel and Create report buttons." />
  <figcaption>The Create report dialog for the Executive View template.</figcaption>
</figure>

## Edit a report

On a report you own, **Manage access** and **Add metric** appear beside the title. Your changes are saved to the report as you make them. On a report you can only view, you can read the cards and change the filters, but not add, move, or remove cards.

* **Add a card.** Click **Add metric**, find a metric by group or with **Search metrics...**, and select it. **Add all** adds the group's metrics that are not on the report yet, up to the limit. A report can hold 15 metrics at most. The picker counts them, such as **6/15 metrics added**.
* **Arrange cards.** Drag a card by the handle in its top-right corner to move it, and drag its bottom-right corner to resize it. A card shown as a KPI keeps a fixed size.
* **Change a card.** Open the card's **⋯** menu:
  * **Chart type** switches between the types the card offers, such as **Trend line**, **Filled trend**, **Columns**, and **KPI**.
  * **KPI** picks the figure a KPI card shows, when it has more than one.
  * The chart actions the card supports, such as **Add annotation** and **Export graph data**. See [Working with charts](/gk-insights/ai-adoption-metrics#working-with-charts).
  * **Delete chart** removes the card. A row of KPI cards shows **Remove row** instead.

The filters above the cards, such as the timeframe, granularity, and teams, apply to the cards in the report. A few cards use only some of them, such as Issue Cycle Time, which only the timeframe narrows. Most of those cards say so in their info.

<figure>
  <img src="/wp-content/uploads/gki-report-view-01-v2@2x.png" class="help-center-img img-bordered" alt="The Weekly delivery review report in GitKraken Insights with Manage access and Add metric beside its title, the filter bar, and Deployment Frequency, Avg Changes / Developer, Cycle Time and First Response Time cards. The Deployment Frequency card's more-options menu is open on Chart type: Columns, with Trend line, Columns and KPI in the submenu, above Add annotation, Export graph data and Delete chart." />
  <figcaption>A report you own, with a card's menu open on Chart type.</figcaption>
</figure>

Only the owner can rename or delete a report. To rename a report:

1. On the All reports page, click **Edit** on the report's row.
2. Change the title and description, then click **Save report**.

To delete a report:

1. On the All reports page, click **Delete** on the report's row.
2. Type the report's name, then click **Delete report**. Deleting a report cannot be undone.

To make your own copy of any report you can open:

1. On the All reports page, click **Duplicate** on the report's row.
2. Adjust the title and description, then click **Make copy**.

## What a card needs to show data

A card shows data once Insights has its source. Most cards read your pull requests, commits, and reviews from a [connected Git provider](/gk-insights/ai-adoption-connect-your-data). Others also need:

* **Releases** for cards such as Change Lead Time and Deployment Frequency. See [release signals](/gk-insights/ai-adoption-dora-deployment-frequency#release-signals-by-provider).
* **An issue tracker with defect detection** for Customer Bugs and Mean Time to Recover. See [Change Failure Rate](/gk-insights/ai-adoption-dora-change-failure-rate).
* **Both releases and defect detection** for Change Failure Rate, Bug Escape Rate, and Release Defect Rate.
* **A connected issue tracker** for Issue Cycle Time and Planned vs Unplanned Work.
* **Connected AI tools** for AI cards such as Agent Adoption, AI-Assisted Code, and Unique AI Users. See [Connect AI tools](/gk-insights/ai-adoption-connect-ai-tools).
* **Cursor** for Tab Acceptance Rate and Suggestions.
* **An AI tool that reports when developers approve or reject its proposed changes and commands** for Prompt Acceptance Rate.
* **An AI tool that reports skills** for the Skills cards. See [AI Sessions](/gk-insights/ai-adoption-ai-sessions).
* **Work categories** for the CapEx / OpEx breakdown, which classifies work from its category. See [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex).

## Skills cards

When a report holds a Skills card and you filter it by repository or org, the skills figures count only sessions run inside a Git repository. A note above the cards says so. A workspace filter has the same effect, through its repositories.

With a **Skills — Usage Summary** or **Skills — Top Skills & Mix** card on the report, a second message gives the skill runs and token value that could not be linked to a connected repository, when there are any. When a connected tool records which repository a run happened in, the message also names those tools.

## Share a report

1. Open the report and click **Manage access**, or click **Manage access** on its row on the All reports page.
2. Choose teams and members. Only Owners, Admins, and Leads are offered as members. Choosing a team shares the report with its current Owners, Admins, and Leads, not with people who join the team later.
3. Click **Save access**.

Everyone you share a report with gets **Can view**. If a team you choose has no Owners, Admins, or Leads, Insights tells you it has no members who can access reports.

## If your view is limited to your teams

When an owner or admin [limits Leads to their assigned teams](/gk-insights/ai-adoption-settings#limit-leads-to-their-assigned-teams), Leads can still open Reports, and the cards show data for their assigned teams. On a report someone else created, a note under the title reads "This shared report shows data for your assigned teams only."
