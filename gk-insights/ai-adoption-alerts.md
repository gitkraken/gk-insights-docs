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
<kbd>Last updated: November 2026</kbd>

An alert in GitKraken Insights tells you when a metric crosses a threshold you set, such as change lead time over 2.5 days. Insights checks your alerts every hour and sends what fired to the alert's recipients as a daily email digest.

> **Who can see it:** The Alerts page is available to **Owners**, **Admins**, and **Leads**. Owners and admins see and edit every alert in the organization. Leads see and edit the alerts they created.

---

## Open Alerts

In the Insights sidebar, under **Data**, click **Alerts**. The page lists your alerts with each one's **Metric**, its **Threshold**, and an **Enabled** toggle. Under an alert's name, you see its description and the repositories or team it covers.

<figure>
  <img src="/wp-content/uploads/gki-alerts-page-01-v2@2x.png" class="help-center-img img-bordered" alt="The Alerts page in GitKraken Insights with a New alert button and a list of four alerts showing each alert's name, description and scope, its Metric, a Threshold pill, an Enabled toggle, and Edit and Delete buttons" />
  <figcaption>The Alerts page, with an alert's metric, threshold, and Enabled toggle on each row.</figcaption>
</figure>

## Create an alert

1. On the Alerts page, click **New alert**. You can also open **Create alert** from the **⋯** menu on a chart that supports alerts; the dialog then starts with that chart's metric and the page's team and repository filters.
2. In **Metric**, pick what to watch: **Cycle time**, **Change lead time**, **First response time**, **PRs per developer**, **Reviews per PR**, **Merged without review**, or **Abandoned PRs**.
3. Enter a **Title**, and optionally a **Description** that tells recipients what to do when the alert fires.
4. If the metric has more than one measure, pick it in **Metric dimension**, for example **Review** for the review phase of cycle time.
5. Under **Threshold**, choose a comparison and enter a value. The unit, such as days, hours, or PRs, follows the metric.
6. Optionally narrow the alert with **Repositories** and **Team**. With neither set, it covers all repositories and all teams.
7. In **Recipients**, add the members or teams who should get the digest. Picking a team adds its current members, not people who join it later.
8. Click **Create alert**.

## Manage alerts

* **Pause an alert.** Turn off its **Enabled** toggle. Turn it back on to resume.
* **Change an alert.** Click its edit (pencil) button, change the fields, and click **Save changes**.
* **Delete an alert.** Click its delete (trash) button and confirm.

## See alerts on charts

Charts that support alerts, such as Cycle Time, Change Lead Time, First Response Time, and Merged Without Review on the Board Metrics and Throughput & Quality pages, draw each alert's threshold as a dashed line. To hide those lines for yourself, open the chart's **⋯** menu and clear **Show alerts**. For more on the chart menu, see [Working with charts](/gk-insights/ai-adoption-metrics#working-with-charts).
