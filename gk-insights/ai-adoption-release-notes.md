---
title: "What's new in GitKraken Insights"
description: "Weekly release notes for GitKraken Insights: new features, improvements, fixes, and features available on request."
product: GitKraken Insights
content_type: release-notes
audience: all
plan_required: GitKraken Insights
status: GA
llms_include: false
taxonomy:
    category: gk-insights
custom_fields:
    card_color: pink
    card_description: See what changed in Insights each week
    card_icon: news
    layout: release-notes
    nav_category: release-notes
    nav_label: Release notes
    nav_order: 15
    nav_parent: ""
    page_type: index
---
<kbd>Last updated: December 2026</kbd>

Each entry lists what changed in GitKraken Insights during the week before its date: new features, improvements, and fixes available to every customer. Features available on request are listed separately, and appear again when they become available to everyone.

---

<a id="release-2026-12-28"></a>
## Monday, December 28, 2026

Changes from December 21 to December 27, 2026.

### New

- **See who has set up agent telemetry.** In Settings → Developers, expand a developer to see, for each agent your organization collects Agent OTel Data from, whether they are Sending data, Not set up, or Dismissed. Filter the list by OTel setup to find the gaps. Owners and admins can Dismiss a gap that is intentional, or Restore it, and the Audit Log records the change.
- **Map unmatched issue keys to a project.** Owners and admins can now choose the project an unmatched issue key counts under on CapEx / OpEx. Click a linked issue key with a dotted underline, pick a project, and select Map: every unmatched key with that prefix then counts under that project, in past and future work. Review or undo mappings from Mapped keys on the By project view.

### Improvements

- **GitHub Copilot desktop app in Copilot telemetry.** The GitHub Copilot setup now covers the Copilot desktop app: developers set the same variables for it as for Copilot CLI and VS Code, and its sessions appear together with Copilot CLI sessions. On a developer's Developer Environment tab, the GitHub Copilot card now names the editor: Copilot CLI or app, or VS Code. Find the setup under Choose your agent in Settings → Data connections.
- **Open drill-downs from the keyboard.** Charts that open a drill-down when you click them now work from the keyboard too. Tab to the chart, move between its points or bars with the arrow keys, and press Enter or Space to open the same drill-down. This works on charts such as Cycle Time, PR Volume, and Deployment Frequency.
- **See when settings changes finish applying.** After you save a release signal in Settings → Releases or change categories in Settings → Categorization, the Applying your changes banner shows Releases or Categorization until your data is updated. Once nothing is left applying, the header shows Updated and the time the latest change finished, for a day after that change was saved.
- **Names for newer AI models.** Newer AI models that showed as model IDs, such as Claude Opus 5.6, GPT-6.3 Astra, and Gemini 4 Carbon, now show their names, for example on By AI Tool & Model.

### Fixes

- Fixed an issue where usage of some AI models, such as Claude Opus 5.6, Claude Sonnet 5.6, GPT-6.3 Astra, GPT-4o, Gemini 4 Carbon, and Gemini 3.6 Flash, added nothing to Token Usage Value.
- Fixed an issue where Customer Bugs by Assignee left out unassigned bugs and bugs whose assignee matched no developer, which now appear under Unknown or the assignee's email.
- Fixed an issue where one Bitbucket repository whose pull requests took too long to sync could keep the repositories after it from updating.
- Fixed an issue where, after a connection's credentials were rejected, its status details in Settings → Data connections could still show a data feed as Healthy instead of Error.
- Fixed an issue where a ClickUp task updated at the exact moment one sync ended and the next began could be missed.
- Fixed an issue where the Issues tab and the metrics at the top of AI Sessions could fail to load for large organizations over long date ranges.

<a id="release-2026-12-21"></a>
## Monday, December 21, 2026

Changes from December 14 to December 20, 2026.

### New

- **Audit Log.** Owners and admins can now see who changed settings, connections, your roster, alerts, surveys, and manual overrides, and when. Open Audit Log under Data in the sidebar to filter by date range, category, and author, and export the list as CSV. They also see a Change history button on each Output Score exclusion rule in Settings → General.
- **Limit Leads to their assigned teams.** People who can manage organization settings can now limit what Leads see. In Settings → Data visibility, turn on Limit Leads' data visibility to their assigned teams' activity and assign each Lead's business units, departments, and teams. Those Leads then see only their teams' data, except percentile bands on trend charts, which are labeled Org-wide. Pages that cannot be limited to their teams are hidden from them.
- **Gemini CLI for every organization.** Gemini CLI telemetry is now available to every organization. Set it up under Choose your agent in the Agent OTel Data setup in Settings → Data connections.
- **GitHub App and Jira Data Center for everyone.** Every organization can now connect GitHub with the GitHub App, and connect Jira Data Center. Find both in Settings → Data connections.
- **Choose whether direct commits count.** A new Count direct commits in PRs / Dev / Week setting decides whether Throughput, PRs / Dev / Week, and Avg Changes / Developer include direct commits. It is on by default. With it off, or with the Linked to an issue filter on, they count merged pull requests only. People who can manage organization settings change it in Settings → General.
- **Reasons and history for CapEx / OpEx changes.** Changing a pull request's CapEx / OpEx classification now asks for a Reason before you save, on the CapEx / OpEx page and in Data Explorer. In a CapEx / OpEx item list, each classification shows whether it is Auto or Manual, and Classification history lists who changed it, when, and why. The list's CSV export includes the classification history.

### Improvements

- **Cycle Time follows each pull request's own time.** Cycle Time now measures each pull request from work start to merge, as the Board Metrics tooltip says, so figures can change. This applies on Board Metrics, on trend charts and sparklines, and on AI Impact. If Cycle Time Unit of Work is set to Issue, the headline Cycle Time still measures resolved issues. A developer's Cycle Time chart on the System Metrics tab also adds a Cycle time line.
- **Hidden developers stay hidden in more places.** Data Explorer, the CapEx / OpEx Developer Breakdown, and a developer's Output Score drill-downs now show a hidden developer's work with the author as Hidden, and searching or filtering by author no longer finds them. Tool usage lists and team top contributors leave hidden developers out, breakdowns by author show them as one Hidden bar, and their work still counts. Choose who is hidden in Settings → Developers.
- **Inactive developers start hidden.** When a new organization's first import finishes, developers with no recent activity who are not on a team or linked to a GitKraken account now start as Hidden. They still count in metrics, and you can include them again in Settings → Developers. Organizations that already had data are not affected.
- **Triggered alerts in your notifications.** Alert recipients now also see triggered alerts in Notifications on gitkraken.dev, as well as by email. A notification lists each triggered alert with its current value against the value you set and its scope, and has a View alert button, or View alerts when several trigger together.
- **Azure Boards links to GitHub pull requests.** When exactly one connection in your organization syncs Azure Boards work items, GitHub pull request links added on a work item now link that work item to the pull request. This works in connected GitHub repositories where a pull request both references a work item with AB# and is linked on that same work item. These links count wherever linked issues do, such as the Linked to an issue filter.
- **See when a readiness score is out of date.** When Insights has not been able to scan a repository's readiness for a while, By Repository now shows a Last scanned note with the scan's age beside its score, so an old score no longer looks current. People who can manage organization settings also get a Check data connections link in the repository's details.
- **Settings in its own sidebar.** Settings now opens in its own sidebar, with its pages grouped under Organization, Data & classification, Sources, and Account, and each page headed by its name. Select Back to app to return to Insights.
- **One CapEx / OpEx breakdown, with item filters.** The team and project charts are now one CapEx / OpEx breakdown card with By team and By project views, and By project also groups work linked to ClickUp tasks and Azure Boards work items. Item lists add Search, Category, Type, Classification, and Linked issue filters where they apply, and a Category column. A new Granularity filter sets the period of the chart in a developer's expanded row.
- **Cards name the data source that is behind.** When one data source is behind the others, the Cycle Time, Change Lead Time, and Customer Bugs & Change Failure Rate cards now name it and the date its data runs through, and keep their results. A card says This range is ahead of the available data only when the whole range is past that date and it has no results. See it on Board Metrics.
- **Claude Code alerts for teams and developers.** Claude Code spend and rate-limit alerts now have a Scope of Organization, Team, or Developers, and each alert can watch the scope's combined total or any one team or developer in it. Set them when you create or edit an alert on the Alerts page.
- **Dismiss merge suggestions.** Owners and admins can now dismiss a suggested developer merge they do not want, with Undo for the latest one. Restore a dismissed suggestion from Dismissed suggestions in Settings → Developers. Dismissals and restores appear in the Audit Log.
- **Set up Cowork with Claude Code.** The Claude Code setup in Agent OTel Data now includes Cowork, with the OTLP endpoint, protocol, and headers to enter in claude.ai. Cowork uses the same collector and token as Claude Code. People who can manage organization settings open it with View setup in Settings → Data connections.
- **Connection names follow their configuration.** When Insights generated a connection's name from its configuration, such as its organization or workspace, the name now updates when you edit that configuration. A name you typed is kept, and so is a generated name that Insights numbered to keep it unique, such as one ending in +1. Edit connections in Settings → Data connections.

### Fixes

- Fixed an issue where the Change Failure Rate drill-down could fail to load for organizations with many releases.
- Fixed an issue where a developer's Cost Breakdown chart could leave out Cursor cost on days that also had Claude Code usage.
- Fixed an issue where usage of some AI models added nothing to Token Usage Value because those models had no price.
- Fixed an issue where one customer bug could count against a release in several of a team's repositories, so Change Failure Rate figures can change, including for past periods.
- Fixed an issue where sorting AI Events by cost in Data Explorer could fail to load for large organizations.
- Fixed an issue where a ClickUp task or Azure Boards work item that failed to save during a sync could be left out of later syncs.
- Fixed an issue where readiness checks and releases for large Bitbucket Cloud workspaces could fail to finish.
- Fixed an issue where time-off calendar names that differed only in capitalization or in leading or trailing spaces were listed separately under Unmatched time-off names in Settings → Developers.

<a id="release-2026-12-14"></a>
## Monday, December 14, 2026

Changes from December 7 to December 13, 2026.

### New

- **Undo a developer merge.** Owners and admins can now undo a developer merge. Open the kept developer's Edit developer window in Settings → Developers, find the developer under Merged developers, click Unmerge, and confirm to make it separate again. Some older merges cannot be undone, and the list marks them.
- **CapEx / OpEx by project.** Report capitalization per project. A new CapEx / OpEx by Project chart groups merged pull requests and direct commits by the issue tracker projects they link to, with each project's CapEx share; select a project to list its items. Item lists now show Linked issues and have their own Export CSV button. Find the chart on the CapEx / OpEx page.
- **Choose your Copilot cost source.** Owners and admins can now choose which GitHub Copilot connection drives Copilot cost figures: Copilot API (PAT) or OpenTelemetry. Find it under Copilot cost in Settings → General once your organization has a GitHub Copilot connection and Copilot OpenTelemetry data. Until you choose, each developer's Copilot cost comes from OpenTelemetry when they have any in the selected period, and from the Copilot API estimate otherwise.
- **Alerts for Claude Code spend and rate limits.** Alerts can now watch Claude Code spend for the month to date, in US dollars, and Claude Code rate-limit episodes each day. Both trigger when the value reaches or passes your threshold and can be narrowed to a team, though not to repositories; spend alerts email at most once a month. Choose them under Metric when you create an alert on the Alerts page.

### Improvements

- **Filtered AI Sessions show the full totals.** With a team, developer, AI tool, or AI tier filter set, a pull request or issue that others also worked on now shows this view's sessions and usage value beside its full totals. Expanded rows end with an Outside this view line that totals everyone else's work. See it on the Pull Requests and Issues tabs of By AI Sessions.
- **Clearer ClickUp connection errors.** When a ClickUp connection cannot be saved because Insights cannot find a skipped list, or a defect rule's list or custom field, the error now appears on that entry and names it. The error also tells you when your token can see more than one item with the same name, so you can rename one in ClickUp. Edit connections in Settings → Data Connections.
- **Know when your settings take effect.** After you change release detection in Settings → Releases, metrics switch to the new signal right away, and releases it newly matches are counted within about 2 hours. A tracker connection's defect rules now note that saving a change re-imports the past year of defects, and that defect counts read low until it finishes.
- **Team credit in shared repositories.** In a repository assigned to several teams, each team now gets only its own members' pull requests, commits, reviews, and releases, so teams that share repositories may see lower figures. Readiness, ownership, and coverage still count for every assigned team. Assign teams to repositories in Settings → Repositories.
- **Count an excluded pull request anyway.** When an exclusion rule leaves a GitHub or Bitbucket pull request out of Output Score, you can now count it anyway. In the Output Score drill-down, select Count anyway beside the Excluded badge; Apply rule leaves it out again. Each change is recorded in the pull request's PR decision history.
- **See when a connection change is applied.** After you save a change to a connection that has already synced in Settings → Data Connections, Insights pages show an Applying your changes banner and an Updating data label while your data is reprocessed, and your dashboards refresh when it finishes. If a rate limit pauses syncing, the banner says when it resumes.
- **Setup commands for Windows, macOS, and Linux.** The CLI env vars setup for GitHub Copilot and the Gemini CLI setup now come in Windows, macOS, and Linux tabs, with ready-to-run PowerShell commands for Windows. Each developer sets the variables once on their machine, then restarts their terminal. For GitHub Copilot, they also restart Copilot CLI and VS Code. Find them under Choose your agent in Settings → Data Connections → Agent OTel Data.
- **Copilot API cost, itemized.** A developer's Cost Breakdown now shows Copilot API cost in its own section, split into Seat, AI credits, and CLI token usage, and labels each Copilot cost as Estimate or Reported cost. See it in the Cost Breakdown on a developer's Overview tab and in Agent Adoption on your GitKraken Insights for Developers page.
- **See how Output Score is calculated.** A new How is the Output Score calculated? card below the table on By Developer and By Team shows how merged pull requests, direct commits, and reviews count under your organization's current settings, whether chores are left out, and how the score feeds into the tier. Expand it to read the details.
- **AI Tool filter lists only the tools you use.** The AI Tool filter on By Developer and By AI Sessions now lists only the combinations of AI tools your organization's developers used in the selected period, instead of every possible combination.
- **Lint Config check recognizes more config files.** Repositories with an Oxlint or Oxfmt config, or an ESLint or Prettier config file name it did not recognize before, now pass the Lint Config readiness check, and the check's file list now includes Oxlint and Oxfmt configs. See readiness checks for each repository on By Repository.
- **Link Azure Boards work items with AB#.** GitHub, GitLab, and Bitbucket pull requests that name an Azure Boards work item as AB# followed by its ID, in their title or branch name, now link to that work item when your organization has a single Azure Boards connection. These links count wherever linked issues do, such as the Linked to an issue filter.

### Fixes

- Fixed an issue where Cycle Time charts at Hourly granularity plotted hours in the wrong place, so a clicked point could open the wrong hour, and drill-downs from a Cycle Time or PR Volume chart point showed the whole period's figure without the point's date.
- Fixed an issue where a developer who renamed their GitHub login appeared twice on By Developer and had their reviews counted twice; Insights now merges the new login into their existing developer.
- Fixed an issue where cards that use releases, such as Deployment Frequency, Change Lead Time, and Customer Bugs & Change Failure Rate, did not show their Data through date when release data stopped short of the selected range.
- Fixed an issue where a Jira issue moved to another project stopped updating in Insights.
- Fixed an issue where the Customer Bugs & Change Failure Rate chart could fail to load for organizations with many releases.
- Fixed an issue where the PR count on Cycle Time cards, and the list it opens, included merged pull requests that Cycle Time does not count, such as those over Cycle Time Max Days or excluded from reports, so they did not match the chart.
- Fixed an issue where clicking a point on a PR Volume chart listed only merged pull requests; an Opened point now lists the pull requests opened in that period, a Merged point those merged, and a Direct commits point opens the commits.
- Fixed an issue where the Releases tab of an expanded team on By Team ignored the page's repository and organization filters.
- Fixed an issue where an issue tracker or release sync that fell behind showed a Data through date on cards that do not use its data.
- Fixed an issue where an expanded developer row on CapEx / OpEx could list work that was not yet classified and include work from teams outside the page's team filter, so its monthly chart and Pull Requests & Commits list did not match the row's totals.
- Fixed an issue where the Cycle Time chart on a developer's System Metrics tab labeled its median coding time line Cycle Time (h) instead of Coding time.
- Fixed an issue where pull requests and direct commits that failed to be classified, for example while a Git connection lacked access, could stay unclassified after you fixed its credentials; saving new credentials in Settings → Data Connections now tries them again right away.
- Fixed an issue where a calendar name containing a slash could not be mapped to a developer or dismissed under Unmatched time-off names in Settings → Developers.

<a id="release-2026-12-07"></a>
## Monday, December 7, 2026

Changes from November 30 to December 6, 2026.

### New

- **Open a drill-down in Data Explorer.** Many drill-downs now have an Open in Data Explorer button in their header. It opens the matching Data Explorer tab with the drill-down's period, teams, search, Category and State filters, and the segment you clicked where Data Explorer supports it. Other page filters, such as developer, AI tier, and AI tool, are not carried over. Data Explorer filters pull requests by opening date, so counts can differ.

### Improvements

- **See the AI tool behind each session.** Each session now shows the AI tool that ran it, with its icon and name, in a new AI tool column on the Sessions tab of By AI Sessions. Your own AI Sessions view has the same column.
- **Hidden developers stay out of developer lists.** Developers you hide are now left out of developer lists, including By Developer, a team's Developers tab, the Developer filter, and CSV exports. They still count in the metrics, and a note under the list says how many are not shown. Choose who is hidden in Settings → Developers.
- **Suggested matches for issue tracker assignees.** Insights now suggests which developer an unmatched issue tracker assignee belongs to. The review button in Settings → Developers counts these assignee suggestions; open it and click Approve to map an assignee to the suggested developer, the same as mapping the name by hand.
- **Readiness checks by group on By Repository.** See how each repository does in each readiness category. The All repos table on By Repository now shows how many AI Instr, Dev Hygiene, and Content checks pass; hover a count to see what is missing. Click a dot in the Readiness × AI activity chart to show only that repository in the table.
- **Exclusion rule previews list matching pull requests.** While you write an Output Score exclusion rule, the form now lists the most recently merged pull requests it matches, each with a link, its author, and its merge date, under the count of matches over the last 90 days. Find exclusion rules in Settings → General.
- **Claude Code config keeps content logging off.** The Claude Code config that Insights generates now explicitly turns off Claude Code's logging of prompts, responses, and tool content. Setups you already rolled out keep working. To add these settings to yours, copy the updated config again from Settings → Data Connections → Agent OTel Data.
- **Customer bugs follow team changes sooner.** When you move a developer to another team in Settings → Developers, customer bugs assigned to them now count toward the new team without waiting for the next issue tracker sync. Bugs from an issue tracker project assigned to a team stay with that team.

### Fixes

- Fixed an issue where Chrome filled a saved password into the API key and token fields when you added or edited a connection in Settings → Data Connections, and common password managers offered to fill the Jira and Bitbucket email fields.
- Fixed an issue where readiness checks for the repositories of some GitHub organizations ran into GitHub's rate limit on every sync and never finished.
- Fixed an issue where a GitLab project's first import never finished when its merge request history took longer than one sync.
- Fixed an issue where a Bitbucket Cloud repository's first import never finished when its pull request history took longer than one sync.
- Fixed an issue where clearing a filter, such as Teams in Data Explorer, also opened that filter's picker.
- Fixed an issue where an Azure DevOps connection blocked by a Microsoft Entra Conditional Access Policy was reported as having rejected credentials and asked you to reconnect, which new credentials could not fix.
- Fixed an issue where a GitHub, GitLab, or Bitbucket Cloud connection could still show as healthy after its access token was rejected partway through a sync. The connection now shows Error in Settings → Data Connections so you know to reconnect it.
