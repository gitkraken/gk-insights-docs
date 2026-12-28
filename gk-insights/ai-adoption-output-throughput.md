---
title: "Throughput in GitKraken Insights"
description: "For a quick count of shipped work, Throughput in GitKraken Insights tallies merged PRs, plus direct commits by default, per active developer per week."
post_date: "2026-09-01 22:19:44"
post_excerpt: "For a quick count of shipped work, Throughput in GitKraken Insights tallies merged PRs, plus direct commits by default, per active developer per week."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for Throughput"
    card_icon: package
    nav_category: metrics
    nav_label: "Throughput"
    nav_order: 22
    nav_parent: ai-adoption-output-metrics
    page_type: content
    rank_math_description: "For a quick count of shipped work, Throughput in GitKraken Insights tallies merged PRs, plus direct commits by default, per active developer per week."
---
<kbd>Last updated: December 2026</kbd>

## Throughput

> _Throughput counts merged PRs in the window, plus direct commits by default, per active developer per week for cross-team comparison._

**Family:** Output & Throughput · **Cadence:** Window-based · **Where it appears:** Team Lead Insights and Executive View reports, /insights/ai-tools-comparison, /insights/ai-impact

### At a glance

Throughput is the raw count metric — how many changes your team shipped, counting merged PRs and, by default, direct commits. It is the simpler, older sibling of [Output Score](/gk-insights/ai-adoption-output-output-score). Output Score is generally a better metric for cross-team or cross-window comparison because it weights for effort. Throughput is better when you want a clean count over time _for the same team_ (where effort distribution is roughly constant) or when you need a quick check.

### Formula

```
Throughput (per active dev per week) = (merged PRs + direct commits) / active developers / weeks in window
Throughput (team total)              = SUM(merged PRs + direct commits in window)
```

Direct commits count only while [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) is on in Settings → General, which is the default. With it off, Throughput counts merged PRs only. Drafts and PRs by [excluded developers](/gk-insights/ai-adoption-settings#developer-visibility) (most bot accounts are excluded automatically) are left out.

The **Throughput** KPI card on the Executive View report reads "Count of merged PRs + direct commits per dev per week", or "Count of merged PRs per dev per week" with the setting off. With **Filters** → **Linked to an issue** on, it reads "Count of merged PRs linked to an issue per dev per week". The **Throughput** KPI card on the Team Lead Insights report and the **Average Changes per Developer** chart in a team's **System Metrics** use the same formula. The Executive View card's sparkline shows the team's total of what the card counts in each period of the selected granularity, instead of a per-developer rate.

### How GitKraken Insights calculates it

**Step 1.** Count merged PRs in the window. A PR is "in the window" if it was merged on or after the window's start and before its end. Leave out drafts and PRs by excluded developers. While **Count direct commits in PRs / Dev / Week** is on (the default), add the [direct commits](/gk-insights/ai-adoption-output-direct-commits) pushed in the same window.

**Step 2.** For team-level views, divide by the count of active developers and by the number of weeks in the window. The result is the count per active dev per week — the comparison-ready rate. For a team, department, or business unit, only its members' own work counts. One exception: a team's **Average Changes per Developer** chart, broken down by a dimension, also includes everyone's work in repositories assigned only to that team.

**Step 3.** Per developer, the count is that developer's merged PRs plus direct commits in the window. The **Developer Activity** card on the Team Lead Insights report shows it as **Velocity**. On /insights/developers, the Output Score cell shows icons with counts for opened, merged, direct, and reviewed work; click them to open the drill-down sheet.

**Who counts as "active."** An active developer for the window is not [excluded](/gk-insights/ai-adoption-settings#developer-visibility), was not fully on PTO across the window, and contributed at least one merged PR, direct commit, or formal review.

### Why it matters

Throughput tells you 2 things that Output Score does not:

1. **How many distinct things shipped.** If your team's count drops while Output Score stays steady, you are shipping fewer-but-bigger PRs. That can be a good thing (right-sizing) or a bad thing (PRs growing because review queues are slow). Throughput is the signal.
2. **A quick check.** Output Score requires Effort Score to be assigned, which requires the LLM classifier to have run. Throughput is computable instantly from any window of PR data.

### How to read it

| Per active dev per week | Read it as |
| --- | --- |
| **Above 3** | High — typical for teams shipping many small focused PRs |
| **2 to 3** | Solid — typical mainstream pattern |
| **Below 2** | Low — investigation worthwhile (big PRs in flight? review bottleneck? infra work?). Below 1 often means a stalled team or a deep-work team that is mid-feature. |

The **Throughput** KPI cards on the Team Lead Insights and Executive View reports use the same bands: the value is green above 3, amber from 2 to 3, and red below 2.

The "right" number depends on PR size discipline. A team shipping 0.5-effort PRs comfortably runs at 4 per dev per week. A team shipping 0.9-effort PRs may live at 1 per dev per week and be just as effective.

### Where it appears

The first two surfaces are reports that come from templates under **Reports**. See [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

* **Team Lead Insights report** — the **Throughput** KPI card in the **Team Lead KPIs** row, with the change from the previous period and a weekly sparkline.
* **Executive View report** — the **Throughput** KPI card in the **Executive KPIs** row, with its sparkline.
* **/insights/ai-tools-comparison** — **Changes / Dev / Week** on each cohort card, and the **Total Changes / Developer** chart (merged PRs plus direct commits) by cohort over time.
* **/insights/ai-impact** — the **Changes Volume by AI Tier** chart shows opened and merged PRs for each AI tier, with a total that includes direct commits.

### Settings that affect it

* [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) — on by default, so Throughput counts merged PRs plus direct commits. Turn it off to count merged PRs only. With **Filters** → **Linked to an issue** on, Throughput counts only merged PRs linked to an issue, whether this setting is on or off.

Otherwise Throughput is a raw count with no weights. For effort-weighted shipping with weights you can set, see [Output Score](/gk-insights/ai-adoption-output-output-score).

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Output Score](/gk-insights/ai-adoption-output-output-score) | The effort-weighted version of the same shipping activity. |
| [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) | The "how fast" pair to Throughput's "how many." Read them together. |
| [WIP](/gk-insights/ai-adoption-flow-wip) | Number of currently-open PRs. Throughput is the _outflow_; WIP is the _backlog_. |
| [Deployment Frequency](/gk-insights/ai-adoption-dora-deployment-frequency) | DORA's release-based sibling — same concept, counted from release events instead of merges. |

### How to improve it

* **Right-size PRs.** Teams shipping fewer-but-huge PRs often have low Throughput. The fix is usually upstream: smaller, more frequent merges. Track via Cycle Time alongside Throughput.
* **Clear stale open PRs.** A high WIP with low Throughput is the classic review-bottleneck pattern. Walk the oldest open PRs each week.
* **Reduce review cycles.** If every PR averages 2+ "changes requested" rounds, Throughput stalls. See [Review Cycles](/gk-insights/ai-adoption-flow-review-cycles).

### Limitations and gotchas

* **Raw counts are misleading for cross-team comparison.** A team merging 20 0.1-effort docs PRs per week looks more productive than a team merging 3 0.9-effort migration PRs per week. Use Output Score instead when comparing.
* **Throughput drops during long features.** Teams working on multi-week initiatives may legitimately show low Throughput. Pair with WIP to distinguish "stuck" from "deep-work."
* **Most bots are excluded.** Insights excludes most bot accounts automatically, so Dependabot, security bots, and similar tools do not inflate Throughput.

### FAQ

**Q: Why two metrics for shipping (Throughput + Output Score)?**
A: They answer different questions. Throughput is "how many?" Output Score is "how much real work?" Both are useful; neither alone is sufficient.

**Q: A team has high Throughput but low Output Score. What does that mean?**
A: They are shipping many small things. That is fine for some work (UI iteration, bug fixes) and a warning sign for others (a backend team should usually have substantial PRs in the mix).

**Q: Does the count include PRs that were merged but reverted?**
A: Yes. Reverts are tracked as a separate signal but do not subtract from Throughput in the standard view.
