---
title: Investigate a Slow Cycle Time in GitKraken Insights
description: Step-by-step triage guide for diagnosing and resolving slow cycle time in GitKraken Insights.
post_date: "2026-09-01 20:10:02"
post_excerpt: "Step-by-step triage guide for diagnosing and resolving slow cycle time in GitKraken Insights."
product: GitKraken Insights
content_type: how-to
audience: team-lead
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: amber
    card_description: Triage guide for cycle time bottlenecks
    card_icon: clock-pause
    nav_category: playbooks
    nav_label: Slow Cycle Time
    nav_order: 30
    page_type: content
    rank_math_description: "Step-by-step triage guide for diagnosing and resolving slow cycle time in GitKraken Insights."
---
<kbd>Last updated: December 2026</kbd>

> _Your team's [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) just crept past your tolerance. In about 30 minutes, go from "something's wrong" to "I know which lever to pull" with three views in GitKraken Insights._

## The problem

You opened /insights/teams or /insights/ai-impact, saw Cycle Time at 5+ days, and felt the familiar sinking feeling. The number is the symptom — the cause is something specific you can intervene on. Use these steps to find it.

## Where to look

Three views, in order:

### Step 1 — Phase breakdown (5 min)

Open the **Team Lead Insights** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Team Lead Insights** report, create it from the template: on the **All reports** page, select the arrow beside **Create new report**, then **Create** beside **Team Lead Insights** under **From template**, and **Create report**. See [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

Set the timeframe to the period that triggered the concern (typically the last 14 days).

Below the KPI cards, the **Cycle Time** chart splits Cycle Time into Coding, Pickup, and Review. If it shows another breakdown, set the card's **Totals / Trends** switch to **Trends**, open the card's **⋯** menu, choose **View**, and pick **By Phase**.

**Find the dominant phase.** Whichever phase is the biggest chunk of the stack is your starting point.

| Dominant phase | What it usually means |
| --- | --- |
| **Coding** | Either deep work (legit) or stalled work (problem). Cross-check with WIP and the developer-level System Metrics tab. |
| **Pickup** | Review queue is backed up because reviewers are overloaded or absent. Almost always the cause for teams over 3 days. |
| **Review** | PRs too big, or specs too thin. Check Review Cycles. |

If two phases are roughly tied, both need attention — but tackle the biggest one first.

### Step 2 — Trend (3 min)

Stay on the same chart, with its **Totals / Trends** switch on **Trends**. With **By Phase**, each phase shows as its own band over time.

**The question:** when did this start?

* If one phase has been climbing for 4+ weeks, you have a slow-drift problem (process drift, attrition, gradual scope creep). Address it as a process issue.
* If one phase spiked in the last 1–2 weeks, you have an acute problem (someone on PTO, a release embargo, a specific stalled PR). Address it tactically.

### Step 3 — Drill into the PRs (15 min)

Select a high point on the trend chart. The drill-down opens with every PR in that time bucket. Sort by **Total**, longest first.

**Look at the top 5–10 PRs.** Patterns to spot:

* **Same author repeatedly?** That developer either has a quality problem causing many cycles, or they are working on hard problems that take longer. Talk to them.
* **Same repo repeatedly?** That repo has a process problem — maybe a slow reviewer, maybe brittle CI, maybe an over-zealous required-reviewer policy.
* **High counts in the Cycles column on the slow PRs?** The PRs are too big or the spec was unclear. Look at PR descriptions and effort scores.
* **All slow PRs opened around the same time?** A reviewer was out or a release embargo hit. Often resolves itself.
* **One huge outlier PR that has been open for weeks?** That PR is the metric. Decide: merge it, split it, or close it.

## What to do

Pick **one** intervention from the most likely cause. Do not try to fix everything at once — you cannot tell what worked.

### If Pickup dominates

* **Establish a weekly review-clearing ritual.** Spend 15 minutes on Monday morning. Walk through the oldest open PRs in your repo or PR queue. Decide: ship, give a deadline, or close each one. This single habit fixes Pickup on most teams within 2–4 weeks.
* **Add a reviewer rotation.** If one developer is doing most of the reviewing, distribute it.
* **Set a Pickup SLO.** "PRs get first review within four business hours." Make it visible.

### If Review dominates

* **Right-size PRs.** Aim for PRs reviewable in 15 minutes. Check the Effort Score distribution on /insights/data-explorer: a team consistently at 0.7+ effort medians is over-batching.
* **Improve PR descriptions.** A clear "what / why / how to test" cuts review cycles. AI-assisted PR descriptions are a low-effort win.
* **Calibrate reviewers.** If one reviewer's PRs consistently get 2+ cycles, have the conversation — it is usually a habit, not a quality issue.

### If Coding dominates

* **Check WIP.** A team with a high Coding phase and high WIP is stalled, not deep-working. Help unstick or descope.
* **Cross-check with developer activity.** /insights/developers expanded detail shows recent activity. A developer with the high-Coding PR who has not committed in 4 days is stuck. Talk to them.
* **Consider AI-assisted scaffolding.** If developers are taking days on the boilerplate-heavy part of new work, AI can compress it.

## What to expect

A reasonable expectation, having intervened on the dominant phase:

* **Week 1:** Numbers may still be noisy. Do not read week 1 as a verdict.
* **Week 2–3:** The intervention either took or it did not. Pickup interventions show up fastest — usually 2 weeks before the average comes down. Review interventions take 4–6 weeks because they require behavior change.
* **Week 4:** If you do not see improvement, your hypothesis was wrong. Go back to Step 1 — what does the breakdown look like _now_? Sometimes the underlying problem has shifted.

## Common mistakes

* **Trying to fix all 3 phases at once.** You will not know what worked. One lever at a time.
* **Reading a single week.** Cycle Time has 2–3 week natural cycles. A bad week could be Christmas-week noise; a bad month is a signal.
* **Blaming individual developers.** The cycle time of a team is mostly the team's process, not its individuals. Process interventions work; finger-pointing does not.
* **Focusing on Total Cycle Time when one phase tells the story.** Always look at the breakdown.

## Related metric pages

* [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time)
* [Review Cycles](/gk-insights/ai-adoption-flow-review-cycles)
* [WIP](/gk-insights/ai-adoption-flow-wip)
* [First-Pass Rate](/gk-insights/ai-adoption-flow-first-pass-rate)
