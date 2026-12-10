---
title: Annotations in GitKraken Insights
description: Mark events such as a tool rollout or a release on GitKraken Insights charts with annotations, sort them into types, and filter charts by type.
post_date: "2026-11-30 21:41:20"
post_excerpt: "Mark events such as a tool rollout or a release on GitKraken Insights charts with annotations, sort them into types, and filter charts by type."
product: GitKraken Insights
content_type: how-to
audience: all
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Mark events on your charts
    card_icon: message-2
    nav_category: getting-started
    nav_label: Annotations
    nav_order: 84
    page_type: content
    rank_math_description: "Mark events such as a tool rollout or a release on GitKraken Insights charts with annotations, sort them into types, and filter charts by type."
---
<kbd>Last updated: November 2026</kbd>

An annotation marks an event on your GitKraken Insights charts, such as a tool rollout, a release, or a planning week, so you can see what changed around it. Annotations belong to the whole organization and appear on every time-series chart in Insights.

> **Who can see it:** The Annotations page is available to **Owners**, **Admins**, and **Leads**.

---

## Open Annotations

In the Insights sidebar, under **Data**, click **Annotations**. The page lists every annotation with its **Title**, **Type**, **Description**, **Date**, **Created by**, **Last updated**, and **Visibility**. Use **Search** to find one.

<figure>
  <img src="/wp-content/uploads/gki-annotations-page-01-v2@2x.png" class="help-center-img img-bordered" alt="The Insights annotations page with a Search box and the Manage Types and Create annotation buttons above the list of annotations, showing each one's Title, Type, Description, Date (a single day or a date range), Created by, Last updated and Visibility, newest first." />
  <figcaption>The Annotations page, with Manage Types and Create annotation above the list.</figcaption>
</figure>

## Create an annotation

You can start an annotation in three places:

* On the Annotations page, click **Create annotation**.
* On a chart, open the **⋯** menu and select **Add annotation**.
* On a chart, hover the date axis and click the **+** that appears. The dialog starts with that date.

In the **Create annotation** dialog:

1. Enter a **Title**.
2. Optionally add a **Description** and pick a **Type**. You can create a type from the **Type** list.
3. Set the **Start date**. For an event that lasts more than a day, also set the **End date (Optional)**.
4. Click **Create annotation**.

## Sort annotations into types

Types group annotations, such as releases or tool rollouts, and give each group a color on the charts. To add or change types, click **Manage Types** on the Annotations page. Click **Create annotation type**, enter a name, and pick a **Color**.

Once your organization has types, the **Filters** menu on chart pages lists **Annotation Type**. Pick a type to show only those annotations on the charts.

## Read annotations on charts

A one-day annotation draws as a vertical line with its title, and an annotation with an end date draws as a shaded range. Where several annotations fall on the same date, the label shows how many there are, for example **2 Annotations**. Click the label to see each annotation, with buttons to edit or delete it. Click **Add** there to create another annotation.

## Edit or delete an annotation

Open an annotation's menu on the Annotations page, or click its label on a chart:

* **Edit** is available to the person who created the annotation.
* **Delete** is available to its creator and to owners and admins.
