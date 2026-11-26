# Getting Started

This guide will help you install and configure Effort Tracker for your Azure DevOps organization.

## Prerequisites

- Azure DevOps Services (cloud). Azure DevOps Server isn't supported.
- Organization administrator access for installation
- Project Collection Administrator or Project Administrator role

## Installation

### Step 1: Install from Marketplace

1. Navigate to the [Visual Studio Marketplace](https://marketplace.visualstudio.com/azuredevops)
2. Search for "Effort Tracker" by Sinaware
3. Click **Get it free**
4. Select your Azure DevOps organization
5. Click **Install**

### Step 2: Authorize Extension Permissions

During installation, you'll be asked to authorize the following permissions:

| Scope | Purpose |
|-------|---------|
| `vso.work` | Read work items to display effort on work item forms |
| `vso.work_write` | Update work item fields (Completed Work, Remaining Work) |
| `vso.project` | Read project information for context and navigation |
| `vso.graph` | Read user/group membership for admin permission checks |

These are the minimum permissions required for the extension to function.

### Step 3: Verify Installation

After installation, verify that the extension is working:

1. Open any work item in Azure Boards
2. You should see a new **Effort Tracker** tab on the work item form, and an **Effort Tracker** panel
   on the **Details** tab with a timer and a quick-add button

### Step 3: Initialize Your Organization

The first time you use Effort Tracker, it will automatically initialize your organization's data tables and seed default activity types. This happens automatically when you:

1. Open the Effort Tracker tab on a work item
2. Navigate to any Effort Tracker hub

Default activity types are created automatically:
- Development
- Testing
- Documentation
- Code Review
- Meetings
- Support
- Research
- Design
- Deployment

## Extension Hubs

After installation, you'll have access to these hubs under **Boards**:

| Hub | Location | Purpose |
|-----|----------|---------|
| Effort Tracker | Work Item Form Tab | Log and view effort on individual work items, with a Summary rollup |
| Quick Timer (optional) | Work Item Form | Start/stop a live timer or add an entry inline. Not present until an administrator adds it under Process > Layout |
| My Effort Records | Boards > My Effort Records | Your own week and month: add, change and copy effort, submit it for approval |
| Effort Approvals | Boards > Effort Approvals | Approve or send back submitted weeks and months, where approval of effort is on |
| Reports | Boards > Effort Reports | List, pivot, charts and budgets, with saved views, CSV download and bulk change |
| Effort | Boards > Sprints > Effort | The sprint's capacity, effort, pace and work items |
| Widgets | Dashboards > Edit > Add a widget | Hours this sprint, Time by person, Time by activity type and Budget |
| Settings | Project Settings > Effort Tracker | Activity types, visibility, billable, approval of effort, additional administrators, Tracking Control |
| Organization Settings | Organization Settings > Effort Tracker | Licence, seats, org-wide data, cache settings, the Power BI feed |

## First Steps

### 1. Configure Activity Types (Optional)

Before logging effort, you may want to customize the activity types for your project:

1. Go to **Project Settings** > **Effort Tracker**
2. Add, edit, or remove activity types
3. Set display order as needed

See [Admin Guide - Activity Types](Admin-Guide#activity-types) for details.

### 2. Log Your First Effort Entry

1. Open any work item
2. Click the **Effort Tracker** tab
3. Fill in the form:
   - **Date**: When the work was done
   - **Hours**: Time spent in HH:MM format (e.g., 1:30 for 1 hour 30 minutes)
   - **Activity Type**: Select from dropdown
   - **Notes**: Optional description
   - **Billable**: Only shown if the project has the field enabled
4. Click **Add**

The **Effort Tracker** tab is always available and needs no setup.

If your organization has placed the optional **Quick Timer** control on the form, you can also work
without leaving it: press **Start** to run a live timer and **Stop** when you are done. See
[Org Admin Guide - Adding the Quick Timer](Org-Admin-Guide#adding-the-quick-timer-to-work-item-forms)
for how to put it there.

### 3. Decide What to Restrict (Optional)

Project Administrators can tighten things up under **Project Settings > Effort Tracker > Options**:

- **Data Visibility** — non-admins see only their own entries
- **Billable** — add a billable flag to entries, filters and exports, and set what it defaults to on
  a new entry
- **Additional Project Administrators** — give an Azure DevOps permission group (or team) administrator rights
- **Tracking Control** — lock old dates, future dates, entries on closed work items, and auto-close
  forgotten timers
- **Performance** — how long the extension reuses settings and activity types before re-reading them

The **Quick Timer** is not configured here. It is placed on the work item form itself, under
*Organization Settings > Process > Layout* — being placed is what enables it. See
[Org Admin Guide - Adding the Quick Timer](Org-Admin-Guide#adding-the-quick-timer-to-work-item-forms).

See [Admin Guide - Options](Admin-Guide#options-tab).

## Next Steps

- [User Guide](User-Guide) - Learn how to log and manage effort entries
- [Reports Guide](Reports-Guide) - Query and export effort data
- [Admin Guide](Admin-Guide) - Configure project settings
