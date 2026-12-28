---
title: Alerts in GitKraken Insights
description: Set metric alerts in GitKraken Insights, so you and your team get a daily email digest when a metric such as cycle time crosses a threshold.
post_date: "2026-11-30 21:41:20"
post_excerpt: "Set metric alerts in GitKraken Insights, so you and your team get a daily email digest when a metric such as cycle time crosses a threshold."
product: GitKraken Insights
content_type: how-to
audience: all
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Get notified when a metric crosses a threshold
    card_icon: bell
    nav_category: getting-started
    nav_label: Alerts
    nav_order: 85
    page_type: content
    rank_math_description: "Set metric alerts in GitKraken Insights, so you and your team get a daily email digest when a metric such as cycle time crosses a threshold."
---
<kbd>Last updated: December 2026</kbd>

An alert in GitKraken Insights tells you when a metric crosses a threshold you set, such as change lead time over 2.5 days. Insights checks your alerts every hour and sends what fired to the alert's recipients as a daily email digest.

> **Who can see it:** The Alerts page is available to **Owners**, **Admins**, and **Leads**. Owners and admins see and edit every alert in the organization. Leads see and edit the alerts they created. When an owner or admin [limits Leads to their assigned teams](/gk-insights/ai-adoption-settings#limit-leads-to-their-assigned-teams), the Alerts page is not available to Leads, and they cannot create or edit alerts. Alerts a Lead created are not checked, and send no emails, while Leads are limited to their teams.

---

## Open Alerts

In the Insights sidebar, under **Data**, click **Alerts**. The page lists your alerts with each one's **Metric**, its **Threshold**, and an **Enabled** toggle. Under an alert's name, you see its description and what it covers, such as its team and repositories. For a Claude Code alert, this line shows the scope and whom the threshold applies to, such as **Any one developer** or **3 developers**.

<figure>
  <img src="/wp-content/uploads/gki-alerts-page-01-v2@2x.png" class="help-center-img img-bordered" alt="The Alerts page in GitKraken Insights with a New alert button and a list of four alerts showing each alert's name, description and scope, its Metric, a Threshold pill, an Enabled toggle, and Edit and Delete buttons" />
  <figcaption>The Alerts page, with an alert's metric, threshold, and Enabled toggle on each row.</figcaption>
</figure>

## Create an alert

1. On the Alerts page, click **New alert**. You can also open **Create alert** from the **⋯** menu on a report chart that supports alerts; the dialog then starts with that chart's metric and the report's team and repository filters.
2. In **Metric**, pick what to watch: **Cycle time**, **Change lead time**, **First response time**, **PRs per developer**, **Reviews per PR**, **Merged without review**, **Abandoned PRs**, **Claude Code spend**, or **Claude Code rate limits**.
3. Enter a **Title**, and optionally a **Description** that tells recipients what to do when the alert fires.
4. If the metric has more than one measure, pick it in **Metric dimension**, for example **Review** for the review phase of cycle time.
5. Optionally narrow the alert with **Repositories** and **Team**. With neither set, it covers all repositories and all teams. The Claude Code metrics have no **Repositories** field, and they use **Scope** in place of **Team**:
   * In **Scope**, pick **Organization**, **Team**, or **Developers**. For **Team**, pick the team. For **Developers**, choose them under **Developers**. Only developers set to **Included** in [Developer visibility](/gk-insights/ai-adoption-settings#developer-visibility) are offered.
   * In **Apply threshold to**, pick the scope's combined total (**Combined spend** or **Combined episodes**), or any one team or developer in it, such as **Any one developer**.
6. Under **Threshold**, choose a comparison and enter a value. The unit, such as days, hours, PRs, or USD, follows the metric. To see what the value is compared against, hover the info icon beside **Threshold**.
7. In **Recipients**, add the members or teams who should get the digest. Picking a team adds its current members, not people who join it later.
8. Click **Create alert**.

The Claude Code metrics watch your developers' Claude Code use:

* **Claude Code spend** compares your Claude Code spend so far this calendar month, in USD, with the threshold. It emails once a month: when spend first passes the threshold, or at the first check if spend has already passed it. When the threshold applies to any one team or developer, it emails once a month for each team or developer whose spend passes the threshold.
* **Claude Code rate limits** counts Claude Code rate-limit episodes each day. When the threshold applies to any one team or developer, it emails when one team's or developer's episodes pass the threshold, naming each with its highest count.

When the threshold applies to any one developer, excluded developers are not counted. Only developers marked Included are named. The note under **Threshold** describes when the alert emails for the choice you made.

Both offer only the **Greater than** and **Greater than or equal to** comparisons. You create them with **New alert**, not from a chart.

## Manage alerts

* **Pause an alert.** Turn off its **Enabled** toggle. Turn it back on to resume.
* **Change an alert.** Click its edit (pencil) button, change the fields, and click **Save changes**.
* **Delete an alert.** Click its delete (trash) button and confirm.

## See alerts on charts

On a [report](/gk-insights/ai-adoption-reports), charts that support alerts, such as Cycle Time, Change Lead Time, First Response Time, and Merged Without Review, draw an alert's threshold as a dashed line; alerts a chart cannot draw are listed from a marker in its top-left corner. To hide those lines, open the chart's **⋯** menu and clear **Show alerts**. This hides that metric's alert lines on every chart, in this browser only. For more on the chart menu, see [Working with charts](/gk-insights/ai-adoption-metrics#working-with-charts).

When your organization limits Leads to their assigned teams, a Lead still sees the alert lines and can use **Show alerts**. The chart's **⋯** menu has no **Create alert** for them, and an alert's details on the chart have no **Manage alerts** link or edit option.
