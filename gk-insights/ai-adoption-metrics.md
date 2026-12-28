---
title: AI Adoption Metrics in GitKraken Insights
description: "Browse the five GitKraken Insights metric families, then export chart data, add alerts and annotations, and set how charts group data over time."
post_date: "2026-09-01 20:10:02"
post_excerpt: "Browse the five GitKraken Insights metric families, then export chart data, add alerts and annotations, and set how charts group data over time."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: 21 metrics across five families
    card_icon: chart-dots-3
    nav_category: metrics
    nav_label: Metrics
    nav_order: 30
    page_type: index
    rank_math_description: "Browse the five GitKraken Insights metric families, then export chart data, add alerts and annotations, and set how charts group data over time."
---

<kbd>Last updated: December 2026</kbd>

GitKraken Insights tracks 21 metrics across five families. Each family measures a different dimension of your team's AI adoption and delivery health. Select a family below to see every metric it contains.

---

## Working with charts

Chart cards in GitKraken Insights have a **⋯** (chart options) menu in their header. The menu lists only the actions that chart supports:

* **View** — on breakdown charts, picks the dimension the chart is split by, such as Team or Department. The **Totals / Trends** switch beside the menu toggles the same chart between totals and a trend over time.
* **Create alert** — on charts that support alerts, opens the **Create alert** dialog with the chart's metric and the report's team and repository filters already filled in. When your organization limits Leads to their assigned teams, Leads do not see it. See [Alerts](/gk-insights/ai-adoption-alerts).
* **Show alerts** — on a chart with alerts, shows or hides each alert's threshold, drawn as a dashed line across the chart. Hiding them affects only your view.
* **Add annotation** — opens the dialog for creating an annotation: a marker for an event such as a tool rollout. Annotations belong to the whole organization and appear on every time-series chart. You can also hover a chart's date axis and click **+** to add one on that date. See [Annotations](/gk-insights/ai-adoption-annotations).
* **Export graph data** — downloads the chart's data as a CSV file, as the chart displays it. A header block at the top of the file names the chart, the date you exported it, the filters that were active, and, when the chart has units, its units, for example *bugs per developer*. Units that are a rate per period follow the chart's granularity. Values are rounded to two decimal places. When the chart compares against the previous period, a **Note** row explains that previous-period values are aligned to the current period column by column, so their column headings are current-period dates.

On a [report](/gk-insights/ai-adoption-reports#edit-a-report) you can edit, a card's menu also has:

* **Chart type** — first in the menu. Switches the card between the chart types it offers, such as **Trend line**, **Filled trend**, **Columns**, or **KPI**.
* **KPI** — on a card shown as a KPI that can show more than one figure, picks the figure.
* **Delete chart** — last in the menu, removes the card from the report. On a row of KPI cards it reads **Remove row**.

Charts that open a drill-down when you click them also work from the keyboard:

1. Press Tab to move to the chart.
2. Use the Left and Right Arrow keys to move between its points or bars, or press Home or End to jump to the first or last.
3. Press Enter or Space to open the drill-down.

Some charts do not open a drill-down while they are still loading new data after you change the timeframe or filters.

<figure>
  <img src="/wp-content/uploads/gki-chart-options-menu-01-v4@2x.png" class="help-center-img img-bordered" alt="The Cycle Time chart card in GitKraken Insights, comparing the current and previous period in hours, with its more-options menu open listing Create alert, Add annotation and Export graph data" />
  <figcaption>The ⋯ menu on a chart card, with Create alert, Add annotation, and Export graph data.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gki-chart-menu-create-alert-01-v2@2x.png" class="help-center-img img-bordered" alt="The Change Lead Time chart card, comparing the current and previous period in hours, with a dashed alert threshold line and warning marker, and its more-options menu open listing Create alert, a checked Show alerts, Add annotation and Export graph data" />
  <figcaption>An alert's dashed threshold line on Change Lead Time, with Show alerts checked in the ⋯ menu.</figcaption>
</figure>

### Choose a granularity

The **Granularity** control beside the timeframe sets how charts group their data over time: **Auto**, **Hourly**, **Daily**, **Weekly**, or **Monthly**. Auto picks a granularity that suits the selected timeframe and shows it in parentheses, for example **Auto (Weekly)**. If you pick a granularity the current timeframe cannot show readably, Insights adjusts the timeframe to keep the chart readable. When you click a chart point, the drill-down covers just that bucket. On the [CapEx / OpEx](/gk-insights/ai-adoption-impact-cost-capex-opex) page, it offers **Auto**, **Daily**, **Weekly**, and **Monthly**. There it sets only the chart in an expanded developer row, and the **Developer Breakdown** grid stays monthly. The control does not appear on the AI Impact or Repositories pages.

When the last bar or point covers a period that is still in progress, the chart draws it hatched (bars) or dashed (lines) and adds **Current period (in progress)** to the legend, because its numbers are not final yet.

<figure>
  <img src="/wp-content/uploads/gki-granularity-control-01-v4@2x.png" class="help-center-img img-bordered" alt="The filter bar of an Insights page with the Granularity menu open, listing Auto (Weekly), Hourly, Daily, Weekly and Monthly under a search box, beside the Timeframe and Filters controls and Export CSV, over the top of the Cycle Time charts" />
  <figcaption>The Granularity menu, open beside the timeframe.</figcaption>
</figure>
