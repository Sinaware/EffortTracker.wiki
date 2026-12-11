# User Guide

This guide covers how to log effort on work items and manage your effort records.

## Accessing the Effort Tab

The Effort Tracker tab is available on all work item types (User Stories, Tasks, Bugs, etc.):

1. Open any work item in Azure Boards
2. Click the **Effort Tracker** tab in the work item form

The tab has two views: **Effort Log**, where you add and see entries, and **Summary**.

![The Effort Tracker tab on a work item](images/effort-tab.webp)

## Logging Effort

### The Effort Form

The effort logging form contains the following fields:

| Field | Required | Description |
|-------|----------|-------------|
| Person | Yes, where shown | Whose effort it is: you, unless you pick a member of the project's teams. Shown only to administrators and, while approvals are on, approvers, here and in a work item's ⋯ menu's **Add effort**. The record is theirs, under their rules: refused if they are deactivated, and if it would be their first record it takes a seat for them, so it is refused when no seat is free ([Licensing](Licensing)) |
| Date | Yes | The date when the work was performed |
| Hours | Yes | Time spent in H:MM format (e.g., 1:30 for 1h 30m) |
| Type | Yes | The activity type: the kind of work (Development, Testing, etc.) |
| Notes | No | Optional description of the work, up to 255 characters |
| Billable | No | Only shown when your Project Administrator enables it |

### Adding an Entry

1. Select the **Date** (defaults to today)
2. Enter **Hours** spent (format: H:MM like "1:30" for 1 hour 30 minutes)
3. Select a **Type** (activity type) from the dropdown
4. Optionally add **Notes**
5. Click **Add**

The entry will appear in the grid below immediately.

### Validation Rules

- **Hours**: Must be greater than 0 and less than or equal to 24. Enter as H:MM (e.g., 1:30) with minutes from 0-59
- **Type**: Must select from available options
- **Project rules**: your project may refuse dates in the future, dates before a lock date and closed work items, and an
  approved week or month is locked: see [Admin Guide - Tracking control](Admin-Guide#tracking-control) and [Approvals](Approvals)

## Viewing Effort History

### The Effort Grid

Below the form, you'll see a grid showing all effort logged on this work item:

| Column | Description |
|--------|-------------|
| Date | When the work was done |
| Hours | Time spent |
| Type | The activity type |
| User | Who logged the entry |
| Notes | Optional notes |
| Billable | Shown when your project uses the Billable field |
| Actions | Edit/Delete buttons |

The header above the grid shows how many entries there are and their total hours.

### Pagination

If there are many entries, the grid will be paginated:

- Use **Previous** and **Next** buttons to navigate
- Page size is 10 entries by default

## Editing Entries

You can edit your own effort entries:

1. Click the **Edit** (pencil) icon on the entry row
2. Modify the fields as needed
3. Click **Save** to apply changes
4. Or click **Cancel** to discard changes

> **Note**: You can edit and delete your own entries; project administrators can edit and delete anyone's. Entries in an
> approved week or month are locked until an approver reopens it.

## Deleting Entries

To delete an effort entry:

1. Click the **Delete** (trash) icon on the entry row
2. Confirm the deletion in the dialog

> **Warning**: Deletion is permanent and cannot be undone.

## Live Timers and Quick Add

The **Quick Timer** is a small control that sits directly on the work item form and shows the hours
logged so far, so you can track time without opening the Effort Tracker tab.

> **Do not see it?** It is optional, and it is not on any work item form until an administrator adds
> it — nothing is wrong with your installation. Ask an Organization Administrator to place it, see
> [Org Admin Guide - Adding the Quick Timer](Org-Admin-Guide#adding-the-quick-timer-to-work-item-forms).
> Everything below can also be done from the **Effort Tracker** tab, which is always available and
> needs no setup.

1. Click **Start**, choose an **Activity** (required), optionally add a comment, and confirm with
   **Start**. The button becomes **Stop** with the elapsed time counting up.
2. Click **Stop** to log the elapsed time as an entry automatically.
3. Or click **Add** to record time without timing it: pick a quick amount from +0.5h to +4h or type the hours, choose the
   activity, and save.

![The Quick Timer on a work item form](images/quick-timer.webp)

Only one timer runs per person per work item. If you forget to stop one, it is closed automatically
after the number of hours your Project Administrator configured, recording at most 24 hours, and the entry is
annotated `Auto-closed by system`. Stopping a timer saves its time even if your account was deactivated in the
meantime. One timer isn't saved: one started by someone new to Effort Tracker whose organization's seats were all
taken while it ran.

A work item that has never been saved has no id yet, so the control says so rather than letting
**Start** or **Add** fail. Save the work item first.

### When the same work item is open twice

The timer belongs to you and the work item, not to the window you started it in — so two copies of
the control on one form, or the same item open in another browser tab, are looking at one timer.
They keep up with each other:

- Pressing **Start** where a timer is already running shows **Stop** and adopts the running timer,
  rather than reporting a conflict.
- Pressing **Stop** on a timer that was already stopped elsewhere — by another tab, or by an
  administrator — clears that copy and refreshes the total, instead of leaving a **Stop** button
  that can never succeed.

If **Stop** reports a genuine failure, the timer really is still running: press it again.

Your first entry takes one of your organization's seats ([Licensing](Licensing#a-timer-takes-its-seat-when-it-stops)). If you have
no entries yet and the last seat was taken while your timer ran, **Stop** doesn't save the time: the form says
"The timer's 0:42 was not saved." and why. Once an administrator frees or adds a seat, add the time with **Add effort**.

## Summary View

The **Summary** view on the Effort Tracker tab answers "where did the time go?" for a work item and
everything beneath it:

- the rollup total for the item and all of its children,
- a breakdown per work item, so you can see which child consumed the effort,
- a breakdown per team member,
- a breakdown per activity type.

![The Summary view of a work item and everything under it](images/summary.webp)

Bars are relative to the largest row, so the distribution is readable at a glance. If your project
restricts data visibility to your own records, the summary reflects only what you are allowed to see.

The Summary also has an **Estimate** card when the work item or anything under it has an Original Estimate: see
[Budgets](Budgets).

## Billable Entries

If your Project Administrator enabled it, each entry carries a **Billable** checkbox. Billable then
also becomes a filter in the Reports hub and a column in exports. Projects without the feature never
see it, and importing a file that has the column into such a project simply ignores the value.

Whether the checkbox starts ticked for a new entry is a project setting, so it may differ between
projects. You can always change it before saving. Editing an existing entry shows the value that was
saved with it.

## Understanding Activity types

Activity types help categorize your work. A new project starts with these:

- **Development** - Writing code
- **Testing** - Manual or automated testing
- **Code Review** - Reviewing others' code
- **Documentation** - Writing docs or comments
- **Meeting** - Team meetings, standups
- **Research** - Investigating before building
- **Bug Fixing** - Finding and fixing defects
- **Deployment** - Releasing and configuring
- **Support** - Helping others, answering questions
- **Other** - Anything else

Your project administrator can customize these. See [Admin Guide - Activity types](Admin-Guide#activity-types).

## Effort on the Sprints Page

Azure DevOps' Sprints page has an **Effort** tab with the sprint's capacity, effort, pace and work items: see
[Sprint View](Sprint-View).

## Your Week and Month

**Boards › My Effort Records** shows your own effort as a week grid and a month calendar, and a work item's ⋯ menu on
queries, backlogs and boards has **Add effort**: see [My Effort Records](My-Effort-Records).

## Tips and Best Practices

### Log Effort Daily

Log your effort at the end of each day while the work is fresh in your mind. This leads to more accurate time tracking.

### Use Meaningful Notes

Add notes that will help you remember what you worked on:

- ✅ "Fixed null reference bug in user authentication"
- ❌ "Fixed bug"

### Round to Quarter Hours

For consistency, consider rounding to quarter hours:
- 0:15 (15 minutes)
- 0:30 (30 minutes)
- 0:45 (45 minutes)
- 1:00 (1 hour)

### Use the Correct Activity Type

Accurate activity type selection helps with reporting and understanding where time is spent across the project.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Tab | Move between form fields |
| Enter | Submit the form (when Add button focused) |
| Escape | Cancel editing |

## Next Steps

- [Reports Guide](Reports-Guide) - Learn how to query and export effort data
- [Admin Guide](Admin-Guide) - Configure activity types for your project
