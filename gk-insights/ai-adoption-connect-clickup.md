---
title: Connect ClickUp to GitKraken Insights
description: "Pull task activity from the ClickUp spaces you list into GitKraken Insights, and flag which tasks count as defects for Change Failure Rate and MTTR."
post_date: "2026-11-05 14:44:01"
post_excerpt: "Pull task activity from the ClickUp spaces you list into GitKraken Insights, and flag which tasks count as defects for Change Failure Rate and MTTR."
product: GitKraken Insights
content_type: how-to
audience: admin
plan_required: GitKraken Insights
integrations: [ClickUp]
status: GA
taxonomy:
    category: gk-insights
custom_fields:
    card_color: blue
    card_description: Task activity from ClickUp
    card_icon: checklist
    nav_category: connect-your-data
    nav_label: ClickUp
    nav_order: 67
    page_type: content
    rank_math_description: "Pull task activity from the ClickUp spaces you list into GitKraken Insights, and flag which tasks count as defects for Change Failure Rate and MTTR."
---
<kbd>Last updated: December 2026</kbd>

Connect **ClickUp** to GitKraken Insights to pull task activity from the spaces you list, and to flag which tasks count as defects for Change Failure Rate and MTTR. ClickUp is not required to see data. For other issue trackers, see [Connect Jira & BambooHR](/gk-insights/ai-adoption-connect-jira-bamboohr) and [Connect Linear & YouTrack](/gk-insights/ai-adoption-connect-linear-youtrack).

> **Before you start:** make sure you have the right access. Only organization Owners and Admins can add data connections. See the [prerequisites table](/gk-insights/ai-adoption-connect-your-data#before-you-start-gather-access) on the Connect Your Data overview.

Each connection covers one ClickUp workspace. To sync another workspace, add another ClickUp connection.

---

## Create a ClickUp API token

Insights connects with a **personal API token**. The token belongs to a ClickUp user and sees what that user can see, so create it with an account that can see every space you want to sync.

1. Sign in to ClickUp with the account you want to use.
2. Click your avatar and select **Settings**.
3. In the sidebar, select **Apps**.
4. Under **API Token**, click **Generate**. If a token already exists, you can reuse it. Clicking **Regenerate** replaces it and breaks any other integration that uses the current token.
5. Copy the token. ClickUp personal API tokens start with `pk_`.

> **Keep the token private.** It grants access to everything its account can see. ClickUp personal tokens do not expire; if you regenerate one in ClickUp, syncing stops until you enter the new token in the connection.

## Connect ClickUp

Before you connect, gather these:

* The **ClickUp API token** from the previous section.
* The **workspace** name, exactly as it appears in ClickUp.
* The names of the **spaces** whose tasks Insights should pull, for example `Engineering`.

To connect ClickUp:

1. In **Data connections**, under **Add data source**, click **+** next to **ClickUp**.
2. Optionally, enter a **Name** for the connection.
3. Paste the token into **ClickUp API token**.
4. In **Workspace**, enter the workspace name. Insights matches it exactly, including case.
5. In **Spaces**, list the spaces to pull, separated by commas, for example `Engineering, Design`. Insights pulls only these spaces and matches their names exactly, including case.
6. Optionally, in **Skip lists**, list the lists to leave out, even inside the spaces above, for example `Archive, Scratch`.
7. Optionally, in **Sprint folders**, list the folders Insights reads sprints from, separated by commas, for example `Sprints, Iterations`. Leave it empty to use the folders named `Sprints` and `Sprint Folder`. If you list your own folders and still use those two, list them as well.
8. Optionally, set up [defect detection](#detect-defects-for-change-failure-rate).
9. Click **Connect**. GitKraken checks the token and confirms that it can see the workspace and every listed space. If it cannot, the form names the workspace or space so you can fix the spelling or remove it.

The connection sees only the spaces, lists, and tasks that the token's account can access. Tasks in a list or folder that was already archived in ClickUp when you connected are not imported. To include them, unarchive the list or folder, or move the tasks to an active list.

## Detect defects for Change Failure Rate

Defect detection tells Insights which ClickUp tasks count as defects, for [Change Failure Rate (CFR)](/gk-insights/ai-adoption-dora-change-failure-rate) and [Mean Time to Recovery (MTTR)](/gk-insights/ai-adoption-dora-mttr). Without it, the connection still syncs tasks but does not feed those two metrics. CFR also needs releases tracked in **Settings → Releases**; see [Track releases for Change Failure Rate](/gk-insights/ai-adoption-connect-jira-bamboohr#track-releases-for-change-failure-rate).

To set it up on a connection:

1. Select **Enable defect detection**.
2. In **Match by**, choose how Insights recognizes a defect.
3. Enter the values to match, separated by commas. Insights matches values exactly, including case.

Each **Match by** option takes these values:

| Match by | What you enter |
| --- | --- |
| **Task type** | The task types that mark a defect, for example `Bug` |
| **Tag** | The tags that mark a defect, for example `bug, regression` |
| **List** | The lists whose tasks are defects, for example `Bugs` |
| **Custom field value** | The **Custom field** name as it appears in ClickUp, for example `Type`, and the values that mark a defect, for example `Bug, Defect` |

Each rule matches by one option. To recognize defects more than one way, click **Add defect rule** and add one rule for each way your team files bugs, for example one rule for **Task type** `Bug` and one for **Tag** `bug`. Each connection takes up to 5 rules, and the counter beside the button shows how many you've added. With two or more rules, give each one a **Name**, for example `Customer bug`, so you can tell them apart in the **Definition** picker on bug charts. Two rules cannot match exactly the same tasks.

On CFR's priority charts, ClickUp priorities map to the priority bands as **Urgent** → **Highest**, **High** → **High**, **Normal** → **Medium**, and **Low** → **Low**. Bugs with no priority show under **Other**.

## Link tasks to pull requests

Insights links a ClickUp task to a pull request when the task's ID, for example `CU-1abc2de` or `#1abc2de`, appears in the pull request's title or branch name. `CU-1abc2de` in the pull request's description also links. A custom task ID alone, such as `DEV-27`, does not link, so include the task's ClickUp ID. You do not need to set anything up in ClickUp. The [AI Sessions Issues tab](/gk-insights/ai-adoption-ai-sessions#see-cost-by-issue-on-the-issues-tab) uses these links to group sessions by task.

## When a task counts as started

ClickUp does not record when a task changes status. Insights counts a task as started the first time it sees the task leave its not-started status, such as **to do**, so move tasks to an in-progress status when work begins. For tasks from before you connected, Insights uses ClickUp's Time in Status where your ClickUp plan includes it. This start time feeds [Issue Cycle Time](/gk-insights/ai-adoption-flow-cycle-time#issue-cycle-time).

## Verify the connection

After you connect, open the connection's **Status** in **Data connections**. The **ClickUp Tasks** pipeline shows how many tasks have synced. When defect detection is on, the **Change Failure Rate** pipeline shows how many incidents it found.

To change the connection later, open it and click **Save changes** after you edit. To keep the current token, leave **ClickUp API token** blank.

---

## Troubleshooting

If the connection fails or CFR stays empty, find the symptom below:

| Symptom | What's happening | Fix |
| --- | --- | --- |
| **"ClickUp didn't accept this token."** | The token is wrong, or it was regenerated in ClickUp | Check the token, or create a new one and paste it in |
| **"This token can't see a workspace named …"** | The workspace name does not match ClickUp exactly, or the token's account is not in that workspace | Check the spelling and case of the workspace name |
| **"This token can't see a space named …"** | The space name does not match ClickUp exactly, or the token's account cannot see that space | Check the spelling and case, or remove the space from **Spaces** |
| **"There's no folder named … in the spaces above."** | A name in **Sprint folders** does not match a folder in the listed spaces | Check the spelling, or remove the folder from **Sprint folders** |
| **"This token can't see a list named … in the spaces above."** | A name in **Skip lists**, or a list in a defect rule, does not match a list the token can see in the listed spaces | Check the spelling and case, or remove the list |
| **"This token can see more than one … named …"** | Two or more workspaces, spaces, lists, or custom fields in ClickUp share the name you entered | Rename one in ClickUp so the names differ. For a space or list, you can remove the name from the field instead |
| **CFR reads "Not set up" or "No releases tracked in this period," or counts no failed releases** | Defect detection is off, the match values do not match any task, or no releases are tracked | Turn on **Enable defect detection**, check the values' exact spelling and case, and set a release **Signal** per repository in **Settings → Releases** |

For general connection troubleshooting, see [Troubleshooting setup](/gk-insights/ai-adoption-connect-your-data#troubleshooting-setup) on the Connect Your Data overview.

---

## After connecting

After your connection is active, continue with the remaining setup steps on the [Connect Your Data](/gk-insights/ai-adoption-connect-your-data) overview:

- [Set your benchmarks](/gk-insights/ai-adoption-connect-your-data#set-your-benchmarks)
- [Map developer identities](/gk-insights/ai-adoption-connect-your-data#map-developer-identities)
- [Invite your team](/gk-insights/ai-adoption-connect-your-data#invite-your-team)
