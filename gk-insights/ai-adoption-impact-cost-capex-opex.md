---
title: "CapEx / OpEx Split in GitKraken Insights"
description: "For software capitalization, GitKraken Insights sorts each PR and direct commit into CapEx or OpEx by its work category, in a monthly grid per developer."
post_date: "2026-09-01 22:19:44"
post_excerpt: "For software capitalization, GitKraken Insights sorts each PR and direct commit into CapEx or OpEx by its work category, in a monthly grid per developer."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for CapEx / OpEx Split"
    card_icon: currency-dollar
    nav_category: metrics
    nav_label: "CapEx / OpEx Split"
    nav_order: 53
    nav_parent: ai-adoption-impact-cost-metrics
    page_type: content
    rank_math_description: "For software capitalization, GitKraken Insights sorts each PR and direct commit into CapEx or OpEx by its work category, in a monthly grid per developer."
---
<kbd>Last updated: December 2026</kbd>

## CapEx / OpEx Split

> _The CapEx / OpEx Split in GitKraken Insights classifies each PR and direct commit as a capitalizable asset (CapEx) or operating expense (OpEx), from its work category._

**Family:** AI Impact & Cost · **Cadence:** Monthly grid · **Where it appears:** /insights/capex

### At a glance

In many jurisdictions, engineering work on new features and substantial enhancements can be **capitalized** — booked as an investment asset that depreciates over time, rather than expensed in the period. Maintenance, bug fixes, and operational work cannot. The CapEx / OpEx Split classifies every PR and commit into one of those two buckets so finance can produce defensible capitalization numbers without manually re-coding the engineering team's work.

### Formula

```
For each PR or direct commit:
  classification = your override (pull requests only), if one is set
                   otherwise the CapEx or OpEx side of its work category
                   (Uncategorized work stays unclassified)

CapEx % = CapEx share of a developer's classified changed lines, per month
```

### How GitKraken Insights calculates it

**Per-item classification.** Every PR and direct commit is classified automatically from its category. With the default [work categories](/gk-insights/ai-adoption-settings#work-categories):

| Category | CapEx or OpEx |
| --- | --- |
| **Feature** | CapEx |
| **Enhancement** | CapEx |
| **Refactor** | CapEx |
| **Bug Fix** | OpEx |
| **Chore** | OpEx (includes documentation-only and test-only changes) |
| **Uncategorized** | Neither. It shows as unclassified items and is left out of the CapEx share. |

This is a deterministic mapping from the PR or commit category, _not_ an LLM inference at the CapEx step itself. (The category that drives it is LLM-classified.) Each category's **CapEx** flag in Settings → Categorization decides which side it lands on; a category flagged **Customer evidence** is capitalized unless the PR or commit shows evidence of being customer-reported, in which case it's expensed. A manual override on a pull request takes precedence over the automatic classification.

**Aggregation.** For each developer and month, GitKraken Insights adds up the changed lines of CapEx work and OpEx work. Each cell of the monthly grid shows the CapEx share of that developer's work for that month, and the charts show CapEx and OpEx in changed lines.

### Why it matters

The CapEx side of engineering spend is depreciated over multiple years rather than expensed in the period. For most product engineering orgs, this materially reduces the period operating expense and changes how the business looks to finance.

Classifying this work by hand is slow, and it often falls back to crude bucketing ("70% of engineering is capitalizable"). The dashboard's automatic per-PR classification gives you a defensible audit trail: every capitalized change ties to a specific PR or commit with a specific category.

### How to read it

The grid shows one row per developer and one column per month. Each month cell is the developer's CapEx percentage for that month, and **Overall** is their CapEx percentage across the period. Read the percentage against these ranges:

| Engineering CapEx ratio | Read it as |
| --- | --- |
| **70%+** | Heavy product-build orgs typically land here. Strong defensibility. |
| **50–69%** | Mixed orgs — substantial product work plus meaningful maintenance. |
| **30–49%** | Maintenance-heavy or platform-heavy orgs. Defensible but lower capitalization. |
| **< 30%** | Mostly OpEx — likely SRE, support, or legacy maintenance team. |

The ratio shifts predictably with team type. SRE teams are mostly OpEx by design. New-product teams are mostly CapEx. Mature product teams sit in the middle.

### Where it appears

* **/insights/capex** — primary surface. The **CapEx / OpEx breakdown** card charts changed lines, split CapEx and OpEx, in two views: **By team** groups merged PRs by team, and **By project** groups merged PRs and direct commits by the issue tracker projects they link to. The card opens on **By team** and remembers the view you pick. It replaces the earlier Team CapEx / OpEx Breakdown and CapEx / OpEx by Project cards. Below it, the **Developer Breakdown** grid has monthly columns and developer rows. Expandable rows show per-PR detail and a CapEx / OpEx chart. The chart follows the period you set in **Granularity** (**Auto**, **Daily**, **Weekly**, or **Monthly**), and the grid stays monthly. Each item's linked issue keys appear beside its repository and number. Work not linked to any developer is grouped in an **Unattributed** row, always listed last; it has no per-developer breakdown, so it does not expand. **Items** counts each developer's PRs and direct commits. A developer set to **Hidden** in [Developer visibility](/gk-insights/ai-adoption-settings#developer-visibility) appears as a **Hidden** row that keeps its numbers. The row has no per-developer breakdown: it does not expand, and its **Items** count does not open a list. In the item list for a team's or project's CapEx or OpEx segment, a hidden developer's PRs show **Hidden** as the developer and are still counted. Direct commits in a project's list show no developer. **Export CSV** downloads the page's figures, including a **By project** section.

**CapEx by project.** The **By project** view of the **CapEx / OpEx breakdown** card charts each project's CapEx and OpEx changed lines and labels each bar with its CapEx percentage. Changed lines classified **Mixed** are left out of the bar but still count toward the percentage, so a label can be lower than the bar suggests. A PR or direct commit linked to several projects counts in each, with its changed lines split evenly across them. Work with no linked issue is grouped in **No linked issue**, and issue keys that cannot be matched to one project are grouped in **Unmatched issue links**. Select a project to list all its items, or one segment of its bar to list the items with that classification.

**Map unmatched issue keys to a project.** Owners and admins can choose the project an unmatched issue key counts under. A key is unmatched when it has a project-key shape, such as PLAT-123, but does not match an issue in a connected tracker. For owners and admins, these keys show a dotted underline in the **Developer Breakdown** rows and item lists. To map a key:

1. Click the underlined key.
2. Pick a project in **Search projects**.
3. Click **Map**.

Every unmatched key with that prefix then counts under that project in the **By project** view, in past and future work. Mapping changes only the **By project** grouping. To remove a mapping, click a mapped key and click **Undo mapping**. While at least one mapping exists, **Mapped keys (N)** in the **By project** view opens **Mapped issue keys**, which lists each prefix with its project and an **Undo** button.

<figure>
  <img src="/wp-content/uploads/gki-capex-project-rollup-01-v3@2x.png" class="help-center-img img-bordered" alt="The CapEx / OpEx breakdown card with By project selected, noting that 98% of merged PRs and direct commits have a classification. A stacked bar of CapEx and OpEx changed lines with its % CapEx for each Jira project (PLAT Platform, GRO Growth, MOB Mobile, PAY Payments) is followed by Unmatched issue links and No linked issue rows." />
  <figcaption>The CapEx / OpEx breakdown card's By project view on /insights/capex, with each project's CapEx share.</figcaption>
</figure>

**See the items behind a number.** Select a developer's **Items** count to list their PRs and direct commits. In the **By team** view of the **CapEx / OpEx breakdown** card, select a team's CapEx or OpEx segment to list that team's PRs on that side. The list shows each item's **Type**, **Classification**, **Category**, **Developer**, **Date**, **Changed lines**, and **Linked issues** (the keys of the issues it links to), newest first, and each item links to the PR or commit. To narrow the list, use **Search** and the **Category**, **Type**, **Classification**, and **Linked issue** filters above it, or **Clear all** to reset them. Filters that the segment you selected already sets are left out, and filtering applies to the items already loaded. **Export CSV** below the list downloads the listed items.

Under each item's classification, its source shows whether it was set automatically (**Auto**) or by an override (**Manual**). An item with no classification yet shows **Pending**, with **Unclassified** as its source. **Classification history** lists each change: who made it, when, the classification before and after, and the reason given (older changes read **No reason recorded**). **Refresh classifications**, beside **Export CSV**, reloads the listed items' classifications. The CSV includes the classification history.

<figure>
  <img src="/wp-content/uploads/gki-capex-items-drilldown-01-v6@2x.png" class="help-center-img img-bordered" alt="The Sarah Chen: Items drill-down for Jun 1 to Jun 28, 2026, with a search box and Category, Type, Classification and Linked issue filters above her 29 items. Each pull request or direct commit shows its title and repository, type, CapEx, OpEx or Mixed classification with its Auto or Manual source and a history button, category, developer, date, changed lines and linked issue keys, with a pager, Export CSV and Refresh classifications below." />
  <figcaption>A developer's items on /insights/capex, opened from the Items count in the grid.</figcaption>
</figure>

**Why a PR was capitalized or expensed.** In the per-PR detail, the **Reasoning** column summarizes each PR's classification on one line. Hover it for a preview, or select **See more** to expand a card with the **Decision** (Capitalized or Expensed), the work **Category**, and — when it applied — the **Customer evidence** finding (customer-reported, or no customer evidence). Select **See less** to collapse it. Reasoning that does not follow this pattern shows as plain text, and a dash means there is no reasoning for that PR.

### Settings that affect it

* [**Work categories**](/gk-insights/ai-adoption-settings#work-categories) (Settings → Categorization) — the categories PRs and commits are sorted into, and which of them count as CapEx (the **CapEx** and **Customer evidence** flags).
* **Manual override per pull request** — when the automatic classification is wrong, set the PR's **CapEx** value in a developer's expanded row, or expand the PR's row in [Data Explorer](/gk-insights/ai-adoption-data-explorer) and use **Override CapEx / OpEx** (**Auto**, **CapEx**, **OpEx**, or **Mixed**). Either way, the **Change CapEx / OpEx classification** dialog opens: enter a **Reason** and click **Save**. On this page, **Auto** is offered only for a PR that already has a manual override. Overrides work on GitHub and Bitbucket pull requests; direct commits keep their automatic classification.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Output Score](/gk-insights/ai-adoption-output-output-score) | Same shipped work, different aggregation. |

### How to use it

* **Reconcile monthly with finance.** Export the CSV at the end of each month. Hand it to your accounting team. They can trace each figure back to individual PRs. An item list's CSV also includes its classification history, with the reason for each override.
* **Report capitalization by project.** Switch the **CapEx / OpEx breakdown** card to **By project** when finance tracks capitalization per project. Link PRs to issues consistently so that less work lands in **No linked issue**.
* **Adjust the category mapping if your accounting requires it.** The defaults reflect US GAAP-style "new functionality is capitalizable, maintenance is not." If your jurisdiction or accounting standard is different, an admin can change which categories count as CapEx — or add categories of your own — in [Settings → Categorization](/gk-insights/ai-adoption-settings#work-categories).
* **Use manual overrides for edge cases.** A "refactor" that is really maintenance-flavored work should be overridden to **OpEx**. A "bug fix" that is actually a new feature flag launch can be the reverse.
* **Do not treat the auto-classification as final without review.** For high-dollar-value capitalization decisions, sample a few PRs per month and verify the auto-category is right.

### Limitations and gotchas

* **Category accuracy depends on the LLM classifier and on PR title and description quality.** A PR titled "fix" that is actually a feature gets miscategorized. Manual overrides exist for this case.
* **The split measures changed lines, not time.** Developers are not asked to log time, so the CapEx percentage is a share of shipped work, not of hours worked.
* **Does not account for non-shipping work.** Time spent in meetings, planning, design review, or on-call does not land in PRs or commits.
* **Jurisdiction matters.** US GAAP, IFRS, and country-specific standards have different rules for what is capitalizable.
* **Developers on several teams appear once per team.** When a developer belongs to more than one team, the grid lists them once under each team, so adding up team rows — or re-pivoting the CSV by team — counts that developer's work once per team. Organization-wide totals count it once.
* **Test-only work is Chore by default.** With the default categories, a PR that only changes tests is classified as Chore, so it counts as OpEx even when the tests cover a new feature. Tests that ship in the same PR as the feature take that PR's category.

### FAQ

**Q: Can finance trust these numbers for our audit?**
A: As a starting point, yes — the per-PR audit trail is the strongest feature. Have your accounting team sample and review the auto-categorization before booking, especially the first time, and correct the PRs it gets wrong with manual overrides.

**Q: We want to track CapEx by project, not by developer. Is that possible?**
A: Yes. On /insights/capex, the **By project** view of the **CapEx / OpEx breakdown** card groups merged PRs and direct commits by the issue tracker projects they link to, and the page's CSV export includes a **By project** section. Work with no linked issue is grouped in **No linked issue**. A PR or direct commit linked to several projects counts in each, with its changed lines split evenly across them, so the project totals count its lines once.

**Q: My PR is misclassified as CapEx but it's really maintenance. How do I fix it?**
A: On /insights/capex, expand the developer's row and set the PR's **CapEx** value to **OpEx**. Or, in [Data Explorer](/gk-insights/ai-adoption-data-explorer), open the **Pull Requests** tab, expand the PR's row, and set **Override CapEx / OpEx** to **OpEx**. In the **Change CapEx / OpEx classification** dialog, enter a **Reason** and click **Save**. The reason is kept in the item's **Classification history**. Overrides work on GitHub and Bitbucket pull requests only.
