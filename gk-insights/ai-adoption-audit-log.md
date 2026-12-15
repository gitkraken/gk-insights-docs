---
title: Audit Log in GitKraken Insights
description: "See who changed settings, connections, your roster, dashboards, alerts, and surveys in GitKraken Insights, and when, in the Audit Log for Owners and Admins."
post_date: "2026-12-14 10:26:47"
post_excerpt: "See who changed settings, connections, your roster, dashboards, alerts, and surveys in GitKraken Insights, and when, in the Audit Log for Owners and Admins."
product: GitKraken Insights
feature: Audit Log
content_type: how-to
audience: admin
plan_required: GitKraken Insights
status: GA
last_verified: 2026-12
llms_include: true
tags: [audit log, change history, settings, connections, export]
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: See who changed what in your organization, and when
    card_icon: history
    nav_category: getting-started
    nav_label: Audit Log
    nav_order: 86
    page_type: content
    rank_math_description: "See who changed settings, connections, your roster, dashboards, alerts, and surveys in GitKraken Insights, and when, in the Audit Log for Owners and Admins."
---
<kbd>Last updated: December 2026</kbd>

The Audit Log in GitKraken Insights records who changed your organization's settings, connections, roster, dashboards, alerts, and surveys, and when. You can filter it by date, category, and author, and export the filtered log as a CSV file.

> **Who can see it:** The Audit Log is available to **Owners** and **Admins**. Other roles do not see it in the sidebar and cannot open it.

---

## Open the Audit Log

In the Insights sidebar, under **Data**, click **Audit Log**. The log opens on the last 30 days, newest change first, and dates and times are in UTC.

## Filter the log

The filters above the table narrow the log:

* **Date range.** Pick a start and end date, or a preset: **Last 7 days**, **Last 30 days**, or **Last 90 days**.
* **Category.** Choose **All categories**, **Settings**, **Connection**, **Content**, or **Override**. **Override** covers changes to individual pull requests and direct commits, such as keeping one in or out of reports.
* **Author.** Choose a member to see only their changes.

If nothing matches, the log shows **No audit events in this period**. Widen the date range or clear the filters.

## Read a change

The Audit Log table has 5 columns:

| Column | What it shows |
| --- | --- |
| **Time** | The date and time of the change, in UTC. |
| **Author** | The member who made the change. **System** marks an automatic change, and **Removed user** marks a member who has left the organization. |
| **Action** | What happened, such as **Added**, **Updated**, or **Deleted**, with the change's category below it. |
| **Resource** | What changed, such as a connection, a team, or an alert, with its type below it. |
| **Changes** | Each changed field with its old and new value. A credential shows only that it was set, updated, or removed, never its value. |

When a row has more changes than fit, click **Show more** to see them all.

## Export the log

Click **Export CSV** to download every event that matches your current filters as a CSV file. The button is unavailable while no events match.
