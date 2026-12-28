---
title: AI Adoption Settings in GitKraken Insights
description: "Admin settings change how GitKraken Insights calculates scores and metrics, including Maturity Factor, Tier Weights, work categories, and repository teams."
post_date: "2026-06-09 22:36:00"
post_excerpt: "Admin settings change how GitKraken Insights calculates scores and metrics, including Maturity Factor, Tier Weights, work categories, and repository teams."
product: GitKraken Insights
content_type: reference
audience: admin
plan_required: GitKraken Insights
integrations: [Claude Code, Codex, Cursor]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: red
    card_description: Configuration reference for all AI Adoption settings
    card_icon: adjustments
    nav_category: admin
    nav_label: Settings
    nav_order: 10
    page_type: content
    rank_math_description: "Admin settings change how GitKraken Insights calculates scores and metrics, including Maturity Factor, Tier Weights, work categories, and repository teams."
---
<kbd>Last updated: December 2026</kbd>

Use the admin settings to change how GitKraken Insights calculates scores and metrics.

For product-wide administration — loading the developer roster, defining teams, wiring up Jira for CFR, and syncing BambooHR PTO — see [For Admins](/gk-insights/ai-adoption-for-admins) in Getting Started.

**Where these settings live.** Settings opens with its own sidebar, which groups its pages under **Organization**, **Data & classification**, **Sources**, and **Account**. **Back to app** at the top of the sidebar returns to Insights. You change most per-org settings in the Settings → General form. The form groups them into these sections:

* **Scoring baseline** — Company AI Readiness (%), Developer Hourly Rate ($), Working Hours Per Week, Baseline Period, Cycle Time Max Days, Cycle Time Start Signal, Cycle Time Unit of Work, AI Correlation Window (minutes), Ignore reviews from bot accounts, and Count direct commits in PRs / Dev / Week
* **Benchmarks**
* **Output score** — Merged PR Weight, Direct Commit Weight, Review Weight, Exclude Chore from Output Score, and Exclusion rules
* **Access to Insights**
* **Tier and provider weights**
* **AI cost rates**
* **Copilot cost**

The rest are on other pages in the Settings sidebar:

* **Settings → Developers** — per-developer hourly rates, developer visibility, suggested merges, unmatched names, and Agent OTel Data setup
* **Settings → Departments** — your organization structure and the default department
* **Settings → Data visibility** — limiting each Lead to the teams you assign them
* **Settings → Categorization** — work categories
* **Settings → Repositories** — repository teams and readiness checks

**Who can change them.** Changing these settings requires permission to manage organization settings (organization owners and admins have it). Without it, you see the form read-only, with a note to ask an organization admin or owner. Settings in the form take effect when you click **Save changes**; exclusion rules, AI cost rates, and the Copilot cost source save immediately.

---

<figure>
  <img src="/wp-content/uploads/gki-settings-general-01-v4@2x.png" class="help-center-img img-bordered" alt="The General settings page, showing the Scoring baseline fields: Company AI Readiness (%), Developer Hourly Rate ($), Working Hours Per Week, Baseline Period, Cycle Time Max Days, Cycle Time Start Signal (Not set), Cycle Time Unit of Work (Pull request), AI Correlation Window (minutes), Ignore reviews from bot accounts, and, last, Count direct commits in PRs / Dev / Week with Direct commits counted checked." />
  <figcaption>Settings → General — the Scoring baseline fields, from Company AI Readiness (%) to Count direct commits in PRs / Dev / Week, including Cycle Time Start Signal and Cycle Time Unit of Work.</figcaption>
</figure>

## General settings

These settings change how scores are calculated for every developer in your org.

### Maturity Factor

Labeled **"Company AI Readiness (%)"** on Settings → General, under **Scoring baseline**. _In Settings UI: yes._

|  |  |
| --- | --- |
| **Default** | 100% (a factor of 1.00) |
| **Range** | 1% to 100% |
| **Type** | Whole-number percentage |

**What it does.** Scales every P90-based score (Adoption, Autonomy, Output Norm). The value is the maximum possible score: a "perfect" developer scores this percentage, not 100. At the default 100%, a developer at the org's 90th percentile scores 100. At 75%, the same developer scores 75 — leaving headroom for the org to grow into the Power User band. Enter at least 1%: a value below 1% is not valid, and scores fall back to the 100% default.

#### Why you'd raise or lower it

* **Lower (50% to 70%):** Early in your AI rollout. You want every developer to see room to grow. Few or no Power Users yet.
* **Middle (around 75%):** Active rollout. The tier ceiling pushes the top 10% to keep improving.
* **Higher (85% to 100%, the default):** Mature orgs with widespread, deep adoption where you want the scoring to reflect that maturity in absolute terms.

Increase the setting as your org's AI maturity grows.

**Affects:** [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score), [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

→ Full section: [Maturity Factor](/gk-insights/ai-adoption-agentic-maturity-factor)

---

### Tier Weights

Three weights that say how much Adoption, Autonomy, and Output each count toward the [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier) composite. _In Settings UI: yes._ Settings → General, under **Tier and provider weights**.

| Weight | Default | What it emphasizes |
| --- | --- | --- |
| **Adoption** | 0.5 | Daily, consistent AI use |
| **Autonomy** | 0.2 | Autonomous multi-step AI work |
| **Output** | 0.3 | Effort-weighted shipping rate |

**Range:** Adoption and Autonomy accept 0 or more; Output must be greater than 0. GitKraken Insights scales the weights you enter so they add up to 100%, and the form shows a live preview of the resulting percentages.

**What it does.** The three weights compete for the 100% budget. The tier-badge tooltip in the app shows the live percentages for every developer.

#### How to think about tuning

* **Adoption-heavy** (for example, 0.7 / 0.1 / 0.2): "We care that everyone is _trying_ AI. Output will follow."
* **Output-heavy** (for example, 0.3 / 0.1 / 0.6): "We've moved past the rollout phase — now we care about delivery."
* **Balanced** (the default): AI use without output is incomplete, and output without AI is the old way.

**Guardrails.** Output must be greater than 0 — the Settings form rejects 0, negatives, and non-numbers for it, so the composite is never empty. Adoption and Autonomy can be 0; setting both to 0 bases tiers on Output alone.

**Affects:** [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier) — and through it, the developer table sorting, the Top 10 widget, the executive ranking, and every breakdown chart that buckets by AI Tier.

→ See also: [Playbook — Set tier weights for your org's maturity](/gk-insights/ai-adoption-playbook-tier-weights)

---

### Provider Weights

_In Settings UI: yes._ Settings → General, under **Tier and provider weights**.

|  |  |
| --- | --- |
| **Default** | 1.0 for every provider |
| **Range** | 0.0 to 1.0 |
| **Type** | Decimal number, one per AI provider |

**What it does.** When your org connects more than one AI provider, Provider Weights control how much each provider counts toward a developer's **Agent Adoption Score** and **Agent Autonomy Score**. One weight per provider applies to both scores. At 1.0 a provider counts at full weight; lower it to de-emphasize a provider; 0 turns off that provider's contribution.

**Which providers are listed.** The form shows one row for each of **Claude**, **Codex**, **Cursor**, **Copilot**, **Devin**, **OpenCode**, and **Gemini**, whether or not your org has connected that provider. A provider with no activity contributes nothing, whatever its weight. The [Devin](/gk-insights/ai-adoption-connect-ai-tools#devin) and [OpenCode](/gk-insights/ai-adoption-connect-otel#opencode) connections are available on request — contact your GitKraken account team to have them turned on.

**How they combine.** Each provider is scored on its own; the provider scores are multiplied by their weights, added together, and capped at 100 before the Maturity Factor applies. At the default 1.0, Cursor counts at the same weight as every other provider.

**Not the same as the four-factor blend.** Provider Weights decide how providers combine _with each other_. The four-factor blend that produces each provider's own Adoption score — Daily Regularity 35%, Hourly Spread 25%, Prompt Depth 25%, Token Output 15% — is fixed and is not editable in Settings.

**Affects:** [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score), [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score), and through them [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

→ Full section: [Provider Weights](/gk-insights/ai-adoption-agentic-cursor-boost)

---

### Benchmarks

_In Settings UI: yes._ Settings → General, under **Benchmarks**.

|  |  |
| --- | --- |
| **Default** | 0 for every target (follow the org P90) |
| **Range** | 0 or more (Active Hours / Weekday Target: 0 to 24) |
| **Type** | Number, one per target |

**What it does.** Each target is a fixed benchmark that replaces the org P90 as the denominator for one scoring factor. A developer at or above the target gets full credit for that factor. Leave a target at 0 to keep measuring against the org P90. Next to each field, the form shows your org's current P50 and P90 (recommended) as guidance.

| Target | Replaces the org P90 for |
| --- | --- |
| **Active Hours / Weekday Target** | Hourly Spread in the [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score) |
| **Prompts / Weekday Target** | Prompt Depth in the Agent Adoption Score |
| **Tokens / Weekday Target** | Token Output in the Agent Adoption Score |
| **Agentic Intensity Target (per week)** | Tool executions in agentic sessions, in the [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score) |
| **Output Rate Target (per week)** | Output effort points per working week, in [Output Norm](/gk-insights/ai-adoption-output-output-score) |

**When to set one.** Use a target when you want a stable bar that does not move as your cohort changes — the org P90 rises and falls with who is active in the window; a target does not.

**Affects:** [Agent Adoption Score](/gk-insights/ai-adoption-agentic-adoption-score), [Agent Autonomy Score](/gk-insights/ai-adoption-agentic-autonomy-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), and through them [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### Merged PR Weight

_In Settings UI: yes._ Settings → General, under **Output score**.

|  |  |
| --- | --- |
| **Default** | 1 |
| **Range** | 0.0 to 1.0 |
| **Type** | Decimal number |

**What it does.** Scales the effort from PRs the developer authored and merged in the [Output Score](/gk-insights/ai-adoption-output-output-score) formula:

```
Output Score = Merged PR Weight × SUM(PR effort) + Direct Commit Weight × SUM(direct commit effort) + Review Weight × SUM(reviewed-PR effort)
```

* **0.0** — authored PRs are ignored; the score is built from direct commits and reviews only
* **1.0** (default) — authored PRs count at their full effort

**Affects:** [Output Score](/gk-insights/ai-adoption-output-output-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### Direct Commit Weight

_In Settings UI: yes._ Settings → General, under **Output score**.

|  |  |
| --- | --- |
| **Default** | 0.5 |
| **Range** | 0.0 to 1.0 |
| **Type** | Decimal number |

**What it does.** Scales direct commits (pushes straight to a default branch with no PR) relative to merged PRs in the [Output Score](/gk-insights/ai-adoption-output-output-score) formula:

```
Output Score = Merged PR Weight × SUM(PR effort) + Direct Commit Weight × SUM(direct commit effort) + Review Weight × SUM(reviewed-PR effort)
```

* **0.0** — direct commits are ignored entirely
* **0.5** (default) — a direct commit counts half as much as a PR of equivalent effort (at the default Merged PR Weight of 1)
* **1.0** — direct commits count at their full effort

#### When to change it

* Lower it toward 0 if your team uses direct commits mainly for trivial maintenance and you do not want them inflating Output Score.
* Raise it toward 1 if your team uses direct commits for substantive work (for example, a trunk-based development workflow).

**Affects:** [Output Score](/gk-insights/ai-adoption-output-output-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### Review Weight

_In Settings UI: yes._ Settings → General, under **Output score**.

|  |  |
| --- | --- |
| **Default** | 0.5 |
| **Range** | 0.0 to 1.0 |
| **Type** | Decimal number |

**What it does.** Scales review-credit — effort from PRs a developer formally reviewed by approving them or requesting changes — relative to authored PRs in the [Output Score](/gk-insights/ai-adoption-output-output-score) formula:

```
Output Score = Merged PR Weight × SUM(PR effort) + Direct Commit Weight × SUM(direct commit effort) + Review Weight × SUM(reviewed-PR effort)
```

* **0.0** — review work is ignored entirely (the review-credit term disappears from the score)
* **0.5** (default) — a reviewed PR counts half its effort
* **1.0** — a reviewed PR counts its full effort

#### When to change it

* Lower it toward 0 if you do not want review activity contributing to Output Score.
* Raise it toward 1 if review is a first-class deliverable on your team and you want senior reviewers' work reflected at full weight.

**Affects:** [Output Score](/gk-insights/ai-adoption-output-output-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### Exclude Chore from Output Score

_In Settings UI: yes._ Settings → General, under **Output score**.

|  |  |
| --- | --- |
| **Default** | On (chores excluded) |
| **Type** | Boolean toggle |

**What it does.** When **on**, Chore-category PRs and commits are subtracted from the _effort_ side of the Output Score. The displayed PR and direct commit _counts_ still include chores — only the effort sums change.

Which categories count as Chore is set by the **Chore** flag in [Work categories](#work-categories).

**Why counts still include chores.** If a developer's window is all chores (for example, a sprint of dependency bumps), the developer stays visible in the developer table. The Output Score dips, but the count cell still says "5 PRs, 12 direct commits". The Output Score tooltip shows you the chore subset that was subtracted.

**When to turn off.** Rarely. The default reflects most orgs' definition of "real output". Turn off if you've explicitly decided chores are part of how you measure delivery — for example, for an SRE team where dependency upgrades _are_ the job.

**Affects:** [Output Score](/gk-insights/ai-adoption-output-output-score), and downstream [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### Exclusion rules

_In Settings UI: yes._ Settings → General, under **Output score**.

|  |  |
| --- | --- |
| **Default** | No rules |
| **Type** | List of rules, each with an on/off toggle |

**What it does.** Leaves matching pull requests out of the [Output Score](/gk-insights/ai-adoption-output-output-score) — for example, release merges into `master`. A matching PR adds no effort to Output Score and is left out of the org benchmark, and its reviewers get no review credit for it. It still counts toward its author's merged pull requests, and metrics outside Output Score are unaffected.

**How to add a rule.** Click **Add rule** and choose **Blank rule**, or start from a preset: **GitFlow release PRs**, **Back-merge PRs**, or **Bot authors**. A preset fills in the form for you to adjust. Then fill in:

* **Name** — up to 100 characters (for example, "Release merges").
* **Repositories** — **All repositories**, or **Selected repositories** to pick specific ones.
* **Target branch** — the branch the PR merges into (for example, `master`).
* **Source branch** — the branch the PR comes from (for example, `release/*`).
* **Title** — the PR's title (for example, `Release *`).
* **Author** — the login of the PR's author on any of their git provider accounts (for example, `svc-*`).

Enter at least one branch, title, or author; a field left empty matches anything. Use `*` to match any characters. As you fill in the rule, the form shows how many merged pull requests it matches over the last 90 days and lists the most recently merged ones, each with a link to the pull request, its title, its author, and its merge date. Click **Save rule**.

**Managing rules.** The rules table lists each rule's name, its **Conditions** (branches, title, and author), repositories, and who last updated it. Use the **On** toggle to turn a rule off without deleting it, and **Edit** or **Delete** to change or remove it. Changes save immediately — no **Save changes** click needed — and apply to every time period, not just new activity. A rule limited to selected repositories whose repositories have all been removed matches nothing; open **Edit** and pick repositories to use it again.

**Seeing who changed a rule.** Owners and admins see a **Change history** button (clock icon) on each rule. It lists the rule's changes, newest first, with who made each change, when, and what changed. Select **Open the audit log** to go to the [Audit Log](/gk-insights/ai-adoption-audit-log).

**Seeing what a rule excluded.** In the [Output Score](/gk-insights/ai-adoption-output-output-score) drill-down, a pull request that a rule leaves out carries an **Excluded** badge. Hover the badge to see the name of the rule.

**Counting one pull request anyway.** To count a rule-excluded pull request in Output Score, click **Count anyway** beside its **Excluded** badge in the drill-down. The badge changes to **Counted (override)**; click **Apply rule** to leave the pull request out again. **Count anyway** is available on GitHub and Bitbucket pull requests. Anyone who can manage Insights data, including Leads, can use it. To see who made each change and when, expand the pull request and select the history button beside **Report** to open **PR decision history**.

**Affects:** [Output Score](/gk-insights/ai-adoption-output-output-score), [Output Norm](/gk-insights/ai-adoption-output-output-score), and downstream [AI Tier](/gk-insights/ai-adoption-agentic-ai-tier).

---

### AI-to-Commit Correlation Window

_In Settings UI: yes._

|  |  |
| --- | --- |
| **Default** | 30 minutes |
| **Range** | 1 to 60 minutes |
| **Type** | Whole number (minutes) |

Labeled **"AI Correlation Window (minutes)"** on Settings → General, under **Scoring baseline**.

**What it does.** Sets how close an AI coding session must be to a commit for that work to count as AI-assisted. A direct commit is flagged AI-assisted when its author had AI activity within this window of the commit. A PR is flagged when the author of any of its commits had AI activity within this window of that commit; AI activity elsewhere in the PR's life does not count. A wider window links more activity to AI; a narrower one is stricter. Two signals ignore this window: an AI co-author trailer, and GitHub Copilot code (from the GitHub Copilot connection) that the author accepted or added on the commit's UTC day.

#### Why you'd raise or lower it

* **Narrower (under 30 minutes):** Your team finds the default over-attributes — developers who happened to have an AI session open get credited for changes they wrote without AI.
* **Default (30 minutes):** A practical middle ground for most teams.
* **Wider (up to 60 minutes):** Your developers prompt AI well before they commit, and the default misses that work.

**Changing it recalculates AI-assisted metrics for past periods**, not just new activity, so the AI-assisted status of past PRs and commits — and the AI-Assisted % values built on it — shift to match the new window.

**Affects:** [AI-Assisted Percentage](/gk-insights/ai-adoption-impact-cost-ai-assisted-percentage), and the **AI** badge shown in PR drill-down tables.

---

### Ignore reviews from bot accounts

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | Off |
| **Type** | Checkbox |

**What it does.** When on, a review left by a bot account is not treated as a human review, so it does not stop the clock on pickup time, review time, cycle time, or first response time. When off (the default), a bot's review counts like any other review.

Turning the setting on recalculates those times for past PRs as well as new ones.

**Affects:** [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) — its Pickup and Review phases and the total — and first response time.

---

### Count direct commits in PRs / Dev / Week

_In Settings UI: yes._ Settings → General, under **Scoring baseline**. Only users who can change settings can turn it on or off. Others see it read-only.

|  |  |
| --- | --- |
| **Default** | On |
| **Type** | Checkbox |

**What it does.** Sets whether direct commits count in these figures:

* **On** (the default): Throughput, PRs / Dev / Week, and Avg Changes / Developer include direct commits alongside merged PRs.
* **Off**: Throughput, PRs / Dev / Week, and Avg Changes / Developer count merged PRs only, and charts hide their **Direct commits** series.

With the [**Linked to an issue**](/gk-insights/ai-adoption-first-dashboard#set-the-scope-first) filter on, they count merged PRs only either way. The change applies when you click **Save changes**.

**Affects:** [Throughput](/gk-insights/ai-adoption-output-throughput), and the **PRs / Dev / Week** tile and **Avg Changes / Developer** chart on the [Board Metrics report](/gk-insights/ai-adoption-dora-metrics), which comes from a template under [Reports](/gk-insights/ai-adoption-reports).

---

### Developer Hourly Rate

Labeled **"Developer Hourly Rate ($)"** on Settings → General, under **Scoring baseline**. _In Settings UI: yes._

|  |  |
| --- | --- |
| **Default** | $75 / hour |
| **Range** | Greater than $0 |
| **Type** | Currency |

**What it does.** The organization's hourly rate, used to calculate ROI on the AI Impact page for every developer who does not have their own hourly rate. To give a developer their own rate, set it in Settings → Developers — see [Per-developer hourly rate](#per-developer-hourly-rate). The AI Impact page turns "additional hours per developer per week" into a dollar figure with it:

```
ROI = (throughput speedup − 1) × working hours per week × sum of developer hourly rates / total AI spend
```

Each developer in the sum counts at their own hourly rate if they have one, and at this organization rate otherwise.

**How to set it.** Use your fully-loaded internal developer cost rate (salary × benefits × overhead, divided by working hours). Most orgs land between $50 and $200/hour. If you do not have a precise number, the default $75 is a reasonable industry midpoint for a senior individual contributor.

**Affects:** [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift) dollar figures and the AI Impact ROI cards.

---

### Working Hours Per Week

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | 40 hours |
| **Range** | 1 to 80 |
| **Type** | Number (hours) |

**What it does.** The standard work week for your organization. The AI Impact page uses it to turn throughput gains into hours and dollars saved per developer: the speedup over the baseline, minus 1, times this value gives the additional hours per developer per week. Set it to your org's real standard week (for example, 37.5 or 35) so the hours and dollar figures reflect it.

**Affects:** [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift) — Additional Hours/Dev/Week, Additional $/Week — and the AI Impact ROI cards.

---

### Baseline Period

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | Set automatically, where it can be detected, to a month about 90 days before your organization first connected a repository; otherwise empty until you pick a month |
| **Type** | Month and year |

**What it does.** Sets the reference month used as the pre-AI baseline on the AI Impact page. Time saved and speedup are measured against this month: the all-developer median cycle time from this month is the pre-AI benchmark.

**When to change it.** Pick a different month if:

* Your AI rollout started later than the detected month, and you want to compare against a month just before the rollout.
* The detected month was unusual (a holiday month, a reorg, a release freeze) and would skew the comparison.
* You launch a new AI tool and want uplift measured from a specific pre-launch month.

**Affects:** [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift), the AI Impact time-saved and ROI cards.

---

### Cycle Time Max Days

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | 30 days |
| **Range** | 1 to 365 |
| **Type** | Whole number (days) |

**What it does.** Caps the PR cycle-time lookback window. PRs whose work-start-to-merge duration exceeds this value are left out of cycle-time analytics, comparison, and team readiness views.

**When to change it.** Raise it if your team routinely works on PRs that stay open longer than 30 days and you want them counted. Lower it if long-running outliers still dominate your averages.

**Affects:** [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) and its phase breakdown, the cycle-time comparisons on the AI Impact page, and team readiness views.

---

### Cycle Time Start Signal

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | Not set |
| **Range** | In progress, First commit, or Created |
| **Type** | Dropdown |

**What it does.** Sets when the clock starts for [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) and [Lead Time](/gk-insights/ai-adoption-dora-lead-time) across every view:

* **In progress** — the earlier of the first commit and the linked issue moving to in progress.
* **First commit** — the first commit on the PR.
* **Created** — when the PR or issue was created.

**Not set.** While the field shows **Not set**, Cycle Time starts at in progress and Lead Time starts at first commit. Once you choose a start signal and save, the field has no option to return to **Not set**; pick another signal instead.

**Affects:** [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) and [Lead Time](/gk-insights/ai-adoption-dora-lead-time) on every page, including the headline Cycle Time card and the Speed column on the Teams table.

---

### Cycle Time Unit of Work

_In Settings UI: yes._ Settings → General, under **Scoring baseline**.

|  |  |
| --- | --- |
| **Default** | Pull request |
| **Range** | Pull request or Issue |
| **Type** | Dropdown |

**What it does.** Sets what the headline Cycle Time and Lead Time measure:

* **Pull request** — times each PR.
* **Issue** — times each resolved issue across its linked PRs. Cycle Time ends when the issue is resolved, and Lead Time ends when the last of its PRs is released.

Breakdowns, drill-downs, and scores always use pull requests, whichever unit you choose.

**Affects:** The headline [Cycle Time](/gk-insights/ai-adoption-flow-cycle-time) and [Lead Time](/gk-insights/ai-adoption-dora-lead-time) figures.

---

### GitKraken Insights for Developers

_In Settings UI: yes._ Settings → General, under **Access to Insights**.

|  |  |
| --- | --- |
| **Default** | Off |
| **Type** | Checkbox ("Turn on for everyone in the organization") |

**What it does.** Gives members of your organization who do not have org-wide access to Insights their own [GitKraken Insights for Developers](/gk-insights/ai-adoption-insights-for-developers) page: where their AI spend goes, the sessions and models they use, and how ready the repositories they work in are for agents. Turning it on lets each person see their own data in the organization; it does not give anyone access to another person's data. Owners, Admins, and Leads already see everyone's data on the org-wide pages, so the personal page is not offered to them. When the setting is off, the personal page is not available to anyone.

A member with no synced AI activity yet sees a **No adoption data to show** message on the page until their activity syncs.

**Who can change it.** Only an organization owner or admin. Other roles — including roles that can change the rest of the General settings — see the checkbox disabled, with a note saying so.

**Affects:** Access only. It does not change any score or metric.

---

### AI cost rates

_In Settings UI: yes._ Settings → General, under **AI cost rates**. Shown only to users who can change settings.

|  |  |
| --- | --- |
| **Default** | 1× for every provider (no adjustment) |
| **Range** | Greater than 0, up to 10, with up to 4 decimal places |
| **Type** | Multiplier per provider, with an effective-from date |

**What it does.** Adjusts estimated AI costs to match what you pay each provider — for example, after a negotiated discount. Each provider's estimated costs are multiplied by its rate: use 0.8 for a 20% discount, or 1 for no adjustment. The section lists **Claude Code** (includes Cowork), **Codex**, **Cursor**, **Copilot**, **OpenCode**, and **Gemini**, plus **Devin** when the Devin connection is turned on for your organization (available on request — contact your GitKraken account team). Each row shows the current multiplier, a **Default** or **Custom** badge, and — for a custom rate — the date it has applied since.

**How to change a rate.** Click **Edit** on the provider's row, then set:

* **Multiplier** — estimated costs are multiplied by this value.
* **Effective from** — the first day the multiplier applies. Dates are in UTC, and must be today or earlier. Saving again for the same date replaces that date's multiplier.

Click **Save rate**. The change saves immediately — no **Save changes** click needed. If you pick a date in the past, the form warns you that the provider's cost figures from that date onward (or up to the next rate change) will be recalculated with the new multiplier.

**Default rates.** Click **Default rates** on a provider's row to see the rates Insights uses to estimate that provider's cost before your multiplier applies, with model prices in USD per 1M tokens. For Copilot, the list includes Business seat and Enterprise seat prices; the [GitHub Copilot connection](/gk-insights/ai-adoption-connect-ai-tools#github-copilot) sets which plan applies to developers whose plan GitHub does not return. For a tool whose provider reports the cost, the dialog says that no rates are applied.

**History and reset.** **History** lists every rate change for a provider, with when it was made, and lets you delete one. Each multiplier applies from its date until the next change. Deleting a change recalculates the cost figures it covered with the previous multiplier, or with 1 if there's no earlier change. **Reset to default** sets the provider back to 1× from today.

**How to spot an adjusted figure.** A cost figure that includes a custom rate for the selected period shows an **Adjusted** badge, or a small icon in narrow table column headers. Hover it to see which providers' custom rates the figure includes. The badge names the providers, never the rate. When an exported CSV includes an adjusted cost, its header rows include a **Note** row: "Costs include your organization's custom AI cost rates for:" followed by the providers.

**Affects:** Every AI spend figure built from estimated provider costs — including [Spend by Tier](/gk-insights/ai-adoption-impact-cost-spend-by-tier), total AI spend, and the AI Impact ROI cards that divide by it.

---

### Copilot cost source

_In Settings UI: yes._ Settings → General, under **Copilot cost**. Shown to organization owners and admins when your organization has both the [GitHub Copilot connection](/gk-insights/ai-adoption-connect-ai-tools#github-copilot) and synced [GitHub Copilot OpenTelemetry](/gk-insights/ai-adoption-connect-otel#github-copilot-opentelemetry) data.

|  |  |
| --- | --- |
| **Default** | None chosen |
| **Range** | **Copilot API (PAT)** or **OpenTelemetry** |
| **Type** | Radio buttons |

**What it does.** Chooses which Copilot connection GitKraken Insights uses for Copilot cost figures:

* **Copilot API (PAT)** — the estimate from the GitHub Copilot connection.
* **OpenTelemetry** — the cost reported through Copilot OpenTelemetry. Developers with no Copilot OpenTelemetry cost recorded show $0 Copilot cost, with a warning icon beside their **Token Usage Value** on the Developers table and their **Token Usage** on [GitKraken Insights for Developers](/gk-insights/ai-adoption-insights-for-developers). Hover the icon to read "No Copilot OpenTelemetry cost recorded for this developer".

Until you choose, each developer's Copilot cost comes from OpenTelemetry when they have any in the selected period, and from the Copilot API estimate otherwise. Your choice saves as soon as you select it — no **Save changes** click needed.

**Affects:** Copilot cost only, in every AI spend figure that includes it, such as **Token Usage Value**.

---

## Developers settings

On Settings → Developers, set per-developer hourly rates, choose each developer's visibility, review suggested merges, map unmatched names, and check who has set up Agent OTel Data.

### Per-developer hourly rate

_In Settings UI: yes._ Settings → Developers — open a developer with **Edit**, or select several developers and use the **Hourly rate** bulk action.

|  |  |
| --- | --- |
| **Default** | Empty (uses the organization's Developer Hourly Rate) |
| **Range** | 0.01 to 100,000, up to 2 decimal places |
| **Type** | Currency, per developer |

**What it does.** Labeled **Hourly rate ($)** on the developer's edit form. Sets this developer's own rate for cost and ROI on the AI Impact page, in place of the organization's [Developer Hourly Rate](#developer-hourly-rate). Leave it empty to use the organization rate.

**When to set it.** When your developers' loaded costs differ enough — by location, level, or contractor status — that one org-wide rate would distort the ROI figure.

**Affects:** [Productivity Uplift](/gk-insights/ai-adoption-impact-cost-productivity-uplift) dollar figures and the AI Impact ROI cards. When developers have their own rates, the hourly rate shown on the AI Impact page is the average across the developers counted.

---

### Developer visibility

_In Settings UI: yes._ Settings → Developers, in the **Visibility** column — or select several developers and use the **Include**, **Hide**, or **Exclude** bulk action.

|  |  |
| --- | --- |
| **Default** | Included; developers inactive at your first import can start Hidden (below) |
| **Type** | One of Included, Hidden, or Excluded, per developer |

**What it does.** Controls whether a developer appears in lists and counts in metrics:

* **Included** — the developer appears in lists and counts in metrics.
* **Hidden** — the developer is kept out of lists but still counts in metrics. Their pull requests and commits still appear in drill-downs and [Data Explorer](/gk-insights/ai-adoption-data-explorer), with the author shown as **Hidden**. Data Explorer's search and **Author** filter do not match hidden developers. In the **Developer Breakdown** on the [CapEx / OpEx page](/gk-insights/ai-adoption-impact-cost-capex-opex#where-it-appears), each hidden developer is a **Hidden** row that keeps its numbers but has no per-developer breakdown.
* **Excluded** — the developer is dropped from both lists and metrics. Use it for accounts that are not people, such as AI code-review bots.

**Inactive developers start Hidden.** When your organization's first import from its git providers finishes, Insights can set developers with no recent activity in the imported history to **Hidden**. Developers whose visibility you already set, and developers on a team, keep their visibility. Hidden developers still count in metrics. To show one in lists again, set it to **Included**.

**Bot accounts.** Most bot accounts are excluded automatically. In the roster, a **Bot** badge marks each account that is not a person: a bot, AI agent, service account, or AI tool activity that cannot be attributed to anyone. If a bot account has no badge and you do not want its work to count, exclude it yourself.

**Unknown authors.** Pull requests and commits whose author cannot be identified, such as a deleted user's, are grouped under **Unknown authors**. It starts excluded, so its work does not count, and it has no **Bot** badge. To see it, add **Excluded** to the **Visibility** filter.

**Marking bots.** Owners and admins can correct the **Bot** badge. In a developer's row, select **Mark as a bot**, or **Mark as not a bot** for an account that is really a person. To relabel several at once, select them and use **Mark as a bot N** or **Mark as not a bot N**. Automatic detection never changes a label an admin set. Marking an account as a bot does not exclude it: bots still count in metrics until you exclude them, so the message that confirms the change offers **Exclude**.

**Finding excluded developers.** The roster shows Included and Hidden developers by default, so an excluded developer drops out of view. To see excluded developers again — for example, to include a bot whose work should count — add **Excluded** to the **Visibility** filter. Clearing the filter returns it to the default. When a change moves a developer out of the current view, a message confirms the change and offers **Undo**.

**Filtering by type.** When the roster has any bot accounts, a **Type** filter appears beside **Visibility**, with **All**, **People**, and **Bots**. **Bots** lists bot accounts of every visibility, so the **Visibility** filter is turned off while it's selected; set **Type** back to **All** to filter by visibility again.

**Affects:** Every list and metric that includes developers — the developer table, team rosters, and the scores and team metrics built from them. A visibility change applies to dashboards right away.

---

### Suggested merges

_In Settings UI: yes._ Settings → Developers. Merge suggestions are for owners and admins only. Issue tracker assignee suggestions are shown to anyone who can manage Insights data, including Leads.

When one person shows up as several developer records — for example, a different email or login on each git provider or AI tool — GitKraken Insights suggests merging them. Settings → Developers shows **N suggested merges · Review** when it has suggestions. When Insights can also match an [unmatched issue tracker assignee](#unmatched-names) to a developer, the button adds that count, as in **N suggested merges · M assignee suggestions · Review**.

**How to review them.** Click **Review** to open the suggestions:

* **Ready to merge** — groups that match exactly. Their records are already selected.
* **Needs your review** — likely matches for you to check.

Each suggestion shows the evidence for it, such as the same email, the same login on a provider, or a similar name. Select the groups you want, click **Merge selected**, then confirm with **Merge records**. Merging keeps one record and folds the others into it. An owner or admin can undo a merge later (see **Undoing a merge**, below).

**Dismissing a suggestion.** Owners and admins can dismiss a group that is not the same person, so it stops being suggested. In the review sheet, click **Dismiss suggestion** (the crossed-out eye) on the group. **Suggestion dismissed** appears at the bottom of the list, with **Undo** for your most recent dismissal.

**Restoring a dismissed suggestion.** Owners and admins can bring back an earlier dismissal:

1. Close the review sheet.
2. On Settings → Developers, click **Dismissed suggestions (N)**. The link shows only while at least one suggestion is dismissed.
3. Click **Restore** on the group. It is suggested again the next time you review suggested merges.

Each dismissal and restore appears in the [Audit Log](/gk-insights/ai-adoption-audit-log) as **Dismissed** or **Restored**.

**Approving assignee suggestions.** In the review sheet, **Issue tracker assignee suggestions** lists each suggested match: the **Issue tracker assignee** email, the **Suggested developer**, and an **Example issue**. Click **Approve** to map the email to that developer, the same as mapping it under [Unmatched names](#unmatched-names).

**Undoing a merge.** Owners and admins can separate a merged developer again:

1. In Settings → Developers, open the kept developer with **Edit**. Under **Merged developers**, each record merged into it is listed with its merge date.
2. Click **Unmerge** on a record.
3. Click **Unmerge** again to confirm.

That developer becomes separate again. Their pull requests, commits, reviews, teams, and other activity move back to them, and AI usage for both developers updates within the hour. Merges made before unmerging was available cannot be undone, and have no **Unmerge** button.

**Bots and people cannot be merged.** When you merge a bot account with a person, Insights stops the merge and tells you why. When the bot account is really that person, select **Mark as not a bot** on it first (see [Developer visibility](#developer-visibility)), then merge.

**Finding more matches.** Click **Find merges** (or **Find more merges** when suggestions are already listed) to use GitKraken AI to process your developer records and look for more possible merges. Finding more merges is available only when your organization has AI features enabled. GitKraken AI cannot search for more merges on every roster — the sheet tells you when it cannot.

**The suggested-merges banner.** When suggestions are waiting, owners and admins also see a banner on other Insights pages that opens the same review. To dismiss the banner, click its close button. The banner comes back when more records become mergeable, or after a while if suggestions are still waiting. The count stays available on the Developers settings page either way.

**Affects:** The developer roster. A merge combines the selected records into one developer.

---

### Unmatched names

_In Settings UI: yes._ Settings → Developers, above the roster. Shown to anyone who can manage Insights data, including Leads. The cards appear only when there are names to map.

Some names from your connected sources match no developer on your roster. Settings → Developers lists them in two collapsed cards:

* **Unmatched issue tracker assignees (N)** — issue tracker assignee emails, each with an example issue. Map one to a developer so its bugs count toward that developer's team in quality reports such as [Change Failure Rate](/gk-insights/ai-adoption-dora-change-failure-rate).
* **Unmatched time-off names (N)** — names from your time-off calendar. Map one to a developer so that person's time off counts toward their availability.

**How to map a name.** Expand the card, pick the developer in **Search developers…** on the name's row, and click **Map**. When Insights suggests a developer for an assignee, you can approve the match from the review sheet instead (see [Suggested merges](#suggested-merges)). To ignore a name instead, choose **Dismiss** in the same picker, then click **Dismiss**. A dismissed name is hidden for good: a dismissed assignee's bugs never match a developer automatically, even one added later, and a dismissed calendar name's time off is ignored. You cannot undo a dismissal on this page.

**Affects:** Which team a customer bug counts toward in [Change Failure Rate](/gk-insights/ai-adoption-dora-change-failure-rate) and the other quality reports, and which developers are marked on time off.

---

### Agent OTel Data setup

_In Settings UI: yes._ Settings → Developers, in each developer's expanded row. Shown to anyone who can view the roster. Only owners and admins can dismiss or restore a line.

Once any developer on the roster has sent data from an agent through [Agent OTel Data](/gk-insights/ai-adoption-connect-otel), the roster shows who has set that agent up. Expand a developer's row, or click **Expand all**, to see one line per agent, such as **Claude Code OTel**, with its status:

* **Sending data** — the developer has sent data from this agent.
* **Not set up** — no data from this agent for this developer yet. Bot accounts never show this status.
* **Dismissed** — an owner or admin dismissed the **Not set up** status.
* **Dismissed, but sending data** — the status was dismissed, and the developer has since sent data from this agent.

**Filtering by setup.** An **OTel setup** filter appears beside **Visibility**, with a **Set up** and a **Not set up** option for each agent the roster has data from, such as **Claude Code · Set up**. **Set up** lists developers who have sent data from the agent, including those with a dismissed line. **Not set up** lists those still showing **Not set up**.

**Dismissing and restoring.** Owners and admins see **Dismiss** on a **Not set up** line and **Restore** on a dismissed line. Each change is recorded in the [Audit Log](/gk-insights/ai-adoption-audit-log).

**Affects:** Only what the roster shows. Dismissing or restoring a line does not change any metric.

---

## Departments settings

Settings → Departments shows your organization structure in three columns: **Business units**, the **Departments** in the selected business unit, and the **Teams** in the selected department. Use **Search departments or teams** to find one. The Team filter on Insights pages follows this structure: it groups teams by business unit, then by department.

_In Settings UI: yes._ Changing the structure requires permission to manage organization settings. Without it, you see the structure read-only, with a note to ask an organization admin or owner.

### Business units

A business unit groups departments. The **Business units** column lists **All departments**, each business unit, and **Unassigned** for departments that do not belong to a business unit.

* **Create one.** Click **New business unit**, name it, and optionally choose its departments. A department belongs to one business unit at most, so adding a department here moves it out of any other business unit.
* **Rename or delete one.** Use the business unit's menu. Deleting a business unit deletes no departments or teams; its departments are left with no business unit.

### Departments

A department groups teams. The **Departments** column lists the departments in the selected business unit, plus **No department** for teams that are not in a department.

* **Create one.** Click **New department**, name it, and optionally choose its teams. You can create an empty department and add teams later.
* **Move one to another business unit.** Use the department's menu and choose a **Business unit**, or choose **No business unit**.
* **Rename or delete one.** Use the department's menu. Deleting a department deletes no teams; its teams become unassigned (**No department**).
* **Make one the default.** Owners and admins can choose **Set as default** in the department's menu. See [Default Department](#default-department).

### Teams in a department

Select a department to see its teams. Click **Add teams** to add more, or remove a team from the department. Removing a team from a department does not delete the team; it moves to **No department**. To create or edit the teams themselves, use Settings → Teams.

**Affects:** How teams are grouped in the Team filter, and which teams the [Default Department](#default-department) setting selects.

### Default Department

_In Settings UI: yes._ Settings → Departments, in a department's menu. Owners and admins only.

|  |  |
| --- | --- |
| **Default** | None |
| **Type** | One department, marked **Default** |

**What it does.** Pre-selects the teams in this department in the filter bar the first time a user opens the dashboard. After a user picks a different team selection, their own selection applies instead.

**How to set it.** Open the department's menu and choose **Set as default**. The department shows a **Default** badge. To clear it, choose **Remove as default** in the same menu.

**When to set it.** Use this to anchor the dashboard to the largest, most-watched department in your org. Engineering leadership usually picks "Engineering" or the equivalent rolled-up group.

**Affects:** The initial view on **By Team**, **By Developer**, [reports](/gk-insights/ai-adoption-reports), and every other page with a team filter.

---

## Data visibility settings

On Settings → Data visibility, owners and admins can limit each Lead to data for the teams they assign that Lead. Owners and admins always see data for the entire organization.

### Limit Leads to their assigned teams

Labeled **"Limit Leads' data visibility to their assigned teams' activity"** on Settings → Data visibility. _In Settings UI: yes._ The page appears in the Settings sidebar only for users who can change settings (organization owners and admins).

|  |  |
| --- | --- |
| **Default** | Off |
| **Type** | Toggle |

**What it does.** While it is off, every member with the Lead role can see all data, and the page notes that visibility controls are not active. When it is on, each Lead sees only data for the teams assigned to them. Pages that cannot be limited to assigned teams are hidden from Leads.

**How to turn it on.** On Settings → Data visibility:

1. Assign each Lead's teams (see [Lead team assignments](#lead-team-assignments)).
2. Turn on the toggle.
3. Click **Turn on** to confirm. If any Lead's assignments include no teams, the confirmation warns you that they will see no team data.

**How to turn it off.** To stop limiting Leads:

1. Turn off the toggle.
2. Click **Turn off** to confirm.

Team assignments are kept, and they apply again when you turn the setting back on.

**Affects:** What Leads can see across GitKraken Insights. See [Who can view Insights](/gk-insights/ai-adoption-security-permissions#who-can-view-insights).

### Lead team assignments

The **Leads** list on Settings → Data visibility shows every member with the Lead role who has joined your organization. An invited Lead appears once they accept the invitation. For each Lead it shows:

* **Assignment** — the business units, departments, and teams assigned to the Lead.
* **Sees** — the number of teams the Lead sees. For a Lead whose assignments include no teams, it shows **Whole organization** while the setting is off and **No teams** while it is on.

To give someone the Lead role, select **Manage roles on Users**. While your organization has no Leads, the page shows **No Leads yet** with a **Go to Users** button instead.

**How to assign teams.** In the **Leads** list:

1. On the Lead's row, click **Assign teams**, or **Edit assignments** for a Lead who already has some.
2. Pick any mix of business units, departments, and teams. Selecting a business unit or department also gives the Lead every team within it, including teams added later. The dialog shows which teams the Lead will see.
3. Click **Save**.

---

## Categorization settings

On Settings → Categorization, define the work categories that GitKraken Insights sorts pull requests and commits into.

### Work categories

_In Settings UI: yes._ Settings → Categorization. The page appears in the Settings sidebar only for users who can change settings.

|  |  |
| --- | --- |
| **Default** | Feature, Enhancement, Bug Fix, Refactor, Chore |
| **Range** | Up to 20 categories |
| **Type** | List of categories |

**What it does.** Defines the categories GitKraken Insights sorts every PR and direct commit into. Each category has a **name** (up to 50 characters), a **description** (up to 2,000 characters) that says what belongs in it, and three flags:

* **CapEx** — work in this category counts as CapEx in the [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex). Unflagged categories count as OpEx.
* **Chore** — work in this category is what [Exclude Chore from Output Score](#exclude-chore-from-output-score) leaves out.
* **Customer evidence** — work in this category is capitalized unless it shows evidence of being customer-reported, in which case it's expensed.

In the defaults, Feature, Enhancement, and Refactor are flagged CapEx; Chore is flagged Chore.

**Changing the list.** Rename or reword categories, change their flags, or add new ones, then save. Deleting a category may ask you to choose another category to move its items to. Every save creates a new version; the **History** table lists each version, who saved it, and its categories, and you can open any version to see it.

**Changing a description re-classifies existing work.** When you save a changed description, GitKraken Insights re-classifies existing pull requests and commits against the new descriptions. A banner on the page shows how many items are still being re-classified, and charts update as items finish. Until it finishes, the **Applying your changes** banner on Insights pages also lists **Categorization** if you opened Settings → Categorization earlier in the same browser tab, without reloading. If re-classification stalls, only the Categorization page shows it.

**Affects:** [CapEx / OpEx Split](/gk-insights/ai-adoption-impact-cost-capex-opex), [Output Score](/gk-insights/ai-adoption-output-output-score) (through the Chore flag), and the category shown on PRs and commits throughout the dashboard.

---

## Repositories settings

Settings → Repositories lists every repository GitKraken Insights syncs, with its **Team**, **Readiness**, and **Score**. Use **Search repositories** to find one, then select a repository to change its teams or its readiness checks. To change several at once, select them and use **Bulk edit**. For what the readiness checks measure, see [Repositories](/gk-insights/ai-adoption-repositories).

<figure>
  <img src="/wp-content/uploads/gki-settings-repositories-team-assignment-01-v6@2x.png" class="help-center-img img-bordered" alt="The Team assignment panel, with the Growth and Platform teams chosen under Teams and the Defect owner picker set to Growth." />
  <figcaption>Settings → Repositories — assigning a repository to two teams, with one of them as its Defect owner.</figcaption>
</figure>

### Team assignment

_In Settings UI: yes._ Settings → Repositories — select a repository to open its **Team assignment** panel, or select several and use **Bulk edit**.

|  |  |
| --- | --- |
| **Default** | No team assigned (the team is inferred from contributions) |
| **Type** | One or more teams per repository |

**What it does.** Says which teams a repository belongs to. With no team assigned, GitKraken Insights infers the team from who contributed to the repository over the last 90 days, and the **Team** column marks it **Inferred**. Assigning a team replaces the contribution-based one, and the column marks it **Assigned**. The assigned teams drive the Team column and the team filters on the [Repositories](/gk-insights/ai-adoption-repositories) page. A repository assigned to only one team credits its work to that team. A repository assigned to several teams credits each team with only that team's members' pull requests, commits, reviews, and releases. Per-developer figures such as Throughput count only the members' own work for a team, department, or business unit.

**Release credit.** A release counts for every team whose pull requests it shipped, plus the repository's team: its only assigned team, or, with no team assigned, the team with the most contributors.

**How to assign teams.** Select a repository, choose one or more **Teams**, and click **Apply**. To change several repositories at once, select them, use **Bulk edit** (**Bulk assign teams** if you can only assign teams), choose **Add** or **Remove** as the **Action**, choose the teams, and click **Apply**. Bulk **Add** and **Remove** change only the teams you choose, and leave each repository's other teams in place.

If the repository currently appears under a team only because of contribution history, the assignment removes it from that team's repository, readiness, and coverage views. Insights asks you to confirm with **Assign anyway**. To go back to the inferred team, remove every assignment; contribution inference takes over again.

**Defect owner.** When a repository is assigned to more than one team, pick one of them in **Defect owner**. Critical defects you log manually for the repository are recorded under that team, so they count toward its change failure rate and bug escape rate. Otherwise, each assigned team gets only its own members' pull requests, commits, reviews, and releases. Readiness, ownership, and coverage count for every assigned team. Being the Defect owner adds no release credit. Leave it on **No override — use contribution** to let contributions decide.

**Who can assign teams.** Anyone who can manage Insights data, including Leads who cannot change organization settings. Editing readiness checks still requires permission to manage organization settings. Without either, you see the page read-only, with a note to ask an organization admin or owner.

**Affects:** Which teams get credit for each repository's work in team filters and breakdowns, on the [Repositories](/gk-insights/ai-adoption-repositories) page, and in delivery metrics such as releases and [Change Failure Rate](/gk-insights/ai-adoption-dora-change-failure-rate).

---

### Readiness checks

_In Settings UI: yes._ Settings → Repositories — select a repository and use **Edit checks**, or select several and use **Bulk edit**.

|  |  |
| --- | --- |
| **Type** | Enabled or Disabled, per check and repository |

**What it does.** Turns individual readiness checks on or off for a repository — for example, a check that cannot detect how your team works. Skills managed outside the repository, such as in dev containers or user-level config, cannot be detected, so you can disable the **Skills / Commands** check for those repositories. In the bulk editor, a check left on **No change** keeps each repository's current value. Each group of checks also has **Enable all**, **Disable all**, and **Reset**.

**Who can change them.** Changing readiness checks requires permission to manage organization settings.

**Affects:** The repository's readiness on the [Repositories](/gk-insights/ai-adoption-repositories) page.

---

## Related reading

* [Playbook — Set tier weights for your org's maturity](/gk-insights/ai-adoption-playbook-tier-weights)
* [Playbook — Roll out AI tooling with the Adoption Score](/gk-insights/ai-adoption-playbook-ai-rollout)
