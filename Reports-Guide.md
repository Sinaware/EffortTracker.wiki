# Reports Guide

The Reports hub allows you to query, filter, and export effort data across your project or organization.

## Accessing Reports

Navigate to **Boards** > **Effort Reports** in your Azure DevOps project.

## Reports Interface Overview

The Reports hub has:

1. **View** - pick a saved view, or save the current filters as one (top right)
2. **Filters** - set the query criteria, then **Query**, **Download** (CSV) or **Clear**
3. **Results** - the records found and their total hours, shown as **List View**, **Pivot View**, **Charts** or
   **Budgets**

![Reports: the list of records](images/reports-list.webp)

## Filtering Data

### Available Filters

| Filter | Description |
|--------|-------------|
| Date Range | Start and end dates for the query |
| User | Filter by one or more people |
| User type | All, active, or inactive — useful for excluding people who have left |
| Activity Type | Filter by activity types |
| Work Item ID | Filter by work item IDs, comma separated |
| Area | Filter by area path |
| Notes | Substring search within entry notes |
| Billable | All, billable only, or non-billable only. Only shown when the project enables the field |
| Approval | All, approved or not approved. Only shown where approval of effort is on (see [Approvals](Approvals)) |

Reports opens on the last 30 days and waits for **Query**; **Clear** resets the filters and shows every date. The
choices in the User, Area and Activity Type filters come from the records in the dates set, so a name or area last used
long ago is offered once the dates reach it.

A report shows at most **50,000 records**. Where more match, it shows the latest 50,000 and says from which day; narrow
the dates or filters to see the rest. **Download** holds every matching record.

> **What you can see**: if your Project Administrator enabled *Restrict data visibility to own
> records*, the Reports hub returns only your own entries and says so above the results. Project and
> Organization Administrators, and members of the additional-admin group, always see everything.

### Using Filters

1. Set your desired filter criteria
2. Click **Query**
3. Results appear below

### Multi-Select Filters

User, Activity Type and Area support multiple selections:

1. Click the dropdown
2. Check multiple items
3. Selected items appear as tags

### Clearing Filters

- Click **Clear** to reset every filter, including the dates

## Viewing Results

### Results Grid

The List View shows one row per effort entry, with a tick box for [Bulk Change](#bulk-change):

| Column | Description |
|--------|-------------|
| Work Item | ID (clickable link to work item) |
| Date | Date of the effort entry |
| Hours | Time logged |
| Activity type | Activity type |
| User | Who logged the entry |
| Area Path | Area path of the work item |
| Notes | Entry notes |
| Billable | Yes/No — only present when the project enables the field |
| Approval | The approval of the entry's week or month (Approved, Waiting for approval, Sent back, Not submitted) — only where approval of effort is on |

### Sorting

Click column headers to sort:

- First click: Ascending (A-Z, oldest first)
- Second click: Descending (Z-A, newest first)

### Pagination

Large result sets are paginated:

- Shows 25 entries per page
- Use navigation controls at bottom

## Summary Statistics

Above the results you see how many records were found and their total hours, for example "3 records found · Total:
1:05 hours".

---

## Pivot View

The Pivot View lays effort out as a grid of days or weeks, making it easy to see how time is spread across your team.

### Switching Views

Toggle between views using the buttons above the results:

- **List View** - Traditional table with one row per effort entry
- **Pivot View** - A grid of days or weeks, grouped by Person › Area › Type or Person › Work item › Type
- **Charts** and **Budgets** - see [Charts View](#charts-view) and [Budgets View](#budgets-view)

![Reports: the Pivot View](images/pivot.webp)

### Weekly vs Monthly

In Pivot View, choose your time period:

| View | Columns | Best For |
|------|---------|----------|
| **Weekly** | Days (Mon–Sun) | Detailed daily tracking |
| **Monthly** | Weeks (Week 1, Week 2, etc.) | Monthly summaries |

### Navigating Periods

- Click **« Previous** to go back one week/month
- Click **Next »** to go forward one week/month
- Click the **current period link** (e.g., "Go to this week") to jump to today

### Understanding the Pivot Grid

The pivot grid organizes data hierarchically. **Rows** above the grid switches between **Person › Area › Type** and
**Person › Work item › Type**; a saved view keeps the choice.

| Column | Description |
|--------|-------------|
| **Person** | Person who logged effort (merged cells for multiple rows) |
| **Area** or **Work item** | The work item's area path, or the work item: its number, which opens it, and its title (merged cells) |
| **Type** | Activity type |
| **Day/Week columns** | Hours logged for each period |
| **Total** | Row total for that person, area or work item, and type |

### Daily/Weekly Totals

The footer row shows totals for each column:

- **Weekly view**: Daily totals (total hours logged each day)
- **Monthly view**: Weekly totals (total hours logged each week)
- **Grand Total**: Sum of all hours in the period

### Filters in Pivot View

All filters (User, Activity Type, Area and the others) apply to the Pivot View. Use filters to focus on specific team members or activity types.

### Example Use Cases

**Team weekly standup:**
1. Switch to Pivot View
2. Select Weekly
3. Review daily totals to see team workload distribution

**Monthly capacity review:**
1. Switch to Pivot View
2. Select Monthly
3. Filter by specific users
4. Compare weekly totals across the month

**Activity breakdown:**
1. Switch to Pivot View
2. Filter by specific Activity types (e.g., "Development", "Testing")
3. See how time is distributed across team and areas

---

## Charts View

**Charts** shows the filtered effort as bars, grouped by person, activity type, work item or area. Each bar is split by
activity type, a ring shows each type's share, and a table lists the groups with their entries, hours and the work item
they spent most time on.

![Reports: charts](images/charts.webp)

## Saved Views

**Save view** keeps the filters, the dates, the view and the grouping as they are now.

- A view is **private** unless you tick **Share with everyone in this project**. Others can apply a shared view; only
  its owner or an administrator changes or deletes it.
- **Dates** are either the dates set now, or relative ones such as *This month*, which move with today.
- Pick a view from the **View** list to apply it. **Save view** on a selected view updates it, or saves it as a new one.
  **Default view** puts Reports back as it first opens.

![Saving a view](images/saved-views.webp)

## Bulk Change

In the **List View**, tick the records to change, up to 100 at a time. Members get boxes on their own records only,
administrators on everyone's.

- **Change**: activity type, notes (added to, replaced or cleared), date, hours, or billable.
- **Move to work item**: move the records to another work item, found by its ID.
- **Delete**: confirmed by typing the number of records.

First comes a **check** of every record. What can't change, a submitted or approved week, a locked date or a closed work
item, is listed, and nothing changes until you take those out or go back. Then every record changes, or none.

![Bulk change](images/bulk-change.webp)

![The check before anything changes](images/bulk-check.webp)

## Budgets View

**Budgets** compares the effort with Azure DevOps' Original Estimate, item by item: see [Budgets](Budgets).

## Exporting Data

### Export to CSV

1. Set the filters you want
2. Click **Download**
3. A CSV file downloads with all matching entries

### Export Format

The exported CSV includes all columns with hours in H:MM format:

```csv
Id,WorkItemId,Date,Hours,ActivityType,Notes,UserId,UserDisplayName,ProjectName,OrganizationName,AreaPath,CreatedAt
abc123,123,2025-01-15,4:30,Development,Fixed auth bug,a1b2c3d4-...,John Doe,MyProject,MyOrg,MyProject\Web,2025-01-15T10:30:00Z
```

> **Note**: Hours are exported in H:MM format (e.g., 1:30 = 1h 30m) for consistency with the UI display.

> **Note**: The export includes additional fields (Id, UserId, ProjectName, OrganizationName, CreatedAt) that are not shown in the results grid.
> OrganizationName is the organization's name; records saved by the Quick Timer, its automatic close or an import before API 1.14.1 carry its shortened name (lowercase letters and digits, at most 20 characters).
> A **Billable** column is added when the project enables the field, and an **Approval** column where approval of effort is on.

### Export all data

To export all effort data without filters:

1. Click **Clear**
2. Click **Download**
3. All entries for the project will be exported

> **Note**: Large exports may take a few moments to generate.

## Common Query Examples

### This Week's Effort

1. Set the **Date Range** from Monday of this week to today
2. Click **Query**

### My Effort This Month

1. Set the **Date Range** from the first of the month to today
2. Select yourself in **User**
3. Click **Query**

Or open **My Effort Records** and switch to **Month**: see [My Effort Records](My-Effort-Records).

### Development Effort by Team

1. Select "Development" in **Activity Type**
2. Select team members in **User**
3. Set the **Date Range**
4. Click **Query**

### Specific Work Item History

1. Click **Clear**
2. Enter the work item ID in **Work Item ID**
3. Click **Query** to see all effort logged on that item

## Next Steps

- [Admin Guide](Admin-Guide) - Configure project settings
- [Org Admin Guide](Org-Admin-Guide) - Organization-wide data management
