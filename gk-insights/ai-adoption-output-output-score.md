---
title: "Output Score in GitKraken Insights"
description: "Output Score in GitKraken Insights adds up the effort of each developer's merged PRs, direct commits, and formal reviews as a rate per working week."
post_date: "2026-09-01 22:19:44"
post_excerpt: "Output Score in GitKraken Insights adds up the effort of each developer's merged PRs, direct commits, and formal reviews as a rate per working week."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for Output Score"
    card_icon: package
    nav_category: metrics
    nav_label: "Output Score"
    nav_order: 21
    nav_parent: ai-adoption-output-metrics
    page_type: content
    rank_math_description: "Output Score in GitKraken Insights adds up the effort of each developer's merged PRs, direct commits, and formal reviews as a rate per working week."
---
<kbd>Last updated: December 2026</kbd>

## Output Score

> _Output Score in GitKraken Insights is an effort-weighted shipping rate per developer or per team, per working week. It adds up the complexity of every merged PR, direct commit, and formally reviewed PR in the window, weighting commits and reviews at half the rate of authored PRs by default, then divides by working weeks with PTO excluded._

**Family:** Output & Throughput · **Cadence:** Window-based · **Where it appears:** /insights/developers, /insights/teams, /insights/ai-tools-comparison, /insights/capex

### At a glance

Output Score replaces the older "Velocity" count on the developer table with a metric that scales with the _work_, not the _count_. Every merged PR and every direct commit carries an Effort Score (one of 5 values from 0.1 to 0.9). Output Score adds up the effort across the window, expresses it per working week, and credits reviewers for the PRs they formally reviewed — so a developer shipping one big architectural PR can match a developer shipping ten small fixes, and a senior who spent the window unblocking reviews still appears as a contributor.

### Formula

```
Output Score (per developer, per working week)
  = ( Merged PR Weight     × SUM(PR effort)
    + Direct Commit Weight × SUM(direct commit effort)
    + Review Weight        × SUM(reviewed-PR effort) )
    ÷ working weeks

Output Score (per team, per working week)
  = team effort ÷ members' working weeks, pooled
```

Where:

* **Working weeks** = the weeks in the window minus the developer's PTO weeks.

* **PR effort** = the effort score of each PR the developer authored and merged in the window, summed. A PR that has not been scored yet adds nothing. A merged PR's effort is shared among the developers who authored its commits.
* **Direct commit effort** = the same effort score, summed over direct commits the developer authored in the window.
* **Reviewed-PR effort** = the same effort score, summed over merged PRs where the developer left a formal review (**Approve** or **Request changes**). Each PR counts once per reviewer.
* **Merged PR Weight** = the Merged PR Weight setting (default 1; range 0 to 1). Set to 0 to score on direct commits and reviews only.
* **Direct Commit Weight** = the Direct Commit Weight setting (default 0.5; range 0 to 1).
* **Review Weight** = the Review Weight setting (default 0.5; range 0 to 1). Set to 0 to turn off the review-credit term entirely.
* **Chore filtering** — when "Exclude Chore from Output Score" is on (default), Chore-category items drop out of the effort sums (but not the displayed counts).

### How GitKraken Insights calculates it

**Effort scores.** Every merged PR and every direct commit gets an Effort Score of 0.1, 0.3, 0.5, 0.7, or 0.9:

| Score | Roughly |
| --- | --- |
| 0.1 | Small, routine changes |
| 0.3 | Straightforward changes with a clear path |
| 0.5 | Typical feature or fix work |
| 0.7 | Larger changes that take more design and care |
| 0.9 | The most complex work in the codebase |

An AI model assigns each effort score automatically. Scores are read-only: Data Explorer and the drill-downs show them, and they cannot be edited.

**Per-developer rate.** For each developer in the window:

1. Sum effort across their authored merged PRs (drafts and bots excluded; optionally Chore-excluded). A merged PR's effort is shared among the developers who authored its commits.
2. Sum effort across their authored direct commits (bots and empty commits excluded; optionally Chore-excluded).
3. Sum effort across merged PRs they formally reviewed (**Approve** or **Request changes**; the same PR can credit multiple reviewers).
4. Multiply the PR sum by **Merged PR Weight**, the direct-commit sum by **Direct Commit Weight**, and the review sum by **Review Weight**.
5. Add the three terms.
6. Divide by the developer's working weeks in the window (PTO excluded) to get the per-week rate, shown in effort points as **N pts/wk**. It is not a PR count, so it is not expected to match [Throughput](/gk-insights/ai-adoption-output-throughput). Throughput counts merged PRs, plus direct commits while [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) is on (the default).

Hover a developer's Output Score on the Developers table to see this calculation for that developer: each effort term, the working weeks minus PTO, the per-week rate, and how it's normalized to a 0 to 100 scale for Output Norm.

> **Why "Reviewed" here does not match GitHub's review count.** Insights credits a review only when a developer left a formal **Approve** or **Request changes** (plain comments do not count), and credits each PR once per reviewer no matter how many reviews they left, excluding self-reviews and bots. GitHub's own "reviews" number is broader, so the two will legitimately differ.

**Team aggregate.** For team rows on the Teams page, the score is the team's effort per working week, pooled across its members' PTO-adjusted working weeks. Members who only reviewed count too. This per-week rate is what makes team scores comparable across team sizes.

**The Chore asymmetry.** When [**Exclude Chore from Output Score**](/gk-insights/ai-adoption-settings#exclude-chore-from-output-score) is on (default), Chore-category items are excluded from the **effort sums** — but the **counts shown in the cell stay raw**. So a developer who shipped 5 PRs and 12 direct commits shows 5 merged and 12 direct commits in the breakdown, even if half were chores. Because the counts stay raw, a developer whose window was mostly chores still appears in the developer table.

**Sub-week windows.** For windows shorter than 7 days, each developer's working weeks have a minimum, and the org P90 benchmark widens to the trailing 7 days so the rate keeps meaningful resolution. Output Score is already a per-week rate; the widened benchmark applies to its normalized variant (**Output Norm**, used by AI Tier). The benchmark follows your filters: a team filter makes it that team's P90 (the Output Score tooltip labels it **Team P90**), and filtering by Repositories or Organizations computes it for just that scope.

### Why it matters

Raw PR counts mislead. A team that shipped one 0.9-effort architectural PR and a team that shipped nine 0.1-effort lint fixes should not score the same on shipping. Output Score puts them on a like-for-like footing.

The review-credit term matters for the same reason. A senior engineer who spent the window doing high-quality reviews on substantive PRs has produced real value; the older Velocity metric ignored that work entirely.

Output Score also feeds the [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier) composite. Normalized to org P90 and scaled by Maturity Factor (a derived value called **Output Norm**), it becomes the "shipping" leg of the composite alongside Agent Adoption and Agent Autonomy.

For leaders, the most useful reading is **Output Score over time alongside Adoption Score over time**. AI rollouts almost always show Adoption rising first, then Output rising 4 to 12 weeks later.

### How to read it

Output Score is a rate per working week, so values are comparable across windows of different lengths and across team sizes. Some rough reads at the per-developer level:

| Value per week | Read it as |
| --- | --- |
| **≥ 5** | High — about 6 to 8 merged PRs of 0.7 to 0.9 effort a week at the default weights; direct commits and reviews count at half weight |
| **2 to 4.9** | Solid — typical shipping pattern for an engaged developer |
| **0.5 to 1.9** | Light — small contributions, possibly maintenance work |
| **< 0.5** | Minimal — investigation worthwhile (big WIP PR not yet merged? infrastructure work?) |

For teams, compare the per-week rate directly. A team averaging an Output Score of 3.5 per week is in good shape.

### Where it appears

* **/insights/developers** — main **Output Score (pts/wk)** column on the [Developers](/gk-insights/ai-adoption-developers) table. Hover the score to see the calculation. Under it, icons with counts show the pull requests the developer opened and merged, their direct commits, and the pull requests they reviewed; click them to open the Output Score drill-down.
* **/insights/teams** — **Output Score (pts/wk)** column, sortable. Under each score, icons with counts show the team's merged PRs, direct commits, and review credits (rounded to one decimal place). Hover a team's score to see its merged PRs, direct commits, review credits, members, and working weeks. Each reviewer earns one review credit per PR, so a PR reviewed by two teammates counts twice and review credits can exceed the number of merged PRs. Click the icon counts to open the team's Output Score drill-down.
* **/insights/ai-tools-comparison** — cohort comparison uses Output Score as a key metric.
* **/insights/capex** — Output Score with CapEx vs OpEx classification for the capitalization grid.

**See your organization's settings in the score.** Below the table on the Developers and Teams pages, the **How is the Output Score calculated?** card explains the score with your organization's current settings: the weights for **Merged PRs**, **Direct commits**, and **Reviews**, how effort is scored, whether Chore work counts, and how working weeks are counted. The card is collapsed until you click its title. It stays open or closed the way you leave it. An admin changes the weights and the Chore setting in **Settings → General** (see [Settings that affect it](#settings-that-affect-it)).

<figure>
  <img src="/wp-content/uploads/gki-developers-table-01-v8@2x.png" class="help-center-img img-bordered" alt="The Developers page in GitKraken Insights with Timeframe, Granularity and Filters controls, KPI cards for Avg Adoption, Avg Autonomy, Avg Output and % Power Users, each with its change from the previous period and the first three with their Org P90 scoring thresholds, and a banner with Opportunity, Risers and Fallers. Below them, the first five rows of the All Developers table, each name with a pts vs prev chip, show Team, Tier, score bars for Agent Adoption and Agent Autonomy, Output Score (pts/wk) with its opened, merged, direct and reviewed breakdown, Token Usage Value and $ / Output." />
  <figcaption>Developers page — KPI cards and the All Developers table with Tier, Agent Adoption Score, Agent Autonomy Score, Output Score (pts/wk), Token Usage Value, and $ / Output columns.</figcaption>
</figure>

**The Output Score drill-down.** Click a developer's Output Score breakdown on the Developers table to open the work behind the score, for any connected Git provider. The drill-down has three tabs, each with search, filters, a **Columns** menu, and **Export CSV**:

* **Authored PRs** — the pull requests the developer opened and merged in the period, with a summary of how many were opened and merged.
* **Direct Commits** — the commits the developer pushed without a pull request.
* **Reviewed** — the merged pull requests the developer formally reviewed, with an **Outcome** of **Approved** or **Changes requested** for each. Only approvals and change requests on pull requests merged in the range count toward Output Score.

If a developer has no authored changes in the period, the drill-down says the score comes from reviews.

<figure>
  <img src="/wp-content/uploads/gki-output-score-drilldown-01-v4@2x.png" class="help-center-img img-bordered" alt="The Output Score drill-down for Sarah Chen (Jun 1 - Jun 28, 2026) on the Authored PRs (24) tab, beside Direct Commits (10) and Reviewed (8), with a search box, State and Category filters, a Columns button, the summary &quot;24 opened - 20 merged in this period&quot;, a table of her pull requests with Title, Author, State, Category, Size, Effort, Merged, Coding and Pickup columns, AI badges on AI-assisted PRs, pagination and Export CSV" />
  <figcaption>Output Score drill-down — the Authored PRs tab.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gki-output-score-drilldown-commits-01-v4@2x.png" class="help-center-img img-bordered" alt="The Output Score drill-down for Sarah Chen on the Direct Commits (10) tab: a search box, a Category filter, Columns, and a table of ten direct commits, each with its repository and short SHA, Author, Category, Size, Effort and lines added and removed (that column cut at the drawer's edge), AI badges on AI-assisted commits, and Export CSV" />
  <figcaption>Output Score drill-down — the Direct Commits tab.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/gki-output-score-drilldown-reviewed-01-v4@2x.png" class="help-center-img img-bordered" alt="The Output Score drill-down for Sarah Chen on the Reviewed (8) tab: a search box, a Category filter, Columns, and a table of the merged pull requests she reviewed, authored by alexjohnson and davidkim, with State, Category, Size, Effort (higher for the larger L changes, lowest for the XS one), Merged and an Outcome column of Approved or Changes requested (that badge cut at the column edge), and Export CSV" />
  <figcaption>Output Score drill-down — the Reviewed tab, with each review's outcome.</figcaption>
</figure>

**A team's Output Score drill-down.** On the Teams table, click the icon counts under a team's score to open **Output Score —** _team name_. It has the same **Authored PRs**, **Direct Commits**, and **Reviewed** tabs, listing the team's work in the period. The **Effort** column shows the part of each change's effort credited to the team: the authors' share of an authored PR and each reviewer's share of a review. Expand a pull request to see who earned that effort, for example "Sarah Chen: 0.70 credited effort". Work by developers whose visibility is **Hidden** still counts toward the team's score. The drill-down totals it in a **Not listed for privacy** line instead of listing it.

<figure>
  <img src="/wp-content/uploads/gki-team-output-score-drilldown-01-v3@2x.png" class="help-center-img img-bordered" alt="The Output Score drill-down for the Platform team (Jun 1 - Jun 28, 2026) on the Authored PRs tab, beside Direct Commits and Reviewed, with search, State and Category filters and Columns. The first pull request is expanded to show its timeline, &quot;Sarah Chen: 0.70 credited effort&quot;, and its Category and Report pickers; the table lists each PR's Title, Author, State, Category, Size, Effort, Merged, Coding and Pickup, with pagination and Export CSV" />
  <figcaption>A team's Output Score drill-down, with a pull request expanded to show the effort credited to its author.</figcaption>
</figure>

### Settings that affect it

* [**Merged PR Weight**](/gk-insights/ai-adoption-settings#merged-pr-weight) — scales authored-PR contribution (default 1). Set to 0 to score on direct commits and reviews only.
* [**Direct Commit Weight**](/gk-insights/ai-adoption-settings#direct-commit-weight) — scales direct-commit contribution (default 0.5).
* [**Review Weight**](/gk-insights/ai-adoption-settings#review-weight) — scales review-credit contribution (default 0.5). Set to 0 to disable the review-credit term.
* [**Exclude Chore from Output Score**](/gk-insights/ai-adoption-settings#exclude-chore-from-output-score) — strips Chore effort from the sums (default on). Which categories count as Chore is set in [work categories](/gk-insights/ai-adoption-settings#work-categories).
* [**Exclusion rules**](/gk-insights/ai-adoption-settings#exclusion-rules) — leave PRs that match a branch, title, or author pattern (for example, release merges into `master`, or PRs from bot authors) out of Output Score. Matching PRs add no effort, are left out of the org benchmark, and earn their reviewers no review credit; they still count toward the author's merged pull requests. No rules by default.
* [**Maturity Factor**](/gk-insights/ai-adoption-settings#maturity-factor) — does _not_ affect raw Output Score, but does affect **Output Norm** (the variant that feeds into AI Tier).

**Counting a PR despite a rule.** In the Output Score drill-down, a PR that an exclusion rule leaves out carries an **Excluded** badge; hover it to see the rule. To count a GitHub or Bitbucket PR anyway, select **Count anyway** beside the badge. The badge then reads **Counted (override)**, and **Apply rule** leaves the PR out again. Each change is recorded in the PR's **PR decision history**: expand the PR and select the history button beside **Report**.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Effort Score](/gk-insights/ai-adoption-output-effort-score) | The per-PR / per-commit weights that Output Score sums over. |
| [Throughput](/gk-insights/ai-adoption-output-throughput) | Raw count of merged PRs, plus direct commits by default, for same-team trend reading. Output Score is for cross-team comparison. |
| [Direct Commits](/gk-insights/ai-adoption-output-direct-commits) | The direct-commit term of the formula. |
| [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier) | Output Norm is the Output leg of the composite. |
| [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex) | Categorizes the same effort sums for capitalization accounting. |

### How to improve it

* **Right-size PRs.** A team consistently shipping 0.1 to 0.3 effort PRs is over-fragmenting.
* **Spot-check effort scores.** If the automatic effort scores look consistently wrong for your team's domain, keep that in mind when you compare Output Scores.
* **Audit Chore exclusion behavior.** On most teams the default reflects the right definition of "real output." For an SRE team where dependency upgrades _are_ the job, turn it off.
* **Track Output trajectory, not the absolute number.** Output Score that climbed from 4 → 8 per dev over a quarter is a stronger signal than a static 9 from a team that has been at 9 for a year.
* **Pair Output review with WIP review.** A team with low Output may have a lot of work _in progress_ that has not merged.

### Limitations and gotchas

* **Effort is an AI model's estimate, not a measurement.** Scores cannot be edited, so a miscategorized PR keeps its score.
* **The score is a weekly rate, so short windows are noisy.** A 14-day and a 90-day Output Score are on the same per-week scale, but a short window rests on fewer weeks of work, so one large PR moves it more.
* **Chore filtering changes the score, not the counts.** This is intentional but trips people up.
* **Merged PR Weight, Direct Commit Weight, or Review Weight at 0 hides that term entirely from the score.**
* **Drafts and most bots are excluded.**

### FAQ

**Q: Why was Velocity replaced with Output Score?**
A: Velocity treated all PRs as equal-weight and ignored review work. That worked when PRs were uniform in size and scope. It stopped working as AI tooling enabled developers to ship dramatically larger changes. Output Score scales with effort, not count, and credits reviewers for substantive review work.

**Q: How is Effort Score assigned?**
A: An AI model assigns one of five effort values to each PR or commit from its title, its description text, its work-type category, line counts, and the list of changed file names. Line counts are one input, but a larger change does not automatically score higher: the model judges the change's apparent scope and complexity. See [Effort Score](/gk-insights/ai-adoption-output-effort-score).

**Q: Why is my Output Score 0 even though I shipped a big PR?**
A: Three common causes: (1) the PR has not been given an effort score yet, (2) the PR's category is Chore and **Exclude Chore from Output Score** is on, or (3) the PR merged outside the window you selected.

**Q: Why are direct commits and reviews weighted lower than authored PRs?**
A: Empirically, direct commits trend toward smaller, less-reviewed work, and a single review takes less effort than authoring the same PR. The 0.5 defaults reflect those averages. To change them, adjust [Direct Commit Weight](/gk-insights/ai-adoption-settings#direct-commit-weight) and [Review Weight](/gk-insights/ai-adoption-settings#review-weight).

**Q: Can I see what effort score a specific PR got?**
A: Yes. In [Data Explorer](/gk-insights/ai-adoption-data-explorer), the **Pull Requests** tab shows the **Effort** column for every PR. Click the column header to sort by it.
