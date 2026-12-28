---
title: "Set Tier Weights for Your Org’s Maturity in GitKraken Insights"
description: "Pick Tier Weights in GitKraken Insights that fit your org's rollout state, keeping the 0.5 / 0.2 / 0.3 defaults early on and favoring Output as you mature."
post_date: "2026-09-01 20:10:02"
post_excerpt: "Pick Tier Weights in GitKraken Insights that fit your org's rollout state, keeping the 0.5 / 0.2 / 0.3 defaults early on and favoring Output as you mature."
product: GitKraken Insights
content_type: how-to
audience: engineering-leader
plan_required: GitKraken Insights
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: amber
    card_description: Calibrate weights as your org matures
    card_icon: adjustments-horizontal
    nav_category: playbooks
    nav_label: Set Tier Weights
    nav_order: 10
    page_type: content
    rank_math_description: "Pick Tier Weights in GitKraken Insights that fit your org's rollout state, keeping the 0.5 / 0.2 / 0.3 defaults early on and favoring Output as you mature."
---
<kbd>Last updated: December 2026</kbd>

> _The default Tier Weights in GitKraken Insights (0.5 Adoption / 0.2 Autonomy / 0.3 Output) are tuned for orgs in active AI rollout. Whether to keep or change them depends on which of 4 rollout states your org is in._

**How to change Tier Weights.** In Settings → General, edit **Tier Weights** under **Tier and provider weights**: one field each for **Adoption**, **Autonomy**, and **Output**. The weights apply to your whole organization, and a change takes effect immediately for the current window.

## The problem

You are setting up Insights (or you are 6 months in and reviewing your config) and you are wondering whether the default Tier Weights are right for your org. The defaults assume "we are rolling out AI and we care that everyone is trying it." That is right for most orgs in the first year. It is wrong for orgs further along.

Pick a weighting that reflects where your org actually is in its AI rollout.

## Where to look

Start by placing your org in one of 4 rollout states.

### Step 1 — Diagnose your current state (10 min)

Open the **Executive View** report from **Reports** in the sidebar, or click **View all** if it is not among the reports listed there. If its permission is **Can view**, click **Duplicate** in its row on the **All reports** list, then **Make copy**, to get a copy you can edit. If you have no **Executive View** report, create one from the template: on the **All reports** page, select the arrow beside **Create new report**, then **Create** beside **Executive View** under **From template**, and **Create report**. See [Create a report](/gk-insights/ai-adoption-reports#create-a-report).

Look at 3 numbers, 2 on the report and 1 on `/insights/ai-impact`:

| Number | What it tells you |
| --- | --- |
| **AI Adoption %** (working developers with any AI tool usage), the **AI Adoption** KPI on the report | How broad your rollout is |
| **Power User %**: the **Power User** count in the tier bar on the report's **Agent Adoption** card, divided by the card's working developers | How deep your rollout is |
| **Productivity Uplift %**, the **Change in Productivity** card on `/insights/ai-impact` | Whether breadth and depth are converting to value |

On `/insights/ai-impact`, also look at **AI-Assisted Changes**.

Together, these 4 numbers place your org in one of 4 states:

| Adoption % | Power User % | AI-Assisted % | Uplift % | State |
| --- | --- | --- | --- | --- |
| Low (< 40%) | Very low (< 10%) | Low | Low | **Early rollout** |
| Medium (40–70%) | Low (10–20%) | Medium | Low–medium | **Active rollout** |
| High (70–90%) | Medium (20–35%) | Medium–high | Medium | **Maturing** |
| Very high (90%+) | High (35%+) | High | High | **Mature** |

Do not spend long on the state. Most orgs are clearly in one. The interesting question is which way to _tune_ from there.

## What to do

Find your state below and apply its weights.

### If you are in Early or Active rollout

**Keep the defaults: 0.5 / 0.2 / 0.3.** The defaults emphasize Adoption (50%), which is right for early rollouts. The signal you want from the dashboard is "are people picking up the tools?" — and Adoption is what answers that. Output matters but follows adoption with a 4–12 week lag, so weighting it heavily early biases the tier composite against the right early signal.

If anything, consider lowering the **Maturity Factor** from its 100% default to 60% or 65% (this _is_ settable in Settings → General as **Company AI Readiness (%)**) to leave more headroom for developers to feel like they are progressing. Do not change tier weights yet.

### If you are Maturing

**Consider setting 0.4 / 0.2 / 0.4 in Settings → General.** You have established broad adoption. The next question is whether adoption is converting to output. Balancing Adoption and Output equally surfaces the developers who are doing both. The 0.2 Autonomy weight stays unchanged — agentic depth is still emerging.

If you lowered the **Maturity Factor** earlier, also consider raising it to 85% (**Company AI Readiness (%)** in Settings → General) to reflect that your org's P90 should now mean something close to "Power User territory."

### If you are Mature

**Consider setting 0.3 / 0.2 / 0.5 in Settings → General.** In a mature org, adoption is the baseline assumption. The differentiator between developers is output and depth. Weighting Output most heavily emphasizes "who is actually delivering with this." The 0.2 Autonomy weight stays unchanged — agentic adoption is harder to push deep.

Maturity Factor at 95–100% (100% is the default) reflects that you have earned the top of the scale.

### If you have a specific goal

| Goal | Suggested weights |
| --- | --- |
| "Drive AI adoption — this is a strategic priority" | 0.7 / 0.2 / 0.1 |
| "Encourage autonomous AI workflows specifically" | 0.3 / 0.5 / 0.2 |
| "Reward shippers" | 0.3 / 0.1 / 0.6 |
| "Keep the three weights closer to even" | 0.4 / 0.3 / 0.3 |

Do not optimize for one of these unless you have actually decided that is the org's strategic focus this quarter. Most orgs benefit from the defaults plus minor tweaks.

## Things to know before you change weights

1. **Insights scales the weights to sum to 1.0.** So setting 1.0 / 0.5 / 0.5 yields effective 0.5 / 0.25 / 0.25. Most people find it clearer to choose values that already sum to 1.
2. **Output must be greater than 0; Adoption and Autonomy can be 0.** The Settings form rejects a zero, negative, or non-numeric Output weight. Setting Adoption and Autonomy both to 0 bases tiers on Output alone — rarely what you want (see the pitfalls below).
3. **Changes affect every developer immediately.** No retroactive recomputation of historical snapshots, but the _current_ window updates as soon as you save the new weights. Plan an announcement.
4. **The tier thresholds (25 / 55 / 80) do not move.** Changing weights _will_ re-tier some developers. Some will move up, some down.

## How to roll out a weight change

A practical sequence:

1. **Note the current weights.** Hover any tier badge on /insights/developers — the tier-score tooltip shows the live weights for that developer's composite. Write the values down.
2. **Set the 3 new values** in Settings → General. Note the reason for the change for your own records ("we are Maturing and want to balance Adoption and Output equally").
3. **Sanity check the new distribution.** After saving the change, open /insights/developers and verify the tier distribution looks roughly as expected. If half your Regulars dropped to Explorer, the change was bigger than intended.
4. **Announce the change** to your team via the channel you would use for any process change. Frame it as "we are shifting emphasis toward \[X\] to reflect \[Y\]." Reassure people that tier movement is by design, not a personal regression.
5. **Do not change them again for at least a quarter.** Tier weights are strategic settings, not tactical knobs. Frequent changes erode trust in the dashboard.

## What to expect

After a weight change:

* **Day 1:** The change is live. /insights/developers and /insights/teams reflect the new tier distribution immediately. The tier-badge tooltips render the new weights.
* **Week 1–2:** Some confusion. People notice their tier moved. Be prepared with a one-line explanation: "We rebalanced toward \[X\] this quarter to reflect \[Y\]."
* **Week 4+:** The tier distribution stabilizes as people's underlying behavior catches up to the new emphasis. If you weighted Output more heavily, developers will (consciously or not) emphasize shipping more.

## Common mistakes

* **Changing weights to make a specific number look better.** Tier weights are not there to inflate Power User %. They are there to express what your org cares about. Tuning for a number erodes the metric's value.
* **Setting Adoption near zero in a mature org.** Even mature orgs care that everyone is still using AI consistently. Do not drop Adoption below 0.2.
* **Changing both weights _and_ Maturity Factor at the same time.** Hard to attribute what moved the distribution. Change one at a time, observe for a quarter, then the other if needed.

## Related pages

* [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier)
* [Maturity Factor](/gk-insights/ai-adoption-agentic-maturity-factor)
* [Settings reference](/gk-insights/ai-adoption-settings)
