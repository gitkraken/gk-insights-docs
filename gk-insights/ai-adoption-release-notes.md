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
