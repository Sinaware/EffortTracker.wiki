# Reports Guide

The Reports hub allows you to query, filter, and export effort data across your project or organization.

## Accessing Reports

Navigate to **Boards** > **Effort Reports** in your Azure DevOps project.

## Reports Interface Overview

The Reports hub consists of three main sections:

1. **Filter Panel** - Set query criteria
2. **Results Grid** - View matching effort entries
3. **Export Options** - Download data as CSV

## Filtering Data

### Available Filters

| Filter | Description |
|--------|-------------|
| Date Range | Start and end dates for the query |
| Users | Filter by one or more users |
| User Type | All, active, or inactive — useful for excluding people who have left |
| Activity Types | Filter by activity categories |
| Work Items | Filter by specific work item IDs |
| Area Path | Filter by area path |
| Notes | Substring search within entry notes |
| Billable | All, billable only, or non-billable only. Only shown when the project enables the field |
| Approval | All, approved or not approved. Only shown where approval of effort is on (see [Approvals](Approvals)) |

Reports opens on the last 30 days; **Clear** shows every date.

> **What you can see**: if your Project Administrator enabled *Restrict data visibility to own
> records*, the Reports hub returns only your own entries and says so above the results. Project and
> Organization Administrators, and members of the additional-admin group, always see everything.

### Using Filters

1. Set your desired filter criteria
2. Click **Run Query** to execute
3. Results appear in the grid below

### Multi-Select Filters

Users, Activity Types, and Area Paths support multiple selections:

1. Click the dropdown
2. Check multiple items
3. Selected items appear as tags

### Clearing Filters

- Click the **X** on individual filter tags
- Or click **Clear All** to reset all filters

## Viewing Results

### Results Grid

The results grid displays matching effort entries:

| Column | Description |
|--------|-------------|
| Work Item | ID (clickable link to work item) |
| Date | Date of the effort entry |
| Hours | Time logged |
| Activity | Activity type |
| User | Who logged the entry |
| Area Path | Area path of the work item |
| Notes | Entry notes |
| Billable | Yes/No — only present when the project enables the field |

### Sorting

Click column headers to sort:

- First click: Ascending (A-Z, oldest first)
- Second click: Descending (Z-A, newest first)

### Pagination

Large result sets are paginated:

- Shows 50 entries per page
- Use navigation controls at bottom
- Total count displayed

## Summary Statistics

Above the results, you'll see summary statistics:

- **Total Entries**: Number of matching records
- **Total Hours**: Sum of hours in the result set
- **Unique Users**: Number of distinct users

---

## Pivot View

The Pivot View lays effort out as a grid of days or weeks, making it easy to see how time is spread across your team.

### Switching Views

Toggle between views using the buttons above the results:

- **List View** - Traditional table with one row per effort entry
- **Pivot View** - A grid of days or weeks, grouped by User → Area → Activity Type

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

The pivot grid organizes data hierarchically:

| Column | Description |
|--------|-------------|
| **User** | Person who logged effort (merged cells for multiple rows) |
| **Area** | Work item area path (merged cells) |
| **Type** | Activity type |
| **Day/Week columns** | Hours logged for each period |
| **Total** | Row total for that user/area/activity combination |

### Daily/Weekly Totals

The footer row shows totals for each column:

- **Weekly view**: Daily totals (total hours logged each day)
- **Monthly view**: Weekly totals (total hours logged each week)
- **Grand Total**: Sum of all hours in the period

### Filters in Pivot View

All filters (Users, Activity Types, Areas, Projects) apply to the Pivot View. Use filters to focus on specific team members or activity types.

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
2. Filter by specific Activity Types (e.g., "Development", "Testing")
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

1. Run your query with desired filters
2. Click **Export CSV**
3. A CSV file downloads with all matching entries

### Export Format

The exported CSV includes all columns with hours in H:MM format:

```csv
Id,WorkItemId,Date,Hours,ActivityType,Notes,UserId,UserDisplayName,ProjectName,OrganizationName,AreaPath,CreatedAt
abc123,123,2025-01-15,4:30,Development,Fixed auth bug,user@company.com,John Doe,MyProject,MyOrg,MyProject\Web,2025-01-15T10:30:00Z
```

> **Note**: Hours are exported in H:MM format (e.g., 1:30 = 1h 30m) for consistency with the UI display.

> **Note**: The export includes additional fields (Id, UserId, ProjectName, OrganizationName, CreatedAt) that are not shown in the results grid.

### Export All Data

To export all effort data without filters:

1. Clear all filters
2. Click **Export CSV**
3. All entries for the project will be exported

> **Note**: Large exports may take a few moments to generate.

## Common Query Examples

### This Week's Effort

1. Set **Start Date** to Monday of current week
2. Set **End Date** to today
3. Run query

### My Effort This Month

1. Set **Start Date** to first of month
2. Set **End Date** to today
3. Select yourself in **Users** filter
4. Run query

### Development Effort by Team

1. Select "Development" in **Activity Types**
2. Select team members in **Users**
3. Set date range
4. Run query

### Specific Work Item History

1. Enter work item ID in **Work Items** filter
2. Clear other filters
3. Run query to see all effort logged on that item

## Next Steps

- [Admin Guide](Admin-Guide) - Configure project settings
- [Org Admin Guide](Org-Admin-Guide) - Organization-wide data management
