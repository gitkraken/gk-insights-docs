---
title: Output & Throughput Metrics in GitKraken Insights
description: "Compare what each developer and team ships in GitKraken Insights, by effort with Output Score or by count with Throughput, direct commits included by default."
post_date: "2026-06-09 22:49:39"
post_excerpt: "Compare what each developer and team ships in GitKraken Insights, by effort with Output Score or by count with Throughput, direct commits included by default."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, GitLab, Bitbucket, Azure DevOps, Azure DevOps Server]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: Output Score, Throughput, Direct Commits, Effort Score
    card_icon: package
    nav_category: metrics
    nav_label: Output & Throughput
    nav_order: 20
    nav_parent: ai-adoption-metrics
    page_type: index
    rank_math_description: "Compare what each developer and team ships in GitKraken Insights, by effort with Output Score or by count with Throughput, direct commits included by default."
---
<kbd>Last updated: December 2026</kbd>


Output & Throughput is the GitKraken Insights metric family for what your team ships, and how much of it is substantive work.

It is the dashboard's "delivered output" lens — distinct from Flow (how fast?) and DORA (how reliably?). Output asks: of all the work that came out of this team this window, how does it compare with its own past windows and with the rest of the org?

---

## The metrics

| Metric | What it captures |
| --- | --- |
| [**Output Score**](/gk-insights/ai-adoption-output-output-score) | The headline: an effort-weighted shipping rate per developer or per team. Replaces the older raw "Velocity" count. |
| [**Throughput**](/gk-insights/ai-adoption-output-throughput) | Raw count of merged PRs per week, per developer or per team, plus direct commits while **Count direct commits in PRs / Dev / Week** is on in Settings → General (the default). |
| [**Direct Commits**](/gk-insights/ai-adoption-output-direct-commits) | Commits pushed straight to a default branch without a PR. Counted as output with a configurable weight. |
| [**Effort Score (Complexity)**](/gk-insights/ai-adoption-output-effort-score) | The 0.1 to 0.9 per-PR / per-commit complexity estimate that powers Output Score. |

---

## Why "Output Score" replaced raw "Velocity"

The traditional metric on the developer table used to be "Velocity" — a count of merged PRs per week. It treated a one-line documentation fix the same as a 2,000-line refactor.

That worked when teams were small and the work was uniform. It broke down as soon as:

* A senior developer was working on a quarter-long feature (one giant PR = velocity of 0).
* A junior was iterating on lots of small UI changes (lots of PRs = high velocity, low impact).
* AI tools let developers ship much larger changes in much less time.

Output Score fixes this by **weighting every PR, every direct commit, and every formal review by its estimated complexity** (Effort Score, 0.1 to 0.9). A 0.9-effort PR contributes 9× the score of a 0.1-effort PR. The result is a metric that scales with the _work_, not the _count_.

---

## How effort gets assigned

Every merged PR and every direct commit gets an Effort Score automatically. An LLM estimates it from the change's title, its description text, its work-type category, line counts, and the list of changed file names, and picks one of 5 values: 0.1, 0.3, 0.5, 0.7, or 0.9.

There is no manual override: Data Explorer and the drill-downs show each score read-only. An item that has not been scored yet adds no effort.

The rubric does not score by lines of code. Two PRs of the same line count can have very different Effort Scores if one is a copy-paste config update and the other is a careful algorithmic change.

---

## How GitKraken Insights computes Output Score

```
Output Score (per developer, per working week)
  = ( Merged PR Weight     × SUM(PR effort)
    + Direct Commit Weight × SUM(DC effort)
    + Review Weight        × SUM(reviewed-PR effort) )
    ÷ working weeks

Output Score (per team, per working week)
  = team effort ÷ members' working weeks, pooled
```

The three terms are:

* **PR effort** — the developer's own merged PRs in the window. A merged PR's effort is shared among the developers who authored its commits. Each PR's effort is its Effort Score, weighted by the **Merged PR Weight** setting (default 1).
* **DC effort** — the developer's direct commits in the window, weighted by the **Direct Commit Weight** setting (default 0.5).
* **Reviewed-PR effort** — the effort of PRs the developer formally reviewed (approved or requested changes), weighted by the **Review Weight** setting (default 0.5). Set to 0 to disable the review-credit term entirely.

All three weights are configurable in Settings → General (**Output score**); each organization sets its own values.

When **Exclude Chore from Output Score** is on (the default), Chore-category items are subtracted from the effort sums — but **PR and commit counts shown in the cell stay raw**, always reflecting true shipping volume.

PRs that match an [exclusion rule](/gk-insights/ai-adoption-settings#exclusion-rules) — for example, release merges into `master` — add no effort to anyone's Output Score and earn their reviewers no review credit, though they still count toward the author's merged pull requests.

Working weeks are the weeks in the window minus PTO. For AI Tier, the per-week rate is normalized (Output Norm): it is compared to the org P90 rate (or to the **Output Rate Target**, if an admin has set one under [Benchmarks](/gk-insights/ai-adoption-settings#benchmarks)). The cohort and benchmark scope widen automatically for sub-week windows so the rate still has meaningful resolution.

---

## Read this family

Three habits:

1. **Read Output Score alongside Adoption Score.** High Output + low Adoption = the team ships well without AI (a baseline). High Output + high Adoption = AI is paying off. Low Output + high Adoption = adoption is happening but value is not.
2. **Compare teams by their per-week rate, not absolute totals.** A team of 12 will always out-ship a team of 4 in total effort. Team Output Score is effort per member working week, so it compares teams of different sizes like for like.
3. **Do not read raw PR count when effort varies.** Use Output Score when comparing developers or teams; use Throughput when comparing _the same team over time_ (where effort distribution is roughly constant).

---

## Where this family shows up

* **/insights/developers** — Output Score column, with a clickable opened/merged/direct/reviewed breakdown that opens the Output Score drill-down.
* **/insights/teams** — Output Score column, as a per-week rate pooled across the team's members.
* **/insights/ai-tools-comparison** — cohort comparisons use Output Score as a key metric.
* **/insights/capex** — Output Score with CapEx / OpEx categorization for the capitalization split.
* **/insights/data-explorer** — per-PR and per-commit Effort Score visible in the underlying data.
