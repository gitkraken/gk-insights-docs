---
title: GitKraken Insights Quickstart for Executives
description: "Turn four numbers from the Executive View in GitKraken Insights into a three-line monthly report on AI adoption, cycle time, and throughput."
post_date: "2026-09-01 20:10:02"
post_excerpt: "Turn four numbers from the Executive View in GitKraken Insights into a three-line monthly report on AI adoption, cycle time, and throughput."
product: GitKraken Insights
content_type: how-to
audience: executive
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: purple
    card_description: Four numbers and a story for your monthly report
    card_icon: briefcase
    nav_category: getting-started
    nav_label: For Executives
    nav_order: 20
    page_type: content
    rank_math_description: "Turn four numbers from the Executive View in GitKraken Insights into a three-line monthly report on AI adoption, cycle time, and throughput."
---
<kbd>Last updated: December 2026</kbd>

## For executives

Four numbers on the Executive View report in GitKraken Insights tell your AI adoption story: AI Adoption, AI-Assisted %, Cycle Time, and Throughput. Turn them into a three-line monthly report.

<figure>
  <img src="/wp-content/uploads/gki-executive-view-01-v8@2x.png" class="help-center-img img-bordered" alt="KPI cards for Cycle Time, Throughput, Deploy Freq, AI Adoption and AI-Assisted % in GitKraken Insights, above a Cycle Time chart comparing the current and previous period and a PR Volume by Dimension chart with bars for Platform, Payments, Growth and Mobile." />
  <figcaption>The Executive View report — KPI cards for cycle time, throughput, deploy frequency, AI adoption, and AI-assisted percentage, above the Cycle Time and PR Volume by Dimension charts.</figcaption>
</figure>

### The four numbers

Open the **Executive View** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Executive View** report, create one from the template:

1. On the **All reports** page, click the arrow beside **Create new report**.
2. Under **From template**, click **Create** beside **Executive View**.
3. Click **Create report**.

For the dialog's other options, see [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

Five KPI cards stretch across the top. The four that matter most:

#### 1. AI Adoption

Percent of your working developers, not counting those on PTO, with any AI tool usage in the selected period. This is your "how broadly is AI used here?" answer.

**Read it as:** a leading indicator. Adoption usually moves before output does.

**Healthy trajectory:** up and to the right, with the curve flattening as it approaches 100%. A flat or declining number deserves an investigation — usually it is onboarding, tooling friction, or a vocal skeptic on a team.

#### 2. AI-Assisted %

Percent of _changes_ (PRs + direct commits, weighted by lines changed) where the developer used AI in or around the change. Different from AI Adoption: a developer can use AI tools during the period (counts toward Adoption) without using them on a given change (does not count toward AI-Assisted).

> **How this is detected — and why it can read low.** AI-Assisted is inferred by _association_: a change counts when it carries an AI co-author trailer **or** the developer had AI activity within the [AI Correlation Window](/gk-insights/ai-adoption-settings#ai-to-commit-correlation-window) of the commit, or of one of the PR's commits. With GitHub Copilot connected, a change also counts when its author accepted or added Copilot code on the commit's UTC day. Teams whose developers use AI without the `Co-authored-by` trailer (or whose AI tool is not connected as a provider) will see AI-Assisted read lower than reality.

**Read it as:** a behavioral indicator. The closer this gets to AI Adoption, the more thoroughly AI is integrated into actual work.

#### 3. Cycle Time

Median time from work start to merge. The start follows the [Cycle Time Start Signal](/gk-insights/ai-adoption-settings#cycle-time-start-signal) setting. The single best operational health metric in the dashboard.

**Read it as:** a trailing indicator of flow. If cycle time creeps up, look at WIP and review-cycle counts.

#### 4. Throughput

Merged PRs plus direct commits per week, normalized per active developer. Direct commits count only while [**Count direct commits in PRs / Dev / Week**](/gk-insights/ai-adoption-settings#count-direct-commits-in-prs-dev-week) is on in Settings → General, which is the default. With it off, the card counts merged PRs only and reads **Count of merged PRs per dev per week**. The card's sparkline plots the team's total of what the card counts in each period of the selected granularity. With **Filters** → **Linked to an issue** on, the card counts only merged PRs linked to an issue and reads **Count of merged PRs linked to an issue per dev per week**; see [Set the scope first](/gk-insights/ai-adoption-first-dashboard#set-the-scope-first).

**Read it as:** volume of shipped work. Read alongside Output Score (effort-weighted) — Throughput is "how many things"; Output Score is "how much stuff."

The fifth card, **Deploy Freq**, counts releases across the selected period, with the weekly rate underneath. Click the count to list every release in the period. See [Deployment Frequency](/gk-insights/ai-adoption-dora-deployment-frequency).

### How to read the trend lines

Below the KPI cards, the report shows Cycle Time, PR Volume, Deploy Frequency, and Customer Bugs charts, followed by the **Agent Adoption** card and the **Team Rankings** table. The Customer Bugs chart needs a connected issue tracker with defect detection. The team rankings include a **CFR Bugs** column: the distinct customer-reported bugs attributed to each team's releases in the period. Teams without releases in the period show a dash, and every team does until a bug tracker is configured. When more than one bug definition is set up, a picker on the Customer Bugs chart narrows it to one definition; **All definitions** is the default.

The single most useful reading pattern: **look at adoption trend and cycle time trend together.**

* Adoption ↑ and Cycle Time ↓ → AI is delivering. This is the story you want to tell.
* Adoption ↑ and Cycle Time flat → AI use is increasing but flow has not caught up. Usually a review-bottleneck issue.
* Adoption flat and Cycle Time ↑ → Operational drag. Investigate WIP, headcount, scope.
* Adoption ↓ and Cycle Time ↑ → Compound problem. Likely a morale or attrition signal — talk to your engineering leaders.

### What to put in your monthly report

Three lines, in this order:

1. **The headline.** "AI adoption climbed from 62% to 71% this month, while cycle time dropped from 4.1 to 3.4 days."
2. **The story.** Why it moved. Did you ship a training? Did a new team onboard? Did you launch Codex alongside Claude?
3. **The next bet.** What you are going to push on next month. "Next month we are focused on the Platform team — currently 40% Emerging, target 70% Explorer+."

The dashboard's job is to give you the first two. The third one is your call.

### What _not_ to do with the dashboard

* **Do not show individual developer scores in your monthly report.** It will get someone fired by a different chain of command than the dashboard was designed for. Aggregate by team or by tier mix instead.
* **Do not read a single week.** Engineering work has natural cycles of 2 to 4 weeks. Read trends, not weeks.
* **Do not quote ROI to the dollar.** The [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift) number is a directional estimate. Use it for order-of-magnitude statements ("low single-digit millions in annualized productivity gain"), not for finance.

### Where to drill further

If you want one more level of detail:

* **For "is AI actually paying off?"** → [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift)
* **For "where are we slow?"** → **AI Impact** (`/insights/ai-impact`), for the Cycle Time phase breakdown
* **For "which team needs attention?"** → **By Team** (`/insights/teams`)
