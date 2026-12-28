---
title: "First-Pass Rate in GitKraken Insights"
description: "On the PR First Pass card in GitKraken Insights, track the share of PRs merged with no request for changes, and read it beside CFR to catch rubber-stamping."
post_date: "2026-09-01 22:19:44"
post_excerpt: "On the PR First Pass card in GitKraken Insights, track the share of PRs merged with no request for changes, and read it beside CFR to catch rubber-stamping."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for First-Pass Rate"
    card_icon: clock
    nav_category: metrics
    nav_label: "First-Pass Rate"
    nav_order: 33
    nav_parent: ai-adoption-flow-metrics
    page_type: content
    rank_math_description: "On the PR First Pass card in GitKraken Insights, track the share of PRs merged with no request for changes, and read it beside CFR to catch rubber-stamping."
---
<kbd>Last updated: December 2026</kbd>

## First-Pass Rate

> _First-Pass Rate is the percent of PRs merged with zero "changes requested" reviews, the inverse view of Review Cycles._

**Family:** Flow & Cycle Time · **Cadence:** Per window, percent across all merged PRs · **Where it appears:** Team Lead Insights report, and any report with the **PR First Pass (KPI)** card

### At a glance

First-Pass Rate is the inverse of [Review Cycles](/gk-insights/ai-adoption-flow-review-cycles), expressed as the percentage of PRs that get merged without a single round of "please fix X." It is the cleanest signal in the dashboard for "is our code quality at submission high?" A high rate means developers are submitting work that is ready to ship. A low rate means either submissions are sloppy or reviews are nitpicky — the next step is to drill into Review Cycles to find out which.

### Formula

```
First-Pass Rate = count(merged PRs with 0 review cycles) / count(merged PRs in window) × 100%
```

### How GitKraken Insights calculates it

Insights counts merged PRs in the window. For each, it checks whether the PR had zero review cycles (no **Changes requested** reviews before merge). The count of zero-cycle PRs is divided by the total and expressed as a percentage.

Drafts and PRs by excluded developers are left out (most bot accounts are excluded automatically). Direct commits are excluded because they do not go through formal review.

### Why it matters

First-Pass Rate is one of the few metrics where the _direction_ is interpretable on its own without context. A higher rate is almost always better, with one exception: rubber-stamping (see Limitations and gotchas).

It is especially valuable as a leading indicator for AI adoption ROI. When teams successfully integrate AI into their workflow, First-Pass Rate climbs — AI helps catch the small issues that would have triggered a review cycle (missing tests, naming inconsistencies, edge cases). Watching First-Pass Rate trend up alongside Adoption Score is one of the cleanest "AI is paying off" stories you can tell.

### How to read it

| Rate | Read it as |
| --- | --- |
| **Above 80%** | Strong — most PRs ship clean. Code quality and review fit are aligned. |
| **60 – 80%** | Healthy — typical for high-functioning engineering teams. |
| **Below 60%** | Needs attention — many PRs need a revision round, and review may be doing design or spec work. Investigate PR size and spec clarity. |

The **PR First Pass** card on the Team Lead Insights report uses the same bands: the value is green above 80%, amber from 60% to 80%, and red below 60%.

**One nuance:** rates above \~85% can also signal _rubber-stamping_. If a team's First-Pass Rate is 95% _and_ CFR is rising, your reviewers may not be looking hard enough. Read First-Pass Rate alongside [CFR](/gk-insights/ai-adoption-dora-change-failure-rate).

### Where it appears

* **Team Lead Insights report** — the **PR First Pass** KPI card. The report comes from the **Team Lead Insights** template under **Reports**; see [Create a report](/gk-insights/ai-adoption-reports#create-a-report). You can also add **PR First Pass (KPI)** to a report you own with **Add metric**, under **Team Lead KPIs**.

### Settings that affect it

None. First-Pass Rate is a measurement.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Review Cycles](/gk-insights/ai-adoption-flow-review-cycles) | First-Pass Rate is "the % at 0 cycles" — same data, different framing. |
| [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) | High First-Pass Rate tightens the Review phase. |
| [CFR](/gk-insights/ai-adoption-dora-change-failure-rate) | Always read together. High First-Pass + high CFR = rubber-stamping. |

### How to improve it

* **Shrink PR scope.** Smaller PRs ship clean more often. This is the same root-cause fix as for Review Cycles.
* **Strengthen the pre-review checklist.** A simple PR template with "tests added? docs updated? changelog?" catches the trivial revisions before they reach a reviewer.
* **Adopt AI-assisted self-review.** Have AI review your own PR before requesting human review. It catches the small stuff (typos, naming, missing tests) reliably.
* **Calibrate reviewers as a team.** If half your team has 80% First-Pass Rate and half has 40%, the variance is the reviewer, not the code.

### Limitations and gotchas

* **High rates can mean rubber-stamping.** Always cross-check with CFR. If both are healthy, you have a great team. If First-Pass is high but CFR is rising, your reviewers are letting things through.
* **Single-reviewer dynamics.** Teams where one or two developers do all the reviewing have rates dominated by those reviewers' personalities, not by the broader team's quality.
* **Trivial PRs inflate the rate.** A team that ships lots of formatting or dep-bump PRs has a high First-Pass Rate that does not reflect substantive work. Filter to Effort Score 0.3+ for a more meaningful read.

### FAQ

**Q: Is 100% First-Pass Rate a good thing?**
A: Only if your CFR is also low. A team that _never_ requests changes is more likely not reviewing than exceptionally good.

**Q: A developer has 30% First-Pass Rate. Is that a performance issue?**
A: Not on its own. They may be working on harder problems, more contested code areas, or under tighter spec ambiguity. Use it as a conversation starter, not a verdict.

**Q: Does this include PRs where someone leaves a comment but does not formally request changes?**
A: No. Comments that do not request changes do not reduce First-Pass Rate. Only formal change requests count.
