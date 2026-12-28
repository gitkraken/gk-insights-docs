---
title: "Work In Progress (WIP)"
description: "GitKraken Insights counts open, non-draft PRs from the selected window as WIP and shows how many are older than 3 days, so you can spot a review backlog."
post_date: "2026-09-01 22:19:44"
post_excerpt: "GitKraken Insights counts open, non-draft PRs from the selected window as WIP and shows how many are older than 3 days, so you can spot a review backlog."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for Work In Progress (WIP)"
    card_icon: clock
    nav_category: metrics
    nav_label: "WIP"
    nav_order: 34
    nav_parent: ai-adoption-flow-metrics
    page_type: content
    rank_math_description: "GitKraken Insights counts open, non-draft PRs from the selected window as WIP and shows how many are older than 3 days, so you can spot a review backlog."
---
<kbd>Last updated: December 2026</kbd>

## Work In Progress (WIP)

> _WIP counts the non-draft pull requests opened in the selected window that are still open, and GitKraken Insights flags those open longer than 3 days as stale._

**Family:** Flow & Cycle Time · **Cadence:** Current count for the selected window · **Where it appears:** Team Lead Insights report, and any report with the **WIP (KPI)** card

### At a glance

WIP is the simplest metric in the dashboard. It is the count of open PRs: how much of the work opened in the selected window is still in flight. Despite being simple, it is one of the most operationally useful. A high WIP, or many PRs older than 3 days, usually means a problem (reviewers overloaded, PRs stalled, big-bang releases incoming). A low WIP with no stale PRs usually means a healthy flow.

It is the metric every team lead should glance at every Monday morning.

### Formula

```
WIP   = count(non-draft PRs opened in the selected window that are still open)
Stale = WIP PRs open longer than 3 days
```

### How GitKraken Insights calculates it

A PR is in WIP if it was opened in the selected window, is still open, and is not a draft. PRs by excluded developers are left out (most bot accounts are excluded automatically). PRs opened before the window do not count, even if they are still open.

The **WIP** card shows the count, with how many of those PRs are older than 3 days underneath (or **No stale PRs**). It's a single current count, not a trend.

### Why it matters

WIP is the metric that links your team's review process to your team's flow:

* **High WIP relative to team size = review bottleneck.** Rule of thumb: WIP should be 1.5–2× the number of active developers. A team of 6 with 25 open PRs has too much in flight.
* **Many stale PRs = problem brewing.** Even if absolute WIP is moderate, a growing share of PRs older than 3 days is a leading indicator that something is broken.
* **WIP suddenly dropping is suspicious.** Usually it is a release week clearing the queue, but occasionally it is "we gave up on a chunk of work" — worth investigating either way.

### How to read it

For per-team WIP, rule-of-thumb thresholds:

| WIP per active developer | Read it as |
| --- | --- |
| **< 1.5×** | Lean — likely shipping fast |
| **1.5× – 2.5×** | Healthy — typical for engaged teams |
| **2.5× – 4×** | High — review queue likely backed up |
| **> 4×** | Stuck — major flow problem, action needed |

For org-level WIP, check the card at the same point each week and compare. Sudden spikes always tell a story, and a stale count that keeps climbing usually indicates review process drift.

### Where it appears

* **Team Lead Insights report** — the **WIP** KPI card shows how many PRs opened in the selected window are still open and how many of them are older than 3 days, and the **Open PRs** card further down lists the open PRs, oldest first. The report comes from the **Team Lead Insights** template under **Reports**; see [Create a report](/gk-insights/ai-adoption-reports#create-a-report). You can also add **WIP (KPI)** to a report you own with **Add metric**, under **Team Lead KPIs**.

<figure>
  <img src="/wp-content/uploads/gki-ai-adoption-wip-trend-01-v3@2x.png" class="help-center-img img-bordered" alt="The Team Lead Insights report in GitKraken Insights with Timeframe, Granularity and Filters controls and KPI cards for Throughput, Cycle Time, Review Speed, PR First Pass, WIP, CFR and AI Adoption, the WIP card showing 31 open pull requests, 18 of them older than 3 days." />
  <figcaption>The WIP card on the Team Lead Insights report, beside the other flow KPI cards.</figcaption>
</figure>

### Settings that affect it

None. WIP is a raw count.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) | High WIP often causes a long Pickup phase (reviewers overloaded). |
| [Throughput](/gk-insights/ai-adoption-output-throughput) | Outflow rate. WIP / Throughput ≈ average days a PR sits open. |
| [Review Cycles](/gk-insights/ai-adoption-flow-review-cycles) | Indirectly — PRs with many cycles contribute to higher WIP. |

### How to improve it

* **Run a weekly review-clearing ritual.** Spend 15 minutes on Monday. Walk through the oldest open PRs in your repo. Ship, deadline, or close each one.
* **Set a team WIP limit.** "No more than 12 open PRs at once." When you hit the limit, no one opens a new PR until one merges. Forces the team to clear the queue.
* **Reviewer rotation.** A team with one designated reviewer accumulates WIP fast. Rotate or spread the review load.
* **Close abandoned PRs.** Some PRs in WIP are dead — the author moved on, the work was descoped, the approach changed. Closing them clarifies the actual backlog.

### Limitations and gotchas

* **A current count, not an average.** WIP varies through the week (highest Thursday afternoon, lowest after weekend merges). One reading can mislead, so compare readings taken at the same point each week.
* **Only PRs opened in the window count.** A long-running PR opened before the selected window is left out. Widen the timeframe to include it.
* **Drafts are excluded.** A team that uses drafts heavily has WIP that under-counts the actual work in flight.
* **Bots are mostly excluded.** Most bot accounts are excluded automatically, so their PRs do not count toward WIP. A bot an admin includes in the roster counts like any other developer.
* **No size weighting.** WIP counts the same whether those 25 open PRs are all 0.1-effort dep bumps or all 0.9-effort migrations.

### FAQ

**Q: We use stacked PRs (PR2 depends on PR1). Does that inflate WIP?**
A: Yes — every open PR counts. If your team uses stacking heavily, your WIP rule-of-thumb threshold should be higher (closer to 3× active devs).

**Q: A specific old PR has been open for 6 months. Should I close it?**
A: Almost certainly yes. PRs older than \~30 days are vanishingly likely to merge. They distort WIP and waste reviewer mental bandwidth.

**Q: How do I see _which_ PRs are in WIP?**
A: The **Open PRs** card on the Team Lead Insights report lists the non-draft PRs opened in the selected window, oldest first, with each PR's age and review status. For PRs opened before the window, use your repo's PR list or the [Data Explorer](/gk-insights/ai-adoption-data-explorer).
