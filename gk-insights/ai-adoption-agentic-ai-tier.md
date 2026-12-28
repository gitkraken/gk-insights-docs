---
title: "AI Tier in GitKraken Insights"
description: "AI Tier in GitKraken Insights places each developer in a tier, Emerging up to Power User, by a weighted blend of Adoption, Autonomy, and Output Norm."
post_date: "2026-09-01 22:19:44"
post_excerpt: "AI Tier in GitKraken Insights places each developer in a tier, Emerging up to Power User, by a weighted blend of Adoption, Autonomy, and Output Norm."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Formula, calculation, interpretation, and FAQ for AI Tier"
    card_icon: user-check
    nav_category: metrics
    nav_label: "AI Tier"
    nav_order: 13
    nav_parent: ai-adoption-agentic-metrics
    page_type: content
    rank_math_description: "AI Tier in GitKraken Insights places each developer in a tier, Emerging up to Power User, by a weighted blend of Adoption, Autonomy, and Output Norm."
---
<kbd>Last updated: December 2026</kbd>

## AI Tier

> _AI Tier in GitKraken Insights is the composite category every developer is sorted into: Power User, Regular, Explorer, Emerging, or On PTO. It blends adoption consistency, autonomous use, and effort-weighted shipping into a single tier._

**Family:** Adoption & Autonomy · **Cadence:** Window-based · **Where it appears:** /insights/developers, /insights/teams, Executive View report, /insights/ai-impact, /insights/ai-tools-comparison

### At a glance

The AI Tier is the dashboard's headline classification — every active developer lands in one of five tiers each window. It's a composite of three signals: how _consistently_ the developer is using AI (Adoption), how _autonomously_ (Autonomy), and how _productively_ (Output Norm). The weights are configurable per-org in Settings → General (defaults 0.5 / 0.2 / 0.3). See **The weighted blend**.

The tier is what drives the Top 10 widget, the executive ranking, the breakdown charts that bucket by AI Tier, and the team Tier on /insights/teams, which averages its members' composite tier scores. If you only learn one composite metric in the dashboard, learn this one.

### Formula

```
composite = Adoption weight × Agent Adoption Score
          + Autonomy weight × Agent Autonomy Score
          + Output weight × Output Norm

where weights are renormalized to sum to 1.0
defaults: 0.5 / 0.2 / 0.3

Tier:
  ≥ 80     →  Power User
  55 – 79  →  Regular
  25 – 54  →  Explorer
  < 25     →  Emerging
  PTO      →  On PTO (override)
```

### How GitKraken Insights calculates it

**The three inputs.** The tier blends three scores:

1. **Adoption** — the developer's [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score), 0 to 100.
2. **Autonomy** — the developer's [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score), 0 to 100 (Claude Code, Codex, Cursor, GitHub Copilot, OpenCode, and Gemini CLI, each at its Provider Weight; OpenCode is available on request — contact your GitKraken account team).
3. **Output Norm** — a normalized version of the developer's Output Score. Computed as min(Output Score ÷ org P90 Output Score, 1.0) × 100 × Maturity Factor, where Output Score is the developer's effort points per working week (pts/wk), PTO excluded. The ratio is capped at 1.0 before scaling so outlier shippers do not go past 100. If an admin has set an **Output Rate Target (per week)** under [Benchmarks](/gk-insights/ai-adoption-settings#benchmarks), it replaces the org P90.

All three are already on the same 0 to 100 scale, and all three are already scaled by the Maturity Factor. They're directly comparable.

**The weighted blend.** Each organization sets its own three weights: Adoption / Autonomy / Output. Defaults are 0.5 / 0.2 / 0.3. Insights scales the weights you enter so they sum to 1.0. So 0.5 / 0.2 / 0.3 stays 0.5 / 0.2 / 0.3 (already sums to 1); 1.0 / 0.5 / 0.5 becomes 0.5 / 0.25 / 0.25.

**Where to change them.** In Settings → General, edit **Tier Weights** under **Tier and provider weights**. The form labels the three weights **Adoption**, **Autonomy**, and **Output**.

Output must be greater than 0 (the Settings form rejects 0, negatives, and non-numbers for it). Adoption and Autonomy can be set to 0 — setting both bases tiers on Output alone.

**Classification.** Once the composite score is computed, it's mapped to a tier: 80+ = **Power User**, 55 to 79 = **Regular**, 25 to 54 = **Explorer**, <25 = **Emerging**. The tier badge and the Top 10 widget use the same labels.

**The PTO override.** If a developer was on PTO for _every_ weekday in the selected window, they're forced to the **On PTO** tier regardless of underlying scores. The PTO check comes first: an On PTO developer's scores are paused, and no composite is calculated. Time off comes from [BambooHR](/gk-insights/ai-adoption-connect-jira-bamboohr#bamboohr), or an admin can mark a day off by hand on the developer's activity heatmap on the [Developers](/gk-insights/ai-adoption-developers) page.

**Window length matters.** If the selected window is shorter than 7 days, the Output benchmark is taken from the trailing 7 days, so Output still counts toward the tier, and the tier tooltip says so. If no one in the org has output to benchmark against, Output drops out and the tier blends Adoption and Autonomy only.

**The Output benchmark follows your filters.** Without a team filter, Output Norm is measured against the org P90. Filter to a team and the benchmark becomes that team's P90, which the Output Score tooltip labels **Team P90**, so Output Norm and tiers can shift when you toggle team filters. Filtering by **Repositories** or **Organizations** works the same way: the Output benchmark is computed for just the selected repositories or organizations. An **Output Rate Target (per week)** set by an admin replaces the P90 in every case. The Adoption and Autonomy benchmarks stay org-wide.

### Why it matters

Use the Tier for cohort comparison and trend reading. It answers questions like:

* _"What percent of our org is at Regular or above?"_ — your AI rollout maturity score
* _"How does our backend team's tier mix compare to the mobile team?"_ — find adoption gaps
* _"How many developers crossed from Explorer → Regular last quarter?"_ — measure rollout velocity

A single developer's tier is **not** a performance evaluation. The cohort is the unit of analysis.

### How to read it

The tier _mix_ — what percent of your population is in each tier — is more informative than any single tier label. A healthy org in the middle of an active rollout looks like:

| Tier | Healthy range |
| --- | --- |
| **Power User** | 10 to 25% |
| **Regular** | 30 to 50% |
| **Explorer** | 20 to 35% |
| **Emerging** | 10 to 20% |
| **On PTO** | <5% typical, up to 15% in heavy-vacation months |

If your **Power User % is below 5%**, your rollout has stalled or your org is genuinely early — check whether Maturity Factor is appropriate.

If your **Emerging % is above 25%**, you have an onboarding or tooling-friction problem.

If **On PTO % is unusually high** (>15%), check whether your BambooHR sync is working and whether days were marked off by hand on the Developers page.

### Where it appears

* **/insights/developers** — primary surface. Tier badge on every row, sortable column. Expand a developer on the [Developers](/gk-insights/ai-adoption-developers) page to see the **Overview** scorecard: the Tier panel lists each score, and clicking it shows the Composite Tier math — each normalized score times its weight, with the Output rate against the benchmark it was scaled to.
* **/insights/teams** — the **Tier** column on every team row, from the average of its members' composite tier scores. Members on PTO are left out. **% Power Teams** is the share of teams whose tier is Power User.
* **Executive View report** — the **Executive KPIs** row and the charts (shown below). Further down the report, below the charts, the tier bar on the **Agent Adoption** card breaks active developers down by tier. Click a tier in the bar or its legend, "of N developers actively using AI", or "N on PTO (excluded)" (shown when someone is on PTO) to open a sheet of those developers, such as **Power User developers** or **Active developers**: an **All active** pill and one pill per tier, each with its count, a **Search developers...** box, and the developers' scores for the selected timeframe and filters. For a single tier, **Open in By Developer** opens /insights/developers filtered to that tier. The report comes from the **Executive View** template under **Reports**. See [Create a report](/gk-insights/ai-adoption-reports#create-a-report).
* **/insights/ai-tools-comparison** — cohort comparisons use tier as a key segmentation.
* **/insights/ai-impact** — productivity analysis uses tier as the primary cohort dimension. The **Stretch Goal** banner compares Power Users' output with everyone else's and estimates the uplift if every developer adopted Power User habits.

<figure>
  <img src="/wp-content/uploads/gki-executive-view-01-v8@2x.png" class="help-center-img img-bordered" alt="KPI cards for Cycle Time, Throughput, Deploy Freq, AI Adoption and AI-Assisted % in GitKraken Insights, above a Cycle Time chart comparing the current and previous period and a PR Volume by Dimension chart with bars for Platform, Payments, Growth and Mobile." />
  <figcaption>The Executive View report — the Executive KPIs row and the Cycle Time and PR Volume charts. The tier bar on the Agent Adoption card is further down the report, below these charts.</figcaption>
</figure>

### Settings that affect it

* [**Maturity Factor**](/gk-insights/ai-adoption-settings#maturity-factor) — scales all three inputs, so it shifts the entire population up or down the tier ladder. _Configurable in Settings → General._
* [**Tier Weights**](/gk-insights/ai-adoption-settings#tier-weights) — controls how much Adoption / Autonomy / Output each contribute. Defaults 0.5 / 0.2 / 0.3. _Configurable in Settings → General (**Tier and provider weights**)._
* [**Direct Commit Weight**](/gk-insights/ai-adoption-settings#direct-commit-weight) — affects Output Score, which feeds into Output Norm. _Configurable in Settings → General (**Output score**)._
* [**Exclude Chore from Output Score**](/gk-insights/ai-adoption-settings#exclude-chore-from-output-score) — same path through Output. _Configurable in Settings → General (**Output score**)._

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score) | Input #1. Default weight 0.5. |
| [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score) | Input #2. Default weight 0.2. |
| [Output Score](/gk-insights/ai-adoption-output-output-score) | Input #3 (via Output Norm). Default weight 0.3. |
| [Maturity Factor](/gk-insights/ai-adoption-agentic-maturity-factor) | Scales all three inputs uniformly. |

### How to improve it

* **To move developers from Emerging → Explorer**, focus on Adoption. See [Playbook — Roll out AI tooling with the Adoption Score](/gk-insights/ai-adoption-playbook-ai-rollout).
* **To move developers from Regular → Power User**, focus on Autonomy _and_ Output together. The top tier requires both depth of AI use and shipping at the org's top rate.
* **To shift the org-level tier mix without retraining anyone**, tune the Tier Weights. Moving the weights toward Output emphasizes shippers; moving them toward Adoption emphasizes consistent users. (Editable in Settings → General.)
* **To grade fairly across teams of different sizes**, look at _tier mix percentage_ rather than absolute counts.

### Limitations and gotchas

* **Org P90 moves.** A developer with steady absolute numbers can drop a tier when the rest of the org catches up.
* **Sub-7-day windows.** Output is benchmarked against the trailing 7 days, not the window itself, so a 5-day tier compares the developer's rate with a full week of org output.
* **Composite hides imbalance.** A developer at Adoption 90 / Autonomy 30 / Output Norm 30 has the same composite (\~60, Regular) as one at 50/50/50. Always look at the expanded breakdown.
* **PTO override is binary.** Partial-PTO developers (for example, 2 weeks of a 4-week window) get _no_ override.
* **Tier thresholds are fixed.** The 25/55/80 cutoffs do not move when you change Maturity Factor — only the inputs do.

### FAQ

**Q: Why a weighted composite instead of just averaging Adoption + Autonomy + Output?**
A: Different orgs value different signals. An early-stage rollout cares mostly about Adoption. A mature org cares mostly about Output. The weighted composite lets you tune which signal drives the Tier.

**Q: What does "On PTO" do to team averages?**
A: On-PTO developers are excluded from average score, Power User %, active-adoption %, and the Top 10. They're still in the roster, just not in those aggregates.

**Q: Can a single developer's tier change just because the org changed?**
A: Yes. Tier is normalized to the org P90 for Output, and the P90 caps for Adoption / Autonomy are also org-wide. Filtering by a team, Repositories, or Organizations computes the Output benchmark for just that scope (a team filter shows it as **Team P90**), so a tier can also change under those filters. Filters never move the Adoption and Autonomy benchmarks.

**Q: I set Tier Weights to 0.7 / 0.0 / 0.3 — what happens to Autonomy?**
A: Autonomy is silently weighted at 0 in the composite. Renormalization still works. The Agent Autonomy Score still displays separately on the developer detail panel.
