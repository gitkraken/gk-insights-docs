---
title: "Effort Score (Complexity)"
description: "Every merged PR and direct commit in GitKraken Insights gets an Effort Score from 0.1 to 0.9, a five-tier complexity estimate that Output Score adds up."
post_date: "2026-09-01 22:19:44"
post_excerpt: "Every merged PR and direct commit in GitKraken Insights gets an Effort Score from 0.1 to 0.9, a five-tier complexity estimate that Output Score adds up."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for Effort Score"
    card_icon: package
    nav_category: metrics
    nav_label: "Effort Score"
    nav_order: 24
    nav_parent: ai-adoption-output-metrics
    page_type: content
    rank_math_description: "Every merged PR and direct commit in GitKraken Insights gets an Effort Score from 0.1 to 0.9, a five-tier complexity estimate that Output Score adds up."
---
<kbd>Last updated: December 2026</kbd>

## Effort Score (Complexity)

> _Effort Score is the LLM-assigned, five-tier estimate (0.1–0.9) of how complex each PR and direct commit is, and the per-item weight that Output Score adds up._

**Family:** Output & Throughput · **Cadence:** Per PR / per commit, continuously classified · **Where it appears:** /insights/data-explorer, drill-down tables, /insights/developers (via Output Score)

### At a glance

Every merged PR and every direct commit in GitKraken Insights carries an Effort Score — a number between 0.1 and 0.9 representing the change's apparent complexity. There are 5 discrete tiers (Trivial / Mechanical / Standard / Substantial / Deep). An LLM classifier assigns the score from the change's title, its description text, line counts, and the list of changed file names. Line counts are one input, but a larger change does not automatically score higher.

Effort Scores are the per-item weights that feed [Output Score](/gk-insights/ai-adoption-output-output-score). They also show directly in Data Explorer and in the **Effort** column of PR and commit drill-downs.

### The rubric

| Score | Tier | Examples |
| --- | --- | --- |
| **0.1** | Trivial | Docs-only change, typo fix, version bump, lockfile or CI tweak, whitespace or rename |
| **0.3** | Mechanical | Dependency upgrade with small call-site edits, generated code, test-only additions, config change, UI copy tweak |
| **0.5** | Standard | Typical feature slice or bug fix that follows existing patterns in the codebase |
| **0.7** | Substantial | Feature spanning multiple layers, complex refactor, performance fix that needs measurement, migration across many files |
| **0.9** | Deep | First-of-its-kind work: a new integration or subsystem, an architectural change, a hard algorithmic fix |

The rubric does not score by **lines of code** (**LOC**). Two PRs of identical line count can have very different Effort Scores if one is a copy-paste config update and the other is a careful algorithmic change. A 50-line PR can be 0.9 (a hard algorithmic fix) while a 2,000-line PR can be 0.1 (a version bump that regenerates a lockfile).

### How GitKraken Insights calculates it

**Step 1 — LLM classification.** An LLM classifier scores each PR or commit from a short summary of the change: the pull request or commit title, its description text, the category the change already carries, line counts, and the list of changed file names. The code itself is not part of the summary.

It outputs one of the 5 tier values. When the rubric is updated, Insights reclassifies items against the new version.

**Step 2 — the displayed value.** The classifier's score is what Insights shows and what Output Score uses. There is no manual effort override: Data Explorer and the drill-downs show the score read-only. A drill-down shows a dash for an item that has not been scored yet.

**The effort pass is independent of categorization.** Category overrides (for example, marking a PR as Chore) do not clear its effort score, and rubric updates do not clear the category.

**Unscored items.** If the classifier cannot score a PR, the PR stays unscored until Insights scores it on a later pass.

### Why it matters

Output Score depends on Effort Score. Without it, the dashboard would fall back to raw PR counts, which weigh every PR the same (the problem with the older Velocity count). With it, a senior developer shipping one 0.9-effort PR matches a junior developer shipping nine 0.1-effort PRs in Output Score, and cross-team comparison stops penalizing teams whose work comes in larger pieces. A developer who uses AI tools to ship 3 times more substantive work shows up in Output Score, where raw counts would miss it.

Effort Score is also a useful standalone metric. Look at the distribution across a team's PRs: a team that ships only 0.1–0.3 effort may be splitting work too finely. A team that ships only 0.7–0.9 effort may not be breaking work down enough for clean review.

### Where it appears

* **/insights/data-explorer** — **Pull Requests** and **Direct Commits** tabs. The sortable **Effort** column shows each item's score (0.1–0.9), read-only.
* **PR drill-down tables** — when you click into a cycle-time or PR-volume chart point, the resulting table has an **Effort** column.
* **/insights/developers** — feeds into Output Score; not displayed per-PR in the developer table.
* **/insights/teams** — feeds into Output Score; not displayed per-PR in the team table.

### Settings that affect it

None. There are no admin-configurable settings for Effort Score and no per-item override. GitKraken maintains the rubric, and a rubric update reclassifies items.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Output Score](/gk-insights/ai-adoption-output-output-score) | Sums Effort Score over a developer's merged PRs, direct commits, and formal reviews. |
| [Direct Commits](/gk-insights/ai-adoption-output-direct-commits) | Each direct commit gets an Effort Score. |
| [Throughput](/gk-insights/ai-adoption-output-throughput) | The count-only sibling. Throughput does not use Effort. |

### How to use Effort Scores

* **Spot-check the scores.** Once a quarter, open /insights/data-explorer sorted by **Effort**, highest first. Skim the 0.9s. Are they actually deep work, or is the LLM over-scoring something? Same in reverse with 0.1s. Scores cannot be edited, so treat a wrong score as context when you read that developer's Output Score.
* **Watch the team distribution.** /insights/data-explorer filtered to a team shows the effort distribution. Heavy left-skew (everything 0.1–0.3) suggests over-fragmentation. Heavy right-skew (everything 0.7+) suggests work is not being broken down enough for clean review.
* **Do not treat it as a target.** If your team's actual work is mostly 0.5, the score will reflect that, and that is fine.

### Limitations and gotchas

* **It is an LLM estimate, not a measurement.** Read it as a directional signal; work that sits on the edge between two tiers can land in either.
* **The classifier does not see review feedback.** A PR that _looked_ like 0.3 work but actually exposed an architectural issue during review still scores 0.3. The effort is the work as merged, not the discussion that produced it.
* **Bot PRs are not classified.** They are excluded from Output Score anyway.
* **Rubric versioning means old PRs may rescore.** When the rubric is updated (rare), Insights reclassifies recent PRs.

### FAQ

**Q: Can I override a wrong score?**
A: No. Effort Scores are read-only in Data Explorer and the drill-downs. Data Explorer lets you override a pull request's category and CapEx / OpEx value, but not its effort.

**Q: Why discrete tiers instead of a continuous 0–1 score?**
A: Discrete tiers reduce noise (the LLM can pick between 5 buckets more consistently than along a continuous slider).

**Q: Is 0.9 the maximum? Can a very complex PR be 1.0?**
A: 0.9 is the maximum tier.

**Q: Why not score by LOC?**
A: Lines changed correlate poorly with effort. A 5,000-line PR can be a near-trivial mechanical refactor; a 30-line PR can be a deep algorithmic change.
