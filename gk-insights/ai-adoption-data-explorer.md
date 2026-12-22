---
title: Data Explorer in GitKraken Insights
description: "Data Explorer lists the records behind GitKraken Insights charts, from pull requests to AI events, and lets you correct how a pull request is classified."
post_date: "2026-11-30 21:41:20"
post_excerpt: "Data Explorer lists the records behind GitKraken Insights charts, from pull requests to AI events, and lets you correct how a pull request is classified."
product: GitKraken Insights
content_type: how-to
audience: all
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Browse the records behind your charts
    card_icon: table
    nav_category: getting-started
    nav_label: Data Explorer
    nav_order: 82
    page_type: content
    rank_math_description: "Data Explorer lists the records behind GitKraken Insights charts, from pull requests to AI events, and lets you correct how a pull request is classified."
---
<kbd>Last updated: December 2026</kbd>

Data Explorer lists the records behind GitKraken Insights charts: pull requests, direct commits, releases, incidents, issues, AI events, and repositories. Use it to check the rows behind a number, find a specific pull request, or correct how a pull request is classified.

> **Who can see it:** Data Explorer is available to **Owners**, **Admins**, and **Leads**.

---

## Open Data Explorer

In the Insights sidebar, under **Data**, click **Data Explorer**. The page fills in once you connect a data source; to connect one, see [Connect Your Data](/gk-insights/ai-adoption-connect-your-data).

Use **Timeframe** and **Teams** at the top to choose the period and the teams whose records you see. Then pick a tab: **Pull Requests**, **Direct Commits**, **Releases**, **Incidents**, **Issues**, **AI Events**, or **Repositories**. The selected tab shows how many rows match.

<figure>
  <img src="/wp-content/uploads/gki-data-explorer-01-v4@2x.png" class="help-center-img img-bordered" alt="The Data Explorer page on its Pull Requests tab, with Timeframe and Teams filters, tabs for the other record types, a Search across all columns box and a Columns button. Each column in the pull request table has a filter below its header." />
  <figcaption>Data Explorer on the Pull Requests tab.</figcaption>
</figure>

**From a drill-down.** When you open a drill-down to see the records behind a chart, click **Open in Data Explorer** in its header. Data Explorer opens on the matching tab, filtered to the drill-down's period, teams, search, and **Category** and **State** filters. Where Data Explorer supports it, it also filters to the segment you clicked. Other filters on the page, such as developer or AI tool, are not carried over. Data Explorer filters pull requests by the date they were opened, so its count can differ from the drill-down's. The button is not offered on every drill-down.

<figure>
  <img src="/wp-content/uploads/gki-drilldown-open-in-data-explorer-01-v3@2x.png" class="help-center-img img-bordered" alt="The header of the All PRs Volume drill-down, showing 195 opened and 155 merged for Jun 1 to Jun 28, 2026, with the Open in Data Explorer button beside the close button and the Search, State and Category filters below." />
  <figcaption>The Open in Data Explorer button in a drill-down's header.</figcaption>
</figure>

---

## Find the rows you need

* **Search.** Type in **Search across all columns…** to match text in any searchable column. Hover the **?** beside the box to see which columns the search covers on the current tab.
* **Filter a column.** Use the filter under a column's header. Depending on the column, it is a list (**All** by default), a text box, a number with a comparison, or a date.
* **Sort.** Click a column header to sort by it.
* **Show or hide columns.** Click **Columns** to choose which columns the table shows.

If nothing matches, the table says so; adjust the filters or the timeframe.

---

## Understand a column

Each column header has two icons:

* **?** explains what the column holds.
* The distribution icon opens a summary of the column for the current rows, such as the total rows, empty values, distinct values, and the mean and median or the earliest and latest date, with a chart of how the values are spread.

On the **Pull Requests** and **Direct Commits** tabs, an **AI** badge marks AI-assisted work; hover it to see why. To learn what makes a change AI-assisted, see [AI-Assisted Percentage](/gk-insights/ai-adoption-impact-cost-ai-assisted-percentage). Cost figures that include your organization's custom [AI cost rates](/gk-insights/ai-adoption-settings#ai-cost-rates) carry an **Adjusted** badge.

---

## Expand a row

Click the arrow at the start of a row to see every field the record has, including columns the table hides.

### Override a pull request's category or CapEx / OpEx

When the automatic classification of a pull request is wrong, correct it on the **Pull Requests** tab. To change its category:

1. Expand the pull request's row.
2. Under **Override category**, pick the right category, or **Auto** to go back to the automatic one.

The category change saves right away.

To change its CapEx / OpEx classification:

1. Expand the pull request's row.
2. Under **Override CapEx / OpEx**, pick **CapEx**, **OpEx**, or **Mixed**, or **Auto** to go back to the automatic one.
3. In the **Change CapEx / OpEx classification** dialog, enter a **Reason**.
4. Click **Save**.

An override applies wherever Insights uses the classification, such as the [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex). Overrides work on GitHub and Bitbucket pull requests; for other providers the controls are turned off, and hovering one shows that overrides are not supported. Direct commits keep their automatic classification.

---

## Related reading

* [For Admins](/gk-insights/ai-adoption-for-admins) — checking that data is flowing and what to do when a number looks wrong
* [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex)
* [Work categories](/gk-insights/ai-adoption-settings#work-categories)
