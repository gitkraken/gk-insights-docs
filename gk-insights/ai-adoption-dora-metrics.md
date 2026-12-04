---
title: DORA & Quality Metrics in the AI Adoption Dashboard
description: Learn about DORA & Quality metrics in the GitKraken Insights AI Adoption dashboard, including Deployment Frequency, Lead Time for Changes, Change Failure Rate (CFR), and Mean Time to Recovery (MTTR).
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
integrations: [GitHub, GitHub Enterprise Server, GitLab, GitLab Self-Managed, Bitbucket, Azure DevOps, Azure DevOps Server, Jira Cloud]
status: GA
taxonomy:
    category: gk-insights
---
<kbd>Last updated: December 2026</kbd>

> **Note:** This page covers the **DORA & Quality** family of the AI Adoption dashboard. For DORA metrics on the classic Insights dashboards — Deploy Frequency, Change Lead Time, Mean Time to Repair/Recover, and Defect Rate, which use different definitions and calculation logic — see [DORA Metrics](/gk-insights/gk-insights-dora-metrics).

The DORA & Quality family measures delivery speed and stability with the four industry-standard DORA metrics — Deployment Frequency, Lead Time for Changes, Change Failure Rate, and Mean Time to Recovery — plus the customer-bug volume that powers CFR and MTTR.

DORA emerged from the DevOps Research & Assessment program at Google and is the common language for engineering delivery health at the leadership level. When you present to a CTO, a board, or an external stakeholder, these are the metrics they already know.

---

## The four DORA metrics

| Metric | Bucket | What it captures |
| --- | --- | --- |
| [**Deployment Frequency**](#deployment-frequency) | Velocity | How often you ship to production. |
| [**Lead Time for Changes**](#lead-time-for-changes) | Velocity | How long it takes from when work on a change starts to that change reaching production. |
| [**Change Failure Rate (CFR)**](#change-failure-rate-cfr) | Stability | What percent of releases produce a customer-reported bug. |
| [**Mean Time to Recovery (MTTR)**](#mean-time-to-recovery-mttr) | Stability | How long it takes to recover from a production incident. MTTR is not shown on the standard Insights pages. |

DORA splits these into two velocity metrics and two stability metrics. A high-performing team scores well on **both** sides — fast and reliable. A team that is fast but unreliable, or reliable but slow, has unfinished work to do.

---

## How DORA in this dashboard differs from the original framing

GitKraken Insights adapts the original DORA definitions in these ways:

* **Deployment Frequency** counts release events per window, using each repo's configured [release signal](#release-signals-by-provider). You need release detection configured for each repo — without it, the metric shows an empty state.
* **Lead Time** measures from _work start_ to _delivering release_. The **Cycle Time Start Signal** setting decides when work starts, for Lead Time and Cycle Time alike. While it is not set, Lead Time starts at the first commit, not at issue creation. An admin can choose **In progress** to start the clock when the linked issue moves to in progress, if that comes before the first commit.
* **CFR** is the rate of _releases that produced a customer-reported bug_, not the rate of all bugs. The signal is the customer bugs from your connected issue tracker — Jira, Linear, YouTrack, Azure Boards, or ClickUp — identified by that connection's defect detection. Internal bugs caught in QA do not count, so CFR reflects only bugs that shipped and reached customers.
* **MTTR** measures median hours from a customer bug being opened to resolved. It uses the same customer bugs from your connected issue tracker as CFR. MTTR is not shown on the standard Insights pages.

---

## Read this family

The classic DORA reading pattern:

1. **Start with the velocity pair.** Are you shipping often enough? Is Lead Time stable or drifting?
2. **Then the stability pair.** Is CFR creeping? Are recovery times stable?
3. **The interesting question is usually how they trade off.** A team where Deployment Frequency just doubled but CFR also doubled has not actually improved delivery. A team where Deployment Frequency doubled while CFR stayed flat has — that's the real win.

For AI adoption analysis, DORA is the metric set most likely to show "AI is paying off" at a board-level credible scale. Healthy AI rollouts trend Deployment Frequency ↑, Lead Time ↓, CFR flat or ↓, MTTR flat or ↓.

If Deployment Frequency rises while CFR also rises, AI is enabling faster but worse shipping — a known anti-pattern that needs investigation.

---

## Where this family shows up

* **/insights/board-metrics** — Deployment Frequency, Change Lead Time, and CFR in one leadership view. See [Board Metrics page](#board-metrics-page).
* **/insights/throughput-quality** — the Customer Bugs & Change Failure Rate card and the Customer Bugs breakdown card.
* **/insights/ai-impact** — Customer Bugs by AI Tier.
* **/insights/executive** — Deployment Frequency and CFR as hero trend lines.

---

## Board Metrics page

Board Metrics (**Reporting → Board Metrics** in the sidebar, `/insights/board-metrics`) collects engineering health indicators for leadership reporting on one page. Set **Timeframe**, **Granularity**, and **Filters** (including **Team**) at the top, or select **Export CSV** to download the figures. **Filters** → **Linked to an issue** counts only pull requests linked to an issue and leaves direct commits out; see [Set the scope first](/gk-insights/ai-adoption-getting-started#set-the-scope-first).

The KPI tiles across the top show **Cycle Time**, **Change Lead Time**, **Deployment Frequency**, **CFR** (with "N failed / M releases"), **Agent Adoption**, and **PRs / Dev / Week**, each against the previous period. Several tiles open the data behind them: select the **Deployment Frequency** value to list every release in the period, the **CFR** value to list the failed releases, or the **Agent Adoption** subtitle to list the developers actively using AI.

The charts below show:

* **Cycle Time** — median cycle time, summing the coding, pickup, and review phases. The header shows the median and the PR count; select the PR count, or a point on the chart, to open the PRs behind it. A previous-period point opens that period's PRs.
* **Deployment Frequency** — production releases per week, against the previous period. Select a week's bar to list its releases, or a **Previous Period** bar to list the releases of the matching earlier week.
* **Customer Bugs & Change Failure Rate** — the change failure rate with failed and total releases, then Customer Bugs by Priority (Highest, High, Medium, Low, and Other). On Board Metrics this card always shows all defect definitions, so it matches the CFR tile. Select the rate to see the failed releases and the customer bugs behind each, or a priority count to see those bugs.
* **Avg Changes / Developer** — average merged PRs plus direct commits per active developer per week, compared against the previous period. With **Linked to an issue** on, it counts only merged PRs linked to an issue. Select the merged and direct count in the header, or a bar, to open the changes behind it.
* **Agent Adoption** — how many developers fall in each AI tier. Select a tier to open **Developers by adoption tier**, which lists the developers in that tier and links on to By Developer.
* **Change Lead Time** — the full-width chart at the bottom of the page. It shows the median time from a change's work start to the release that delivered it. Select a point to see the changes behind it, with each change's merge and release dates and lead time. When Cycle Time Unit of Work is set to **Issue**, a point opens the releases behind it instead.

MTTR is not on Board Metrics.

<figure>
  <img src="/wp-content/uploads/gki-board-metrics-page-01-v5@2x.png" class="help-center-img img-bordered" alt="The Board Metrics page in GitKraken Insights with Timeframe, Granularity and Filters controls and Export CSV, KPI tiles for Cycle Time, Change Lead Time, Deployment Frequency, CFR (7.8%, 5 failed / 64 releases), Agent Adoption and PRs / Dev / Week, the Cycle Time and Deployment Frequency charts side by side, then the Customer Bugs & Change Failure Rate card, the Avg Changes / Developer chart and an Agent Adoption card splitting developers into 5 Power User and 5 Regular, and a full-width Change Lead Time chart at the bottom with a dashed alert threshold line" />
  <figcaption>Board Metrics — KPI tiles, then the Cycle Time, Deployment Frequency, Customer Bugs & Change Failure Rate, Avg Changes / Developer, and Agent Adoption charts, with Change Lead Time at the bottom.</figcaption>
</figure>

---

## Required integrations

* **CFR & MTTR** require defect detection on a connected issue tracker (Jira, Linear, YouTrack, Azure Boards, or ClickUp): select **Enable defect detection** on the connection and choose how to **Match by**. Without it, both metrics show an empty state. See [Configure Change Failure Rate (CFR)](/gk-insights/ai-adoption-connect-your-data#configure-change-failure-rate-cfr).
* **Lead Time and Deployment Frequency** require tracked releases for each repo. Without them, both metrics show an empty state. Releases come from either source:
  * release detection, a release signal set per repo in **Settings → Releases** (see [Release signals by provider](#release-signals-by-provider))
  * releases you push with the [Manual Releases API](/gk-insights/ai-adoption-manual-releases-api)

---

## Deployment Frequency

> _How often your team ships to production. One of the two DORA velocity metrics._

**Family:** DORA & Quality · **Cadence:** Per window, per team or org · **Where it appears:** /insights/board-metrics, /insights/executive

### At a glance

Deployment Frequency is "how often does new code reach production?" It is the simplest of the DORA metrics and the one most teams already track informally. The dashboard counts deployments as _release events_ per window — whatever [release signal](#release-signals-by-provider) is set for each repo (a published release, a Git tag, a CI/pipeline run, a deployment, or a release-branch merge), plus any releases pushed with the Manual Releases API.

The metric is most useful as a trend line and as a cohort comparison (team A vs. team B), not as an absolute target. "Three deploys per week" does not mean much without context.

### Formula

```
Deployment Frequency = count(releases in window) / time-unit

  where a release = the configured release signal for the repo
                    (published release, Git tag, CI/pipeline run,
                    deployment, or release-branch merge)
```

Expressed as deploys per day, week, or month depending on cadence and team activity.

### How GitKraken Insights calculates it

**Source.** Insights counts the release events it detects for each repo. A repo must have release detection configured for its deployments to appear; without it the metric shows an empty state for that repo.

**What counts as a release.** A tagged release, a GitHub Release, any other release event Insights captures for the repo, or a release pushed to Insights with the Manual Releases API. Pre-releases are excluded.

**Aggregation.** For a team, Insights counts every release credited to that team. A release can be credited to more than one team, so per-team counts can add up to more than the organization total. Repository counts do not overlap. For an org, Insights counts each release across all repos in the filter once.

### Release signals by provider

Release detection is set per repository in **Settings → Releases**. Leave it on **Auto-detect** or pick a signal:

| Provider | Signals |
| --- | --- |
| **GitHub** | GitHub releases · Git tags · Workflow file (e.g. `cd.yaml`) · Release branch merge |
| **Azure DevOps** | Git tags · Azure pipeline (a pipeline definition) · Release branch merge |
| **GitLab** | GitLab releases · Git tags · GitLab job (the job that deploys) · GitLab pipeline (a pipeline name) · Release branch merge |
| **Bitbucket Cloud** | Git tags · Bitbucket Pipelines · Bitbucket Deployments (Production) · Release branch merge |
| **Bitbucket Data Center** | Git tags · Release branch merge |

- For **Workflow file**, **Azure pipeline**, **GitLab job**, and **GitLab pipeline**, pick one of the repository's CI workflows, jobs, or pipelines from the list, or type a name. A GitLab pipeline only has a name when `.gitlab-ci.yml` sets `workflow:name`. If yours does not, choose **GitLab job** and enter the name of the job that deploys.
- **Bitbucket Pipelines** and **Bitbucket Deployments (Production)** need no workflow entry. Pipelines counts every successful run on the default branch; Deployments (Production) counts every successful deployment to a Production-type environment.
- **Git tags** can be narrowed with an optional tag pattern. **Release branch merge** needs a base branch and is set one repo at a time.
- **Branch pattern (regex)** optionally narrows **Release branch merge** to merges whose source branch matches a case-sensitive regular expression, not a wildcard. The pattern matches anywhere in the branch name unless you anchor it with `^` and `$`, for example `^release/[0-9]+\.[0-9]+\.[0-9]+$`. If a pattern looks like a wildcard or is not anchored, the field warns you and offers a corrected pattern.
- After you change release detection, new matches are counted on the next sync.
- **Skip** turns off release detection for a repo — its deployments do not count toward Deployment Frequency, Lead Time, or CFR.

### Why it matters

Industry research (DORA's annual State of DevOps report) consistently shows that **higher deployment frequency correlates with better outcomes** — including lower CFR and faster MTTR. Counter-intuitively: teams that deploy more often have fewer outages, because each deploy is smaller and easier to debug.

For AI adoption analysis, Deployment Frequency is the headline velocity metric. AI tools enable smaller, more frequent PRs; teams successfully integrating AI typically see Deployment Frequency climb 30–80% within 6 months of rollout.

### How to read it

DORA's reference bands for Deployment Frequency:

| Band | Pattern |
| --- | --- |
| **Elite** | Multiple deploys per day |
| **High** | Between once per day and once per week |
| **Medium** | Between once per week and once per month |
| **Low** | Less than once per month |

These bands are industry benchmarks, not GitKraken Insights defaults. They translate roughly to: mature SaaS / web teams usually run High or Elite; enterprise teams with release embargoes usually run Medium; regulated or compliance-heavy teams (finance, healthcare) often run Low by design.

Read the trend, not the band. A team that moved from Medium to High in six months is a success story even if it is not Elite.

### Where it appears

* **/insights/board-metrics** — primary surface for DORA. The Deployment Frequency tile and chart, against the previous period. Select the tile's value to list every release in the period. Select a week's bar to list its releases, or a **Previous Period** bar to list the releases of the matching earlier week.
* **/insights/executive** — the Deploy Frequency card, by team or repository as bars, or as a trend line. Select the card's value to list every release in the period, or select a bar or a point on the overall trend line to see the releases behind it. While the previous period is showing, select a **Previous Period** point to list that earlier period's releases.
* **Release list** — the drill-down shows each release's **Repo**, **Triggering rule** (the release type, with the source and workflow name that detected it), **Deployed at** time, and **Tag / Branch**.

### Settings that affect it

* **Release detection** — repo-level configuration in **Settings → Releases**. Your admin sets a [release signal](#release-signals-by-provider) (or leaves Auto-detect) for each repo you want to track; the options depend on the git provider.
* **[Manual Releases API](/gk-insights/ai-adoption-manual-releases-api)** — for deployments Insights cannot detect, your admin can push releases directly with an API key. Manual releases count toward Deployment Frequency alongside detected ones.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Lead Time for Changes](#lead-time-for-changes) | The other DORA velocity metric. Velocity = "fast and often" needs both. |
| [CFR](#change-failure-rate-cfr) | Stability counterweight. High Deployment Frequency with low CFR is the goal. |
| [Throughput](/gk-insights/ai-adoption-output-metrics#throughput) | The merged-PR count metric. Often correlated with Deployment Frequency but measures merges, not releases. |

### How to improve it

* **Smaller PRs, more often.** The single most effective intervention. Cuts Cycle Time, raises Deployment Frequency, and usually drops CFR all at once.
* **Continuous delivery, not weekly releases.** If your team batches deploys to a weekly cadence, you're capping Deployment Frequency artificially. Moving to continuous delivery (merge → deploy automatically) raises Deployment Frequency 5–10×.
* **Automate the deploy.** Manual deploy gates are the most common Deployment Frequency limiter. Automated CI/CD with merge-gated tests is the standard answer.
* **Embed AI into the small-PR workflow.** AI-assisted shipping for routine work (lint fixes, docs, test additions) frees reviewer bandwidth for substantive PRs and raises overall flow.

### Limitations and gotchas

* **Counts all releases equally.** A 0.1-effort dependency-bump release and a 0.9-effort feature release both count as 1. The count tells you flow cadence, not impact — pair with Output Score.
* **Empty if releases are not configured.** A repo without release detection contributes nothing to Deployment Frequency. The fix is configuration, not data.
* **Release cadence reflects your release workflow.** Some teams tag releases monthly even though they deploy daily, and the metric then under-counts the real deploy cadence. The metric reflects what the data says is happening, not what you informally think of as a "deploy."
* **DORA bands do not mean "must reach Elite."** Elite requires architectural and process investments that may not be cost-justified for your team. High is a strong target for most product engineering orgs.

### FAQ

**Q: We deploy on merge automatically. Will every merge show as a release?**
A: Only if each deploy also produces a release artifact Insights can read. If your pipeline auto-tags every deploy, yes. If it deploys without tagging, no — work with your admin to wire up release detection, or to push each deploy to Insights with the [Manual Releases API](/gk-insights/ai-adoption-manual-releases-api).

**Q: A revert is a deploy. Does that count?**
A: Yes — the revert ships and is captured as a release event. Some teams find this over-counts; the metric keeps it because reverts genuinely are deploys (they go through the same pipeline).

**Q: How do I see deploys per team?**
A: Apply a team filter on /insights/board-metrics, or set the team scope on /insights/executive.

---

## Lead Time for Changes

> _Hours from when work on a change starts to the release that delivered it to production. The other DORA velocity metric._

**Family:** DORA & Quality · **Cadence:** Per PR, aggregated for views · **Where it appears:** /insights/board-metrics, /insights/ai-impact

### At a glance

Lead Time for Changes is "how long does it take a change to go from first keystroke to live in production?" It is the end-to-end sibling of [Cycle Time](/gk-insights/ai-adoption-flow-metrics#cycle-time). Cycle Time stops at merge; Lead Time keeps counting until the change is actually in production.

It is the DORA metric most often confused with Cycle Time. The difference matters: shipping fast (low Cycle Time) without actually deploying (high Lead Time) is the classic "engineering ships, ops sits on it" anti-pattern.

### Formula

```
Lead Time (hours) = release time − work start  (clamped at 0)

  release    = the release that delivered the PR's change to production
  work start = set by the Cycle Time Start Signal setting
               (the first commit while the setting is not set)
```

### How GitKraken Insights calculates it

**The PR-to-release match.** For each merged PR, GitKraken Insights finds the release on the same repo that delivered it to production. Pre-releases do not count. A PR that has merged but is not released yet has no Lead Time until that release happens.

**Lead Time per PR.** Once the delivering release is identified, Lead Time is the hours between work start and the release, clamped at 0. The **Cycle Time Start Signal** setting decides when work starts, for Lead Time and Cycle Time alike. While the setting is not set, Lead Time starts at the PR's first commit.

**Issues instead of PRs.** When an admin sets **Cycle Time Unit of Work** to **Issue**, the headline Lead Time times each resolved issue across its linked PRs, ending when the last of those PRs is released. Breakdowns and drill-downs still use pull requests.

**Aggregation.** Median across merged PRs delivered in the window, leaving out drafts and PRs by excluded developers (most bot accounts are excluded automatically).

**Release detection required.** If a repo has no release events, its PRs have no delivering release and therefore no Lead Time. The metric shows an empty state for those repos. Lead Time is not silently substituted with Cycle Time.

### Why it matters

Lead Time is the truer end-to-end measure of "how fast can my team get a fix or a feature to customers?" Cycle Time is what your engineering team feels (PR → merge); Lead Time is what your customers feel (idea → in their hands).

A team that is fast on Cycle Time but slow on Lead Time usually has one of three blockers:

1. **Release embargo.** Engineering merges continuously; ops releases weekly.
2. **Staging gate.** PRs sit in staging waiting for QA sign-off.
3. **Compliance review.** Changes need to pass a security or compliance review before deployment.

Each of those has its own fix. Lead Time surfaces which one is your dominant constraint.

### How to read it

DORA bands for Lead Time:

| Band | Pattern |
| --- | --- |
| **Elite** | Less than 1 day |
| **High** | 1 day to 1 week |
| **Medium** | 1 week to 1 month |
| **Low** | More than 1 month |

For most product engineering teams, High is the target. Elite requires fully automated CI/CD with no human deploy gates.

### Where it appears

* **/insights/board-metrics** — the Change Lead Time tile and chart. Select a point on the chart to see the changes behind that period's median, with each change's title and PR, repo, first commit, merge and release dates, and lead time. A change merged in the period but not yet released carries a **Not released** badge and is not part of the median. When Cycle Time Unit of Work is set to **Issue**, a point opens the releases delivered in that period instead.
* **/insights/ai-impact** — the **Lead time** column in the pull request list that opens from the **Changes Volume by AI Tier** chart.

### Settings that affect it

* **Release detection** (repo-level). Required for Lead Time to compute. Without it the metric shows an empty state.
* **Cycle Time Start Signal** (Settings → General) — when the clock starts for Lead Time and Cycle Time: In progress, First commit, or Created. While it is not set, Lead Time starts at the first commit.
* **Cycle Time Unit of Work** (Settings → General) — whether the headline Lead Time times each pull request (the default) or each resolved issue.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Cycle Time](/gk-insights/ai-adoption-flow-metrics#cycle-time) | The work-start-to-merge portion. Lead Time extends to the delivering release. |
| [Deployment Frequency](#deployment-frequency) | The other DORA velocity metric. |

### How to improve it

* **Eliminate the deploy gate.** If your team has a manual release step between merge and deploy, automate it. Lead Time will halve or better immediately.
* **Smaller PRs.** Same root-cause fix as Cycle Time. Less to test, less to coordinate, less to QA-block.
* **Decouple deploy from release.** Feature flags let you deploy code without releasing the feature. Lead Time becomes deploy time, not release time.

### Limitations and gotchas

* **Release detection required.** Repos without release events contribute nothing to Lead Time. The fix is configuration, not data.
* **Monorepo over-attribution.** When one repo holds multiple services and one service's release ships, that release is attributed to PRs touching _any_ service in the repo. The median reduces the effect, but Insights cannot attribute a release to one service.
* **Release branch and hotfix attribution.** A release cut from a commit older than the merge can attach to the PR retroactively. This is expected behavior, not a bug.
* **Recent periods can read low.** Changes that are slow to release have not been delivered yet, so the most recent periods may understate the median until those releases happen.

### FAQ

**Q: Is Lead Time the same as the time from a Jira issue being opened to a deploy?**
A: Not by default. While the Cycle Time Start Signal setting is not set, Lead Time starts at the first commit. An admin can set the start signal to **In progress** (the earlier of the first commit and the linked issue moving to in progress) or **Created** (when the PR or issue was created).

**Q: We deploy on merge. Is Lead Time useless for us?**
A: It is close to Cycle Time plus a small deploy-pipeline interval. The two are still meaningfully different — Lead Time captures any non-zero deploy time that Cycle Time misses.

---

## Change Failure Rate (CFR)

> _The percent of releases that produce a customer-reported bug. The DORA stability metric._

**Family:** DORA & Quality · **Cadence:** Per window, per team or org · **Where it appears:** Throughput & Quality, Board Metrics, Team Lead Insights, Executive View (AI Impact shows the related **Customer Bugs by AI Tier** chart, not CFR)

### At a glance

CFR is "what percent of our deploys cause customer pain?" High CFR means shipping is causing more problems than it's solving. Low CFR means you are shipping reliably. It is the stability counterweight to Deployment Frequency — together they tell the most credible story about whether your engineering organization is healthy.

The dashboard counts the customer bugs in your connected issue tracker — Jira, Linear, YouTrack, Azure Boards, or ClickUp — that the connection's defect detection identifies (for Jira, for example, a "Customer Bug = Yes" field). Internal bugs caught in QA do not count toward CFR. This is deliberate — CFR focuses on what hit customers, not what your QA caught.

### Formula

```
CFR = count(releases with ≥1 customer bug) / count(releases in window) × 100%

  where customer bug = a tracker issue that defect detection
                       identifies as a customer bug
```

### How GitKraken Insights calculates it

**Customer bugs.** GitKraken Insights reads issues from each connected tracker that has defect detection turned on — Jira, Linear, YouTrack, Azure Boards, or ClickUp — and keeps the ones that match the connection's defect rules. It keeps each bug's priority, assignee, and created and resolved times. One tracker with defect detection is enough for CFR.

**The integration requires defect detection.** On the tracker connection in **Settings → Data Connections**, select **Enable defect detection** and choose how to **Match by**. Without it, CFR is not measured: the CFR cards show "Change Failure Rate isn't measured yet" and a **Configure defect detection** button that opens that connection's defect-detection settings.

**Matching bugs to releases.** A release counts as failed when a customer bug is matched to it, within the selected period:

* **Bugs linked to a fix.** When a bug is linked to a pull request opened after the bug was filed, the bug fails, in each repo of those pull requests, the release that shipped before the bug was filed (and before that repo's next release). It counts against that release's team, whoever the bug is assigned to.
* **Other bugs.** A bug with no linked pull request fails one release: its team's most recent release, in any of the team's repos, made before the bug was filed. The same applies to a linked bug when its pull requests' repos had no release before it in the period.

**Priority.** Customer bugs are grouped by priority as Highest, High, Medium, and Low, plus Other for priorities that do not map to those four. Priority names other than the standard ones (for example, "Critical (P1)") are placed in these bands by their order in your tracker's priority scheme, most severe first. The **Customer Bugs & Change Failure Rate** card counts the same bugs that make releases fail, so its priority counts add up to the bugs behind the failed releases.

**Aggregation.** CFR is failing releases ÷ total releases over the window, expressed as a percent. Teams share releases, and a bug linked to fixes in several repos can fail a release on more than one team, so per-team release and bug counts do not add up to the organization total.

### Why it matters

CFR is the metric most likely to _contradict_ a happy story you are telling about velocity. A team that just doubled Deployment Frequency without watching CFR may be celebrating something that is actively making customers angry.

For AI adoption specifically, CFR is the metric to watch alongside Deployment Frequency. AI enables faster shipping; the question is whether it enables faster _and reliable_ shipping or just faster shipping.

### How to read it

DORA bands for CFR:

| Band | CFR | Pattern |
| --- | --- | --- |
| **Elite** | 0% to 5% | Very few deploys produce customer-reported bugs |
| **High** | 5% to 10% | Solid stability, occasional incidents |
| **Medium** | 10% to 15% | Routine bugs — investigate why |
| **Low** | > 15% | Quality problem — slow down or strengthen review |

A rising CFR trend is more concerning than a high baseline. Some teams have a legitimately higher baseline CFR (new product areas, experimental features) and that is fine — the question is whether it is trending up or down.

### Where it appears

* **Throughput & Quality** — primary surface. The **Customer Bugs & Change Failure Rate** card shows the rate with "N failed / M releases", then **Customer Bugs by Priority**: Highest, High, Medium, Low, and Other counts above a trend stacked by priority, with the previous period alongside. Use the legend under the counts to turn priorities on or off in the trend. The **Customer Bugs by** breakdown card groups bugs by Team, Department, Business Unit, Priority, or Assignee, as bars or trend lines.
* **Board Metrics** — the CFR tile, plus the same Customer Bugs & Change Failure Rate card, always for all definitions.
* **Team Lead Insights** — CFR in the KPI strip.
* **Executive View** — the Customer Bugs chart with its CFR readout, as a stability indicator. When a bug tracker is configured, the team rankings add a **CFR Bugs** column: the distinct customer bugs attributed to each team's releases in the period, with a dash for teams that had no releases.
* **AI Impact** — Customer Bugs by AI Tier.
* **Failed releases drill-down** — select the CFR value on the Customer Bugs & Change Failure Rate card, the Board Metrics CFR tile, the Executive View readout, or the Team Lead Insights KPI strip to open **Change Failure Rate — Failed releases**: each failed release's repo, team, release date, and bug count. Expand a release to see the customer bugs that failed it. Select a priority count to see the bugs in that priority instead.
* **Customer bug list** — on the **Customer Bugs by** card and the Customer Bugs chart, select a bar or a trend point to list the bugs behind it, with each bug's key, title, severity, team, created date, and release. Bars open a list when the card groups by Team, Department, Business Unit, or Priority, not Assignee. Bugs that could not be matched to a team appear under **Unknown**.

When an issue tracker project (a Jira project or ClickUp space, for example) is assigned to a team, every customer bug from that project belongs to that team, whoever the bug is assigned to. Outside those projects, a bug whose assignee does not match a developer has no team. CFR counts it only when it is linked to a fix or a repo not assigned to any team released before it. Otherwise the CFR readouts (the Customer Bugs & Change Failure Rate card, the Board Metrics tile, the Executive View readout, and the Team Lead Insights KPI strip) show a note such as "3 bugs not attributed to a team".

When more than one defect rule is set up, a **Definition** picker on the Throughput & Quality bug cards and the Customer Bugs chart narrows them to one rule; **All definitions** is the default. Board Metrics always shows all definitions.

<figure>
  <img src="/wp-content/uploads/gki-cfr-customer-bugs-card-01-v5@2x.png" class="help-center-img img-bordered" alt="The Customer Bugs & Change Failure Rate card in GitKraken Insights: a Change Failure Rate section reading 7.8% with 5 failed / 64 releases, and a Customer Bugs by Priority section with Highest 2, High 9, Medium 9, Low 3 and Other 0 pills above weekly stacked bars of bugs by priority from Jun 1 to Jun 22, each beside a grey previous-period bar, crossed by a Claude Code rolled out to Mobile annotation, with a Highest, High, Medium, Low and Other legend below" />
  <figcaption>The Customer Bugs & Change Failure Rate card — the rate with failed and total releases, then the same bugs by priority. The gray bar to the left of each week's stack is the previous period.</figcaption>
</figure>

### Settings that affect it

* **Enable defect detection** and **Match by** (Settings → Data Connections → the tracker connection) — how the connection identifies customer bugs; for Jira, for example, a custom field such as "Customer Bug = Yes." Required for CFR to populate at all. Select **Add defect rule** to add up to five named rules per connection, each with its own **Match by**. Name each rule so you can tell them apart in the **Definition** picker; two rules cannot match exactly the same issues. Changing **Enable defect detection** or **Match by** recalculates that connection's Change Failure Rate history, so past figures can change.
* **More than one defect source** — each tracker connection, and each Jira instance, has its own defect rules.
* **Release tracking** (Settings → Releases, or the Manual Releases API) — CFR is failing releases ÷ total releases, so it needs releases to divide by.
* **Issue tracker projects** (Settings → Teams → edit a team) — bugs from a project assigned to a team belong to that team, whoever they are assigned to, in the **Customer Bugs by Team** breakdown and when a bug with no linked pull request is matched to its team's release. A bug linked to a fix counts against the release of the fix's repo instead. A project belongs to one team at a time.
* **Bugs with no team** — outside an assigned project, a customer bug whose assignee GitKraken Insights cannot match to a roster developer has no team. It still counts when it is linked to a fix (see **Matching bugs to releases**) or when a repo not assigned to any team released before it. Otherwise CFR leaves it out, and the CFR readouts show how many with "N bugs not attributed to a team". **Status** on the Jira connection (Settings → Data Connections) shows the number of unmatched assignees. To count them, assign their project to a team, or map the assignees to developers under **Unmatched names** in Settings → Developers.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Deployment Frequency](#deployment-frequency) | The DORA velocity pair. CFR is the stability counterweight. |
| [MTTR](#mean-time-to-recovery-mttr) | The other stability metric — how fast you recover when CFR strikes. |
| [First-Pass Rate](/gk-insights/ai-adoption-flow-metrics#first-pass-rate) | High First-Pass + rising CFR = rubber-stamping risk. |
| [AI Tier](/gk-insights/ai-adoption-agentic-metrics#ai-tier) | The Customer Bugs by AI Tier chart on AI Impact shows whether AI adoption changes stability. |

### How to improve it

* **Increase test coverage on high-risk code paths.** Code Climate, coverage tools, and other quality tools live alongside Insights, not inside it — but the rising CFR signal is what should send you there.
* **Slow down on high-risk changes.** A team whose CFR is rising should not be sprinting — they should be tightening review on architecturally sensitive PRs.
* **Investigate the bug → PR mapping.** The Customer Bugs by Team, Priority, or Assignee breakdown on Throughput & Quality shows where the bugs cluster. Select a Team or Priority bar to list its bugs and the release each one failed, then open them in your tracker and walk through them. Are they hitting one repo? One team? One developer's PRs? Patterns tell you where to intervene.
* **Pair CFR with First-Pass Rate.** If both are high, your reviews are not catching real problems. Calibrate reviewer expectations.
* **Do not trade velocity for stability blindly.** A team with elite Deployment Frequency and elite CFR is the goal — not high stability through low velocity.

### Limitations and gotchas

* **Supported trackers.** CFR reads customer bugs from Jira, Linear, YouTrack, Azure Boards (Azure DevOps with work-item sync on), or ClickUp, whichever you have connected and set up to identify defects. Organizations that track customer bugs elsewhere cannot populate CFR.
* **Depends on tracker workflow discipline.** If your team marks customer bugs inconsistently, CFR is noisy. The fix is upstream — get your tracker workflow consistent.
* **No automatic severity assessment.** Priority comes from your tracker directly. If your assignees set priority inconsistently (everyone's bug is "High"), the priority breakdown is misleading.
* **Customer-only.** Internal bugs caught in QA do not count. This is deliberate — but it means CFR does not measure all quality, just user-visible quality.
* **Lagging by issue-creation latency.** A bug that ships today but is not reported by a customer for six weeks does not appear in this week's CFR. CFR lags in a way Deployment Frequency does not.
* **New bugs take a while to appear.** A bug created in your tracker in the last hour may not be in CFR yet.

### FAQ

**Q: We have a customer bug that was not caused by a code change. Does it count?**
A: If your tracker's defect detection identifies it as a customer bug, yes. The CFR metric does not try to distinguish code-caused bugs from infrastructure / data / config issues. If you need that distinction, mark code-caused bugs with their own field, label, or issue type and set defect detection's **Match by** to it.

**Q: Our CFR keeps spiking on Monday mornings. Why?**
A: The likely cause is bugs released over the weekend that customers do not report until the work week starts. Look at the bugs' created dates, not the merge dates. If that is the pattern, the spike is an artifact, not a real Monday quality problem.

**Q: Can I see CFR for just one team?**
A: Yes. Apply a team filter on the page; the breakdown chart also supports team as a dimension. A release can count for more than one team, so team-level CFR figures do not sum to the org figure. With a team filter, CFR and its failed releases include a bug assigned to another team when that bug is linked to a fix in one of your team's releases. The **Customer Bugs by Priority** counts, the **Customer Bugs by** breakdown, and the bug list filter by the bug's own team and leave it out.

**Q: Why does Customer Bugs by AI Tier matter?**
A: It tells you whether AI adoption is changing your stability profile. The chart on AI Impact shows customer bugs per developer in each AI tier; it is not CFR. The hopeful answer is "Power Users have similar or fewer bugs per developer than Emerging devs." If Power Users have more, that's a flag: AI is enabling faster shipping at a quality cost.

---

## Mean Time to Recovery (MTTR)

> _Median hours from incident open to incident close. The DORA recovery metric._

**Family:** DORA & Quality · **Cadence:** Per window, per team or org · **Where it appears:** not currently shown on the standard Insights pages

### At a glance

MTTR is "when things break, how fast do you fix them?" It is the second DORA stability metric, alongside [CFR](#change-failure-rate-cfr). Where CFR asks "how often does shipping cause problems?", MTTR asks "when shipping does cause problems, how fast do you recover?" Together they describe your stability profile.

A team with high CFR but low MTTR is shipping bugs but fixing them fast — uncomfortable, but recoverable. A team with low CFR but high MTTR ships clean most of the time but struggles when something does go wrong — unusual but possible. The healthiest profile is low on both.

### Formula

```
MTTR (hours) = median(time resolved − time opened) for customer-bug
                incidents resolved in the window
```

### How GitKraken Insights calculates it

**Source data.** The same customer bugs from your connected issue tracker (Jira, Linear, YouTrack, Azure Boards, or ClickUp) that power CFR. Each bug has a creation time and a resolution time.

**Computation.** For each resolved incident in the window, compute the duration in hours. Take the median across incidents.

**Open incidents are excluded.** Only resolved incidents count toward MTTR — an open incident does not have a resolution time yet, so it cannot contribute to a recovery time.

### Why it matters

MTTR is the metric that distinguishes "we ship bugs" from "we ship bugs and they bleed into our quarter." A team with elite MTTR can take risks on shipping speed because they know they can recover fast. A team with poor MTTR has to be more conservative because every bug becomes a slow drag.

For AI adoption: AI tools sometimes help MTTR (faster debugging with Claude / Codex), and sometimes hurt (autonomous AI-assisted commits introducing subtle bugs that take longer to debug). To see how AI use relates to quality, watch the **Customer Bugs by AI Tier** chart on /insights/ai-impact.

### How to read it

DORA bands for MTTR:

| Band | MTTR | Pattern |
| --- | --- | --- |
| **Elite** | < 1 hour | Production hotfixes within the hour |
| **High** | 1 hour – 1 day | Same-day recovery |
| **Medium** | 1 day – 1 week | Recovery within a week |
| **Low** | > 1 week | Slow recovery — a risk amplifier |

For most product engineering teams, **High** is the realistic target. Elite requires investment in observability, runbooks, and on-call practices that not every team needs.

### Where it appears

MTTR is not currently shown on the standard Insights pages, including Board Metrics and Throughput & Quality.

### Settings that affect it

* **Enable defect detection** and **Match by** (Settings → Data Connections → the tracker connection) — required for MTTR to populate (same as CFR). Select **Add defect rule** to add up to 5 named rules per connection, each with its own **Match by**.

### Related metrics

| Metric | Relationship |
| --- | --- |
| [CFR](#change-failure-rate-cfr) | The "how often" stability metric. MTTR is the "how fast to recover" sibling. |
| [Lead Time](#lead-time-for-changes) | The velocity equivalent. Lead Time and MTTR are sometimes confused — Lead Time covers shipping changes; MTTR covers recovering from incidents. |

### How to improve it

* **Invest in observability.** Most MTTR is dominated by "how long it took to find the problem." Better dashboards, alerts, and tracing usually move MTTR more than faster fixes do.
* **Write runbooks.** A team that knows what to do when a specific alert fires recovers faster than one that has to figure it out each time.
* **Practice incident response.** Game days, recovery drills, and post-mortem rituals all reduce real-incident MTTR.
* **Use AI-assisted debugging.** Claude and Codex can walk through stack traces and recent changes faster than humans on the first pass. Practice using AI as the first debugging step.

### Limitations and gotchas

* **The median hides the long tail.** One incident that took a week to fix barely moves a monthly median MTTR. Review your longest-running incidents in your tracker as well.
* **Open incidents are not counted.** A team with many open old incidents can have artificially good MTTR (only the resolved ones contribute). Watch open-incident count alongside.
* **MTTR is not split by priority.** CFR tracks bug counts by priority (Highest / High / Medium / Low, plus Other), but MTTR is a single median across all customer-bug incidents. If you need priority-aware recovery times, compare resolution times by priority in your tracker.
* **No automatic incident detection.** The metric uses customer bugs from your connected issue tracker as the proxy. If your team uses a separate incident management system (PagerDuty, Statuspage), MTTR in this dashboard does not reflect those events.

### FAQ

**Q: Should MTTR include the time to acknowledge?**
A: MTTR includes everything from the bug being opened to closed in your tracker. If your tracker workflow distinguishes "acknowledged" from "open," you would need a custom view, and the dashboard does not offer one.

**Q: Where can I see MTTR?**
A: MTTR is not currently shown on the standard Insights pages — not on Board Metrics, Throughput & Quality, or AI Impact. CFR, the broader stability metric most leaders watch, is on Board Metrics, Throughput & Quality, and Team Lead Insights. AI Impact shows **Customer Bugs by AI Tier** instead.
