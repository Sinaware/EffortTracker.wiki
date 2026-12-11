# My Effort Records

**Boards › My Effort Records** shows your own effort in one place: the week as a grid, the month as a calendar. Only your
own records are shown, never anyone else's.

![My Effort Records: the week](images/week.webp)

## The week

- One row per work item and activity type, one column per day, with row and day totals.
- **Type a time in a cell** (`1:30` or `1.5`) to add effort, change it to update it, or clear it to delete it (you're
  asked first). A time that isn't valid is refused with the reason; Escape puts the cell back.
- A cell with **several entries** opens the day's list: change them there, or enter `0` to delete one (after asking).
- **Previous** and **next** move by a week; **This week** goes back to today.

### Adding a work item

- **The add row** under the grid: type a work item's ID or words from its title and pick it from the suggestions
  (arrow keys and Enter work too), choose the activity type and the day, type the hours and **Add**. Without hours
  nothing is saved.
- **Copy last week's rows** adds last week's work items and activity types, without their time. A copied row's activity
  type can still change before any time is typed.
- **Add effort** opens a dialog: work item, date, hours, activity type and notes. **Add and next** keeps it open for the
  next entry. It adds your own effort: effort for a member of the project's teams is added on the work item, in its
  Effort Tracker tab or its ⋯ menu's **Add effort**, where administrators and, while approvals are on, approvers have
  **Person** ([User Guide](User-Guide)).

![Add effort](images/add-effort-dialog.webp)

### Removing a row

A row copied from last week (shown as not saved yet) goes at once. A row with effort asks first, then deletes its
entries of that week.

## The month

**Month** shows a calendar with each day's effort and each week's total. Open a day to change its entries; **This month**
goes back to the current month.

![My Effort Records: the month](images/month.webp)

## Add effort from a work item's menu

On a query, a backlog or a board, a work item's **⋯** (right-click) menu has **Add effort**: the same dialog, with that
work item filled in. **Add** saves the entry, and it shows in My Effort Records.

![Add effort from a work item's menu](images/add-effort-menu.webp)

## Good to know

- The work item's **Completed Work** follows your effort, and **Remaining Work** too when the item has an Original
  Estimate. A work item type without Completed Work (such as a User Story) records effort without an error.
- Where the project uses **Billable**, the add row and the dialog show it, ticked by the project's default. A work item
  and activity type in both states shows as two rows, *Billable* and *Not billable*.
- A **locked day** (see [Tracking control](Admin-Guide#tracking-control)) is refused with the reason, and nothing is saved.
- Where **approval of effort** is on, a bar above the grid shows the week's or month's state and the button to submit it.
  Where the project has each member pick their approver, **Approver** beside the button says who, the last one first.
  In a month where the project switched between weekly and monthly, the week across that month's 1st holds only its
  days before it. See [Approvals](Approvals).
- A deactivated person, or a new one past the organization's seat limit, is told why and nothing is saved. See
  [Licensing](Licensing).
