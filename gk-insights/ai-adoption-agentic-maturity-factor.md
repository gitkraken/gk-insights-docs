---
title: "Maturity Factor in GitKraken Insights"
description: "Set Company AI Readiness (%), the Maturity Factor in GitKraken Insights, to scale every P90-based score so the tiers fit your organization's AI maturity."
post_date: "2026-09-01 22:19:44"
post_excerpt: "Set Company AI Readiness (%), the Maturity Factor in GitKraken Insights, to scale every P90-based score so the tiers fit your organization's AI maturity."
product: GitKraken Insights
content_type: reference
audience: all
plan_required: GitKraken Insights
taxonomy:
    category: gk-insights
custom_fields:
    card_color: green
    card_description: "Configuration, interpretation, and FAQ for the Maturity Factor setting"
    card_icon: user-check
    nav_category: metrics
    nav_label: "Maturity Factor"
    nav_order: 14
    nav_parent: ai-adoption-agentic-metrics
    page_type: content
    rank_math_description: "Set Company AI Readiness (%), the Maturity Factor in GitKraken Insights, to scale every P90-based score so the tiers fit your organization's AI maturity."
---
<kbd>Last updated: December 2026</kbd>

## Maturity Factor

> _The Maturity Factor is an org-wide setting, labeled Company AI Readiness (%) in Settings with a default of 100%, that adjusts the ceiling on every P90-based score so the tier distribution fits your organization's actual AI maturity._

**Family:** Adoption & Autonomy (org-level setting) · **Where it appears:** Settings → General; affects every score on By Developer, By Team, and the Executive View report

### At a glance

The Maturity Factor is a single percentage — entered in Settings as **Company AI Readiness (%)**, 1 to 100 — that scales every P90-normalized score in the dashboard. At its default of 100% (a factor of 1.00), a developer at the org's 90th percentile scores 100. At 75% (0.75), the same developer scores 75 — leaving headroom to grow into the Power User band (≥80), so a much smaller chunk of your team lands in Power User. The setting exists so you can match the tier ceiling to where your org actually is in its AI rollout.

Changing it shifts the tier distribution for everyone in your org as soon as you save it, so discuss it with your team before you change it.

### Formula

```
Final score = score before scaling × Maturity Factor

Applied to:
  Adoption     = min(Σ(tool score × tool weight), 100) × Maturity Factor
  Autonomy     = min(Σ(tool autonomy score × tool weight), 100) × Maturity Factor
  Output Norm  = min(Output Score ÷ org P90 Output Score, 1.0) × 100 × Maturity Factor
```

### How GitKraken Insights applies it

Admins set it in Settings → General, in the **Scoring baseline** section, as **Company AI Readiness (%)**: a whole-number percentage from 1 to 100.

If the setting is empty or outside 1% to 100%, the default of 100% is used. Enter at least 1%: a value of 0 behaves like 100%.

Each organization sets one value, and every score uses it. There is no per-team, per-developer, or per-page override.

### Why it matters

P90-based scoring has a built-in problem: if you anchor the top of the scale to the org's 90th percentile, then the top 10% of developers always score 100, regardless of actual maturity. That is fine if your org is mature and your top 10% genuinely _are_ world-class AI users. It is misleading if you are 6 months into a rollout and your top 10% are just slightly less Emerging than everyone else.

The Maturity Factor solves this by saying: "at our current org maturity, even a P90 developer only deserves a 75 — we are not at the ceiling yet." As the org matures, raise the factor toward 1.0 to reflect that the bar has genuinely been reached.

It is the dial that prevents premature "everyone is a Power User!" inflation in early rollouts, and the dial that lets you eventually retire the artificial ceiling once your org has earned the top tier.

### How to read it

| Value | What you are saying about your org |
| --- | --- |
| **0.50 to 0.65** | "We are early, and most of our team is still adopting. The Power User band should be hard to reach." |
| **0.70 to 0.80** | "We are in active rollout. The top tier is achievable but should require real effort." |
| **0.80 to 0.90** | "We are mature. Our top 10% genuinely are world-class AI users." |
| **0.95 to 1.00** | "We have fully internalized AI. The Power User band is the working baseline." |

Settings takes these values as percentages (0.75 = 75%). The default is 100% (1.00), which applies no scaling; lower it to the row that describes where your org is.

### Where it appears

* **Settings → General → Scoring baseline → "Company AI Readiness (%)"** — the input that controls it. The value you enter is the maximum possible score: a "perfect" developer scores this percentage, not 100.
* **Affects every page that displays Adoption, Autonomy, or Output Norm scores.** These include By Developer, By Team, the Executive View report (see [Create a report](/gk-insights/ai-adoption-reports#create-a-report)), By AI Tool & Model, and AI Impact.

<figure>
  <img src="/wp-content/uploads/gki-settings-general-01-v4@2x.png" class="help-center-img img-bordered" alt="The General settings page, showing the Scoring baseline fields: Company AI Readiness (%), Developer Hourly Rate ($), Working Hours Per Week, Baseline Period, Cycle Time Max Days, Cycle Time Start Signal (Not set), Cycle Time Unit of Work (Pull request), AI Correlation Window (minutes), Ignore reviews from bot accounts, and, last, Count direct commits in PRs / Dev / Week with Direct commits counted checked." />
  <figcaption>Settings → General — the Scoring baseline group, with Maturity Factor (Company AI Readiness %), Developer Hourly Rate, Baseline Period, and the Cycle Time Start Signal and Cycle Time Unit of Work settings.</figcaption>
</figure>

### Related metrics

| Metric | Relationship |
| --- | --- |
| [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score) | Multiplied by Maturity Factor as the final step. |
| [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score) | Multiplied by Maturity Factor as the final step. |
| [Output Score → Output Norm](/gk-insights/ai-adoption-output-output-score) | Output Norm is multiplied by Maturity Factor. Raw Output Score itself is not. |
| [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier) | Indirectly — the tier thresholds (25 / 55 / 80) stay fixed, but the inputs scale. |

### How to use it

* **Announce before you change.** Lowering Maturity Factor from 0.85 → 0.75 moves a chunk of Regulars down to Explorer as soon as you save. Tell people _before_ you change it.
* **Pair changes with milestones.** "We have hit 70% Regular+. We are raising the Maturity Factor to 0.85 to reflect that the bar has been reached. Some of you will drop a tier; that is by design — we are raising the ceiling because you have earned it."
* **Do not change it more than twice a year.** It is a strategic setting, not a tactical knob.

### Limitations and gotchas

* **It scales scores, not tier thresholds.** Lowering Maturity Factor lowers everyone's scores; it does _not_ shift the tier cutoffs (25 / 55 / 80). So a 10-point Maturity Factor change will move some developers between tiers.
* **Power User % drops linearly with Maturity Factor changes.** Roughly, lowering from 1.0 → 0.75 cuts your Power User % by \~25% to 35% as developers near the 80 threshold drop below it.
* **The setting is org-wide.** You cannot have one Maturity Factor for the Backend team and a different one for Mobile.
* **Past periods change too.** Insights applies the current Maturity Factor to every period you view, so scores and trend lines for earlier windows move with it. A trend line shows no step at the date you changed the setting.
* **Comparisons between teams stay valid.** Every team is scored with the same Maturity Factor, so a change scales all their scores by the same proportion and keeps their order. Each team's tier mix can still change, because the tier cutoffs stay fixed.

### FAQ

**Q: What is the default, and when should I lower it?**
A: The default is 100% (a factor of 1.00), which applies no scaling: a developer at the org P90 on every factor scores 100. Lower it to keep the top tier aspirational while your org is earlier in its rollout — for example, if a large share of your team lands in Power User within weeks — and increase it again as your org's AI maturity grows.

**Q: When should I raise it to 1.0?**
A: When your team's working baseline genuinely is high-autonomy, daily-use AI integration. A useful threshold: if you can credibly tell your CTO "we have reached the point where AI is the default mode of working, not the exception," it is time to raise Maturity Factor.

**Q: Will lowering it make my team feel demoralized?**
A: Possibly, if you do not announce it. Always frame the change as "we are raising the bar because you have earned it" rather than "you have all dropped a tier."

**Q: Is there a per-team Maturity Factor?**
A: No. Your organization has one value, and every team is scored against it.
